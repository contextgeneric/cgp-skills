# Functions and Getters

Use implicit arguments and function macros for routine CGP field access and operations. Getter
traits expose named accessors when other code needs them. This reference explains those choices and
the `HasField` operations they generate.

## `HasField`

`HasField<Tag>` lets a provider read a field without naming the concrete context type. For example,
`Context: HasField<Symbol!("name"), Value = String>` requires access to a `String` field tagged
`name`. The provider can use that field through the trait while remaining generic over its context.
This is an [impl-side dependency](components.md): the implementation requires it, but the consumer
interface does not expose it.

The examples use CGP v0.8.0, except for the `#[cgp_module]` section and the forms marked since `cgp`
v0.9.0. They assume `use cgp::prelude::*;`, with `HasField` from
`cgp::core::field::traits` and `UseField` from `cgp::core::field::impls`.

`HasField` declares the field’s type as `Value` and returns a reference to it. The
`PhantomData<Tag>` argument identifies which field to read when several impls are available:

```rust
pub trait HasField<Tag> {
    type Value;
    fn get_field(&self, _tag: PhantomData<Tag>) -> &Self::Value;
}
```

Tags identify named fields with `Symbol!("field_name")` and tuple fields with `Index<N>`. These
[type-level primitives](type-level-primitives.md) encode the field name or position, and
`PhantomData<Tag>` supplies the tag at the call site. For mutable access,
`HasFieldMut<Tag>: HasField<Tag>` adds `get_field_mut`, returning `&mut Self::Value`.

Let Rust infer the tag with `self.get_field(PhantomData)` when the bounds identify a single field.
Use `self.get_field(PhantomData::<Symbol!("name")>)` when several fields could match. Here, the
bound identifies the `name` field:

```rust
#[cgp_impl(new GreetHello)]
impl Greeter
where
    Self: HasField<Symbol!("name"), Value = String>,
{
    fn greet(&self) {
        println!("Hello, {}!", self.get_field(PhantomData));
    }
}
```

Use the `HasField` derive to generate field-access impls for ordinary structs.

## `#[derive(HasField)]`

`#[derive(HasField)]` generates a `HasField` and `HasFieldMut` impl for each field while preserving
the struct definition. This exposes ordinary struct fields to generic code through trait bounds:

```rust
#[derive(HasField)]
pub struct Person {
    pub name: String,
    pub age: u8,
}
```

The derive keys each named field by its `Symbol!` tag. For `name`, it generates
`impl HasField<Symbol!("name")> for Person { type Value = String; … }` with a method returning
`&self.name`, plus the mutable impl. It does the same for `age`, so `Person` satisfies the earlier
`GreetHello` bound. Tuple fields use positional tags instead:

```rust
#[derive(HasField)]
pub struct Rectangle(pub f64, pub f64);
// → impl HasField<Index<0>> for Rectangle { type Value = f64; … &self.0 }
// → impl HasField<Index<1>> for Rectangle { type Value = f64; … &self.1 }
```

The generated impls preserve the struct’s generic parameters. Field access also follows smart
pointers through a blanket `HasField` impl for `Deref` targets, so `Box<Person>` can expose the
inner fields. The field access that `#[cgp_fn]`, `#[implicit]`, and the getter macros generate
ultimately reads through these `HasField` bounds, unless a getter provider supplies a `FieldGetter`
impl that does not use them.

The derive fails in these cases:

- **The struct has a `Deref` impl of its own** to a type of another crate, such as `String` or
  `Arc<T>`, or to a struct that derives a field of the same name (`E0119`). An unsized target works,
  so write `type Target = str` for a context around a `String`.
- **A public struct has a field of a private type** (`E0446`). Make the type `pub` inside its
  private module.

A mutable read through a pointer, such as `Box<Request<'a>>`, needs a target without borrows
(`E0597`). Pass the target instead, as `f(&mut *request)`.

## `#[cgp_fn]`

Use `#[cgp_fn]` for an operation with one implementation. It generates a trait and a blanket impl
for every context satisfying the function’s dependencies, without a provider struct or wiring table.
Use a full [component](components.md) when contexts need to select among providers.

The function name becomes the method name, and its PascalCase form becomes the default trait name.
For example, `rectangle_area` defines the `RectangleArea` trait:

```rust
#[cgp_fn]
pub fn rectangle_area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
    width * height
}
```

Name the trait in the attribute, as `#[cgp_fn(CanSend)]`, when the default would be the name of a
trait in Rust's prelude. `fn send`, `fn clone`, or `fn drop` otherwise declares a trait `Send`,
`Clone`, or `Drop` that hides Rust's in the module, often without an error.

The generated `RectangleArea` method takes only `&self`. On v0.8.0, each implicit argument becomes a
`HasField` bound and a binding at the start of the blanket impl’s body:

```rust
/// The trait for the `rectangle_area` operation.
pub trait RectangleArea {
    /// The `rectangle_area` operation.
    fn rectangle_area(&self) -> f64;
}

impl<__Context__> RectangleArea for __Context__
where
    Self: HasField<Symbol!("width"), Value = f64>
        + HasField<Symbol!("height"), Value = f64>,
{
    fn rectangle_area(&self) -> f64 {
        let width: f64 = self.get_field(PhantomData::<Symbol!("width")>).clone();
        let height: f64 = self.get_field(PhantomData::<Symbol!("height")>).clone();
        width * height
    }
}
```

Since `cgp` v0.9.0, a bare owned argument binds through `CopyField` and a `ValueGetter` predicate
instead, while the trait stays the same:

```rust
impl<__Context__> RectangleArea for __Context__
where
    CopyField: ValueGetter<Self, Symbol!("width"), Value = f64>,
    CopyField: ValueGetter<Self, Symbol!("height"), Value = f64>,
{
    fn rectangle_area(&self) -> f64 {
        let width: f64 = <CopyField as ValueGetter<Self, Symbol!("width")>>::get_value(
            self,
            PhantomData,
        );
        let height: f64 = <CopyField as ValueGetter<Self, Symbol!("height")>>::get_value(
            self,
            PhantomData,
        );
        width * height
    }
}
```

The blanket impl uses the reserved context parameter `__Context__`, referenced as `Self` inside the
impl. Override the default trait name with an attribute argument:
`#[cgp_fn(CanCalculateRectangleArea)]` names the trait `CanCalculateRectangleArea`.

Function generics appear on both the generated trait and its impl. The function’s `where` bounds
appear only on the impl as impl-side dependencies. This generic area function illustrates the
distinction:

```rust
#[cgp_fn]
pub fn rectangle_area<Scalar>(
    &self,
    #[implicit] width: Scalar,
    #[implicit] height: Scalar,
) -> Scalar
where
    Scalar: Mul<Output = Scalar> + Copy,
{
    width * height
}
```

`Scalar` becomes a parameter of `RectangleArea<Scalar>` and its impl. The `Mul` and `Copy` bounds
remain on the impl, before the implicit field and getter predicates. Only the bounds `#[use_type]`
and `#[use_provider]` add come after those.

A parameter of a `#[cgp_fn]` belongs to the trait, not to the method, and its inline bounds stand
on the trait too. A caller with the bound `C: Show<u8>` calls `show` with a `u8` alone. For a type
that each call chooses, write the argument as `value: impl Display`, or, since `cgp` v0.9.0, put
the function into a [`#[cgp_module]`](#cgp_module), which keeps the parameters on the method.

Plain attributes of a function do not reach the method. `#[inline]` and `#[track_caller]` on a
`#[cgp_fn]` fail with "attribute cannot be used on traits", and `#[must_use]` and `#[cold]` have
no effect. Put `#[inline]`, `#[cold]`, or `#[track_caller]` on a plain function that the body
calls. `#[allow(...)]` works.

Since `cgp` v0.9.0, an explicit argument may be any pattern, such as `mut steps: u32` or
`(base, extra): (u32, u32)`. Rust denies patterns in a trait method without a body. The trait's
declaration therefore drops `mut` and writes other patterns as `_`, while the impl keeps them. On
v0.8.0, write a plain identifier and bind a mutable or destructured local in the body.

Since `cgp` v0.9.0, `#[builder(field => method)]` on a `#[cgp_fn]` also generates a builder step, a
trait whose method consumes a partial record, runs the function on it, and inserts the function's
value into `field`. [Extensible data](extensible-data.md#builder-functions) describes the steps and
the `#[cgp_builder]` composites that chain them.

## `#[implicit]` arguments

Prefer `#[implicit]` arguments for reading fields from a provider’s context. They make field
dependencies look like function parameters, so basic code can use them without directly handling
`HasField`, `Symbol!`, or `PhantomData`.

An implicit argument’s name selects the field, and its type determines the access operation. The
macro removes the argument from the public signature, adds the corresponding field or getter bound,
and binds the value at the start of the body. For example, `#[implicit] width: f64` requires a
field named `width` of type `f64`.

On v0.8.0, owned implicit arguments clone the field value, leaving the context unchanged, so an
argument such as `f64` or `String` reads the field by reference and calls `.clone()`.

Since `cgp` v0.9.0, a bare owned argument copies its value through `CopyField` and requires the
context's concrete field type to be `Copy`. A `Copy` field such as `f64` works, while a `String`
field does not. `cargo cgp check` reads that failure as `[CGP-E131]`, with a help to borrow the
field or to clone it. To clone a `Clone`-only field, name `CloneField`, as in
`#[implicit(CloneField)] name: String`. To read another field, pass any other getter as
`#[implicit(GetterType)]`. An owned argument's getter implements `ValueGetter`, and a `&T`
argument's getter implements `FieldGetter`. Neither applies a conversion. A getter may wrap
`UseField` or `ChainGetters` to read a renamed or nested field, as in
`#[implicit(CloneField<UseField<Symbol!("first_name")>>)] name: String`. A getter on `&str`, `&[T]`,
`Option<&T>`, `Option<&str>`, `MRef`, or a mutable form is rejected with a message naming the form to
read instead. None of `CopyField`, `CloneField`, or `ValueGetter` is in `cgp::prelude`. Import
`CopyField` and `CloneField` from `cgp::core::field::impls`, and import `ValueGetter` from
`cgp::core::field::traits`.

The `&str` shorthand instead borrows any `AsRef<str>` field through `.as_ref()`, so a `String`, a
`Cow<str>`, or a `Box<str>` field all work and none of them needs an allocator:

```rust
#[cgp_fn]
pub fn greet(&self, #[implicit] name: &str) {
    println!("Hello, {}!", name);
}
// bound: HasField<Symbol!("name"), Value: AsRef<str>>
// binding: let name: &str = self.get_field(PhantomData::<Symbol!("name")>).as_ref();
```

`Option<&str>` works the same way through the `OptionAsRef` helper trait: the bound is
`Value: OptionAsRef<str>` and the binding appends `.option_as_ref()`, so an
`Option<String>`, an `Option<Cow<str>>`, or an `Option<Box<str>>` field all work.

Since `cgp` v0.9.0, the field may itself hold a borrow, such as the `&'a str` of a `Request<'a>`. On
v0.8.0, a lending read of a `&str`, an `Option<&str>`, or a slice needs a `'static` field, and a
shorter borrow fails at the caller with `E0597` or `E0521`.

An implicit argument that reads from the context requires `&self` or `&mut self`. A `self` by
value fails with an `E0308` on the macro, so read the field in a function that takes `&self`, and
call that one. Every implicit argument needs a bare identifier as its pattern. Destructuring and
`mut` patterns are rejected; create a mutable local inside the body when needed. Multiple
immutable implicit arguments can share the context borrow.

A mutable implicit argument must be the only one that reads from the context, and requires a
`&mut self` receiver. It reads through `get_field_mut`, which borrows the entire context
exclusively. An owned argument beside it is refused as well, so take the value in another function
and pass it on as a regular argument. The argument’s type determines whether access is mutable; a
mutable receiver alone does not.

Mutable forms mirror the shared access rules. `&mut T` borrows a field directly, `&mut str` uses
`AsMut<str>`, `&mut [T]` uses `AsMut<[T]>`, `Option<&mut T>` uses `.as_mut()`, and
`Option<&mut str>` borrows an `Option<String>` through `.as_deref_mut()`.

[`MRef<'_, T>`](type-level-primitives.md) always performs a shared read. It borrows a `T` field and
wraps it as `MRef::Ref(..)`, even with a `&mut self` receiver. It does not have a mutable
counterpart and lets the body accept an owned-or-borrowed value.

Use `#[implicit]` in a `#[cgp_fn]`, in the methods of a `#[cgp_impl]` provider, or, since `cgp`
v0.9.0, in the functions of a `#[cgp_module]`. Each generates the same access operations; in a
provider and a module, the field bounds of all methods join one `where` clause, so two bare
arguments cannot read one field as two types. In a `#[cgp_impl]`, an argument cannot have an
associated type that the block sets: `count: Self::Output` fails with an `E0275`, so write the
type itself.

### Reading from another argument

Since `cgp` v0.9.0, `#[implicit(in request)]` reads the field from `request`, an earlier argument of
the same function, instead of from the context. That argument is the **source**. The bound goes on
the source's type, `Request: HasField<Symbol!("recipient"), …>`, so the function works for every
type with the field and needs no getter trait:

```rust
#[cgp_fn]
#[use_type(HasUserIdType.UserId)]
pub fn is_recipient<Request>(
    &self,
    user: &UserId,
    request: &Request,
    #[implicit(in request)] recipient: &UserId,
) -> bool
where
    UserId: PartialEq,
{
    user == recipient
}
```

On v0.8.0, declare a getter trait on the request's type and bound the type by it, as
`Request: HasRecipient<Self>`:

```rust
#[cgp_auto_getter]
#[use_type(HasUserIdType.UserId in App)]
pub trait HasRecipient<App> {
    fn recipient(&self) -> &UserId;
}
```

The access forms and the getters work as they do on the context. A getter comes before `in`, as
`#[implicit(CloneField in request)] name: String`. These rules apply to the source:

- **Order:** the source stands before the argument that reads from it, and may be a regular or an
  implicit argument.
- **Type:** the source is a `T`, a `&T`, or a `&mut T`, where `T` is an abstract type, a generic
  parameter, `Self`, or a concrete type. The macro rejects a `&str`, a slice, a trait object, an
  `Option<&T>`, an `MRef`, an `impl Trait`, a name inside a pattern, and a type with an elided
  lifetime, as `&Request<'_>`, each with a message that names the form to write.
- **Mutability:** a read from a source is shared or owned, never `&mut`.
- **Receiver:** a function whose implicit arguments all have a source may leave `self` out.
- **In a `#[cgp_impl]`:** the source's type cannot be an associated type that the block defines, so
  write `request: Request` rather than `request: Self::Request`.
- **Concrete types:** a function that names the struct, as `config: &AppConfig`, reads `config.host`
  and needs no source.

An implicit argument can be the source of a later one, so a function reads a nested field without
fixing the types on the way:

```rust
#[cgp_fn]
#[impl_generics(Config, Database)]
pub fn database_url(
    &self,
    #[implicit] config: &Config,
    #[implicit(in config)] database: &Database,
    #[implicit(in database)] host: &str,
) -> String {
    format!("db://{host}")
}
```

A function that returns a borrow of a regular source names its lifetime, because the elided
lifetime of the result belongs to `&self`. A function that does not use `self` can leave it out
instead. The named lifetime is a parameter of the generated trait, so a bound on it is written
`for<'a> ServerName<'a>`, also in `#[uses]`. Through a chain, the type of each link that the
signature does not name also needs a bound, or the function fails with `E0309`. Here,
`HasServerTypes` declares the three abstract types, and the bound is `Server: 'a`:

```rust
#[cgp_fn]
#[use_type(HasServerTypes.{Config, Server, Name})]
pub fn server_name<'a>(
    &self,
    config: &'a Config,
    #[implicit(in config)] server: &Server,
    #[implicit(in server)] name: &Name,
) -> &'a Name
where
    Server: 'a,
{
    name
}
```

A chain of references from `self` ties its result to `&self` as written. It needs the bound only for
a link whose type is a generic parameter, as `Config: 'a` with `&'a self`.

## `#[uses]`

Use `#[uses(...)]` to declare the traits a function or provider implementation requires of its
context. It adds a `Self` bound for each listed trait, allowing the body to call its methods. For
example, `#[uses(RectangleArea)]` generates `Self: RectangleArea`.

The imported trait can be an ordinary Rust trait. `#[uses(Display)]` and `#[uses(AsRef<[u8]>)]` are
accepted and preferred over equivalent handwritten bounds. The following function imports
`RectangleArea` and combines it with an implicit scale factor:

```rust
#[cgp_fn]
#[uses(RectangleArea)]
pub fn scaled_rectangle_area(&self, #[implicit] scale_factor: f64) -> f64 {
    self.rectangle_area() * scale_factor * scale_factor
}
```

The generated impl requires both `RectangleArea` and the `scale_factor` field. The imported
trait remains an impl-side dependency and is not added to the generated trait.

Prefer the simple `TraitIdent<Params>` form for trait imports. Associated-type bindings such as
`HasErrorType<Error = AppError>` are also accepted, but use the [`#[use_type]` equality
form](abstract-types.md) for abstract types. `#[use_type(HasErrorType.{Error = AppError})]` adds the
bound and rewrites references to the type.

Combine trait imports in one comma-separated attribute, such as
`#[uses(CanQueryUserBalance, CanRaiseHttpError<ErrNotFound, String>)]`. `#[uses]` works on both
`#[cgp_fn]` and `#[cgp_impl]`, and since `cgp` v0.9.0 on a [`#[cgp_module]`](#cgp_module), and the
imported trait can be defined through either form.

## `#[extend]` and `#[extend_where]`

Use `#[extend(...)]` for a public supertrait requirement. `#[uses]` adds a hidden implementation
dependency, while `#[extend]` adds a bound that every implementor must satisfy and callers can rely
on. In `#[cgp_fn]`, it adds both the supertrait and an impl bound; ordinary function `where` clauses
affect only the impl.

The example uses `HasScalarType` to show the supertrait’s effect on the method signature. In
application code, prefer `#[use_type]` for abstract-type supertraits and reserve `#[extend]` for
supertraits that contribute methods:

```rust
pub trait HasScalarType {
    type Scalar: Clone + Mul<Output = Self::Scalar>;
}

#[cgp_fn]
#[extend(HasScalarType)]
pub fn rectangle_area(
    &self,
    #[implicit] width: Self::Scalar,
    #[implicit] height: Self::Scalar,
) -> Self::Scalar {
    width * height
}
// → pub trait RectangleArea: HasScalarType { fn rectangle_area(&self) -> Self::Scalar; }
```

`#[extend]` accepts the simplified `TraitIdent<Params>` form used by `#[uses]`. It also works on
`#[cgp_component]`, where it is the preferred syntax for non-type supertraits. Use
`#[use_type]` when signatures name an imported associated type, because it adds the supertrait and
rewrites the type references.

A component's supertrait binds its callers, not its providers. The provider trait carries it as a
`where` bound on the context, which an impl must prove rather than inherit, so every `#[cgp_impl]`
provider of a `#[extend(HasName)]` component also writes `#[uses(HasName)]`, even when its body does
not call `name()`. Without it the provider fails with `E0277` (`__Context__: HasName` is not
satisfied), which `cargo cgp check` reports as `[CGP-E036]`.

`#[extend_where(...)]` adds `where` predicates to the trait generated by `#[cgp_fn]`. It accepts
arbitrary predicates, including associated-type equality, so it can place a public requirement on a
generic parameter:

```rust
#[cgp_fn]
#[extend_where(Scalar: Clone)]
pub fn rectangle_area<Scalar>(/* … */) -> Scalar
where
    Scalar: Mul<Output = Scalar>,
{ /* … */ }
// → pub trait RectangleArea<Scalar> where Scalar: Clone { fn rectangle_area(&self) -> Scalar; }
```

`#[extend_where]` makes a bound a precondition for using the trait; it does not make callers inherit
that bound. In the example, `Scalar: Mul` remains an impl-side dependency, while `Scalar: Clone`
appears on the trait. Generic callers must still state `Scalar: Clone` themselves. Supertraits added
by `#[extend]` are available to callers through their trait bound.

Moving a bound onto the trait makes invalid uses fail earlier. `Ctx: RectangleArea<NoClone>`
produces `E0277` with a `required by a bound in RectangleArea` note. If `Clone` remained only on the
impl, the generic bound would be accepted until a concrete context required that impl.

## `#[cgp_module]`

Since `cgp` v0.9.0, use `#[cgp_module]` when several functions with one implementation share the
concrete types they build and read, and those types hold the context's abstract types. The
attribute turns an inline module into one blanket trait: the public functions become its methods,
and the public structs, enums, and type aliases become its associated types. Every context that
meets the module's dependencies gains the trait, without wiring. A module is no component, so
`check_components!` cannot name it, and what a context lacks shows at the first call. Require the
trait in a function, as `fn check<C: Transfers>() {}`, to find it earlier. On v0.8.0, write a
`#[cgp_fn]` per function instead.

The trait takes the module's name in PascalCase, so `transfers` gives `Transfers`, unless the
attribute names it, as `#[cgp_module(CanTransfer)]`. The trait and each `pub` type also become names
of the parent module, where they hide a name of Rust's prelude, such as `Send` or `Result`. A module
named like one of its types, such as `transfer` beside `pub struct Transfer`, is rejected, since the
trait would take the type's name. This module holds one type, two public functions, and a private
helper:

```rust
#[cgp_type]
pub trait HasCurrencyType {
    type Currency: Clone + PartialEq;
}

#[cgp_type]
pub trait HasQuantityType {
    type Quantity: Clone + PartialOrd;
}

#[cgp_module]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity)]
pub mod transfers {
    use super::{HasCurrencyType, HasQuantityType};

    /// An amount of money in one currency.
    #[bounds(Clone)]
    #[derive(Clone, Debug, PartialEq)]
    pub struct Amount {
        pub currency: Currency,
        pub quantity: Quantity,
    }

    /// Builds an amount.
    pub fn new_amount(currency: Currency, quantity: Quantity) -> Amount {
        Amount { currency, quantity }
    }

    /// Checks an amount against the context's limit.
    pub fn within_limit(&self, #[implicit] max_quantity: &Quantity, amount: &Amount) -> bool {
        self.same_kind(amount) && amount.quantity <= *max_quantity
    }

    fn same_kind(&self, #[implicit] base_currency: &Currency, amount: &Amount) -> bool {
        amount.currency == *base_currency
    }
}
```

A context that fixes the abstract types and holds both fields gets every method:

```rust
#[derive(HasField)]
pub struct App {
    pub base_currency: String,
    pub max_quantity: u64,
    pub balance: Amount<App>,
}

delegate_components! {
    App {
        type currency_type_provider::Currency = String;
        type quantity_type_provider::Quantity = u64;
    }
}

// App::new_amount("EUR".into(), 5), then app.within_limit(&amount)
```

The module accepts structs, enums, type aliases, functions, and `use` declarations, `pub use`
included, and rejects every other item kind, a module without an inline body, and an item with a
restricted visibility such as `pub(crate)`, which the module itself may have. The macro emits the
module private under its own name and re-exports its contents with the module's visibility, as
`pub use transfers::*;`, so the parent reaches the trait and the types.

### Module-level attributes

The module takes `#[cgp_fn]`'s companion attributes, `#[use_type]`, `#[uses]`, `#[extend]`,
`#[extend_where]`, `#[impl_generics]`, `#[use_provider]`, `#[handle_error]`, and `#[handle_log]`,
each applying to every item. On an item inside the module they are rejected, with a message that
names the module-level form; `#[implicit]` stays on an argument, and ordinary attributes such as
docs, `#[derive]`, and `#[cfg]` stay on their items. The functions share one expansion, which sets
these rules:

- **Paths resolve inside the module.** The generated code lives there, so the body imports the
  traits the attributes name, as `use super::{HasCurrencyType, HasQuantityType};`. A missing import
  fails with "cannot find trait" on the attribute. An `#[async_trait]` module imports
  `use cgp::prelude::async_trait;` in its body.
- **One `where` clause:** both impls carry every module-level bound and every function's
  implicit-argument and `#[handle_error]` or `#[handle_log]` bounds. Every function therefore
  requires what any function needs, here both fields, and the functions call each other in either
  direction. Two functions that read one field as different types are rejected.
- **Calls:** a function calls another as `self.name(...)` or `Self::name(...)`; a bare `name(...)`
  fails with `E0425`.
- **Function generics:** stay on the method, unlike `#[cgp_fn]`, which lifts them onto the trait.
  An implicit argument whose type or getter names a method generic is rejected, and so is a
  [source](#reading-from-another-argument) whose type names a method generic or a lifetime of the
  method; declare the parameter in `#[generics]`.

`#[generics(...)]` gives both traits and both impls lifetime, type, and const parameters of their
own, with inline bounds and, for a type or a const, an optional default, which stays on the traits.
A parameter named like an imported alias, the name an import is written as, such as `Money` in
`{Currency as Money}`, is rejected. Every module type of the module takes the context and every
parameter, and a consumer names the instantiation, as `<App as Tags<u8>>::tag(...)`:

```rust
#[cgp_module]
#[use_type(HasCurrencyType.Currency)]
#[generics(T: Clone + Debug + PartialEq)]
pub mod tags {
    use super::HasCurrencyType;
    use core::fmt::Debug;

    #[derive(Clone, Debug, PartialEq)]
    pub struct Tagged {
        pub currency: Currency,
        pub tag: T,
    }

    pub fn tag(currency: Currency, tag: T) -> Tagged {
        Tagged { currency, tag }
    }
}
```

In a module over a lifetime and a const, as `#[generics('a, T, const N: usize = 3)]`, every module
type takes the module's lifetimes first, before its own, and a const keeps its type, so the alias
reads `Tag<'a, Context, T, const N: usize = 3>`. A type that borrows an abstract type for a module
lifetime, as `pub currency: &'a Currency`, needs `<Self as HasCurrencyType>::Currency: 'a` on the
impl, which the macro does not add; write it as `#[uses(HasCurrencyType<Currency: 'a>)]`, or as
`#[extend_where(Currency: 'a)]`, which also binds the traits. Without it the impl fails with
`E0309`, "the associated type `<__Context__ as HasCurrencyType>::Currency` may not live long
enough". A module type's own lifetime or const named like a `#[generics]` one is rejected.

### Module types

A module type **captures** when it mentions an abstract type, a `#[generics]` parameter, or `Self`,
directly or through another module type, and every type of a module with `#[generics]` captures.
Each capturing struct or enum moves into a hidden inner module, called after the module with
`_types`, over the abstract types it mentions and every module generic, as
`transfers_types::Amount<Currency, Quantity>`, with the module's lifetimes first, as
`tags_types::Tag<'a, Currency, T, const N: usize>`. Each capturing module type, type aliases
included, also gets an alias with its own name over the context's projections, which takes the
context and every module generic, as `Amount<Context>` or `Tag<Context, T>`:

- **Derives:** the struct keeps its name and the user's derives, which then bound the abstract
  types, so `#[derive(Clone, Debug)]` works for a context that is neither `Clone` nor `Debug` as
  long as its currency and quantity are.
- **Context fields:** a context stores a module type through the alias, as `Amount<App>`. A field
  typed `<App as Transfers>::Amount` overflows with `E0275`, and so does `Amount<App>` when a type
  trait behind it has `Send` as a supertrait; see [abstract
  types](abstract-types.md#fields-of-a-contexts-own-abstract-types).
- **Inside the module:** write the bare name everywhere, also in an attribute, as
  `#[handle_error(TransferError)]` or `#[bounds(PartialEq<Quote>)]`; `TransferError<Self>` there
  has one argument too many (`E0107`). In a signature or a body's type position, a public type
  becomes `Self::Amount` and a private one its alias over `Self`; in a struct literal or a
  pattern, `transfers_types::Amount`, whose parameters the compiler infers.
- **`Self` and unused parameters:** `Self` in a module type's body is the context. The macro adds no
  field, so hold every parameter a type does not use in `PhantomData`, as
  `pub struct Wrapper { pub inner: T, pub context: PhantomData<(Self, U)> }`; a missing one fails
  with `E0392` ("type parameter `U` is never used") or `E0091` ("type parameter `Context` is never
  used"). A type over abstract types imported `in` another context names the context the same way,
  and a unit struct in a generic module becomes `pub struct Marker(pub PhantomData<(Self, T)>);`. A
  module lifetime a type does not borrow for goes in `PhantomData<&'a ()>` ("lifetime parameter
  `'a` is never used"), and a const needs no field. A derive on a type holding `PhantomData<Self>`
  requires the context itself to implement the trait.
- **Types without abstract types:** in a module without `#[generics]`, a `pub struct Marker;` that
  mentions no abstract type and no `Self` stays as written, and its associated type is the type
  itself, opaque to generic callers.
- **Own type parameters:** `pub struct Tagged<V>` becomes the generic associated type
  `type Tagged<V>;`, which an open import names with its arguments, as `Tags<u8>.{open Tagged<V>}`,
  and a consumer otherwise names by hand, as `<Self as Tags<u8>>::Tagged<V>`. A public type with a
  lifetime parameter is rejected.

`#[bounds(...)]` on a public module type declares the bounds of its associated type, as
`type Amount: Clone;`, so every consumer of a plain import may clone it. Both impls then require
`Amount<Self>: Clone`, so a context whose abstract types fail the bound loses every function of the
module. `#[bounds]` on a function or a private type is rejected.

### Known issues

These cases are rejected, unsupported, or worth recognizing in a diagnostic:

- **Impl blocks:** an impl block inside the module is rejected; write a `Display` impl outside it,
  as `impl<C: Display, Q: Display> Display for transfers_types::Amount<C, Q>`.
- **Relative paths:** a type that captures stands one module deeper, so `super::Rate` does not
  resolve in its fields, its attributes, or the links of its doc comments; write `use super::Rate;`
  in the module, and then `Rate`, or start the path at `crate::`.
- **A derive that replaces one of Rust's own,** after `use derive_more::Debug;`, is ambiguous on
  such a type (`E0659`); write `#[derive(derive_more::Debug)]`.
- **A CGP module `transfers_types` beside `transfers`** clashes with the inner module (`E0659`);
  rename one.
- **A turbofish on a type that captures,** as `Tagged::<u8> { .. }`, fails with `E0107`, since the
  inner item has more parameters. Leave it out, or annotate the binding, as
  `let tagged: Tagged<u8> = Tagged { .. };`.
- **An alias that captures, in another module type's body,** needs every argument written, as
  `Pair<u8, u8>` for `type Pair<X, Y = X>`. A surplus argument there is dropped without an error.
- **Names in a macro's call or a `use`:** the rewrite sees only bare names. Inside `matches!`,
  `vec!`, or `raise_error!`, write `Outcome::<Self>::Held(_)` or the inner path,
  `transfers_types::Outcome::Held(_)`, which also builds a tuple struct there. Import variants as
  `use transfers_types::Outcome::*;`, and give an alias in an expression its context, as
  `Items::<Self>::new()`. A path such as `self::Amount` fails with `E0107`.
- **Nested items:** a nested `fn` or `struct` in a body cannot name a module type that captures
  (`E0107`, or `E0423` for a constructor). Use a private function of the module.
- **Unsized types:** a module type cannot hold `Box<Text>` for an abstract `type Text: ?Sized`
  (`E0277`). Give the struct a parameter `B: ?Sized`, and write `Page<Text>` in the functions.
- **A clashing supertrait:** a supertrait from `#[extend]` that declares the same associated type
  name makes `Self::Amount` ambiguous (`E0221`); rename the module type.
- **`#[cfg]` on an item that adds a predicate** is unsupported, since the shared `where` clause
  keeps it: a context still needs the fields of a function that is switched off, and a type with
  `#[bounds]` that is switched off fails with `E0425`. Write two modules of one name, each under
  its `#[cfg]`.
- **A private type that names `Self`,** directly or through another module type, needs
  `where Self: Sized` on each function whose signature names it (`E0277`, "the size for values of
  type `Self` cannot be known at compilation time"); a body that only builds or reads it needs
  none. In the argument of an import or in a `#[generics]` bound, such a type needs
  `#[extend(Sized)]` on the module.
- **Diagnostics** name the inner items, as `transfers_types::Amount<String, u64>` for `Amount<App>`.

To build or read a module type in code outside the module, import it with `#[use_type]`, plain or
open, as [abstract types](abstract-types.md#importing-a-module-type) describes.

### Builder steps in a module

`#[builder(field => method)]` on a `pub` function of the module generates a builder step, as on a
`#[cgp_fn]`, whose impl calls the function through the module trait. It is the one companion
attribute that a function inside the module takes. The module's one blanket impl sets these limits:

- **Shared requirements:** a context gets the module trait only when it meets the requirements of
  every function in the module. A step therefore runs only on a partial record holding every field
  that the module's functions read. Put steps that read each other's fields in separate modules or
  in `#[cgp_fn]`s.
- **Module types:** a step may insert a module type over the context's abstract types and
  `#[generics]` parameters, which is the same type over the partial record and the target, as
  `pub report: Report<Ledger>`. A type that mentions `Self`, also as `PhantomData<Self>`, differs
  between the two, so a step on `&self` fails with `E0599` for it. An initializer can insert it.

`#[builder]` on the module itself or on a private function is rejected. See [extensible
data](extensible-data.md#builder-functions) for the steps and the composites that chain them.

## `#[cgp_auto_getter]`

Prefer [implicit arguments](#implicit-arguments) for fields on the provider’s own context, and since
`cgp` v0.9.0 for [fields of another argument](#reading-from-another-argument). They borrow plain
`&T` arguments without cloning and cover fields used by several providers. A getter trait adds a
named accessor such as `self.name()`, with `#[cgp_auto_getter]` generating access to the field of
the same name. Use a getter when an implicit argument cannot express the required access:

- **Access on another type:** Require a getter bound such as `Request: HasBasicAuthHeader<Self>`
  when a call returns the value, the body builds it, or the body writes the field or reads it at a
  certain point. On v0.8.0, every field on a type other than the context needs a getter.
- **Named accessor:** Expose an accessor that other code requires through `#[uses(HasName)]` or
  a supertrait.
- **Abstract field type:** Infer an associated type from the field while keeping it abstract for
  callers.

The macro does not accept arguments and preserves the trait definition. It adds a blanket impl over
`__Context__` that selects the field using the method name as a `Symbol!` tag:

```rust
#[cgp_auto_getter]
pub trait HasName {
    fn name(&self) -> &str;
}

// generated:
impl<__Context__> HasName for __Context__
where
    __Context__: HasField<Symbol!("name"), Value = String>,
{
    fn name(&self) -> &str {
        self.get_field(PhantomData::<Symbol!("name")>).as_ref()
    }
}
```

Auto-getters use the same access rules as implicit arguments, except that a `&str` or
`Option<&str>` getter reads only a `String`. A `Box<str>` or a `&'static str` field serves an
argument `name: &str` and not the getter, so turning an argument into a getter can lose a context.
Shared getters borrow or copy according to the return type. Mutable getters require a `&mut self`
receiver and use `get_field_mut`. Since `cgp` v0.9.0, an owned getter return copies through
`copy_value`, and its declared return type must be `Copy`. A non-`Copy` return therefore fails at
the trait's definition, which `cargo cgp check` reads as `[CGP-E071]` with a help to return a
reference, or to declare the `Copy` bound that a generic return lacks. On v0.8.0, owned returns
cloned instead.

The return type determines the field type and read operation:

| Return type | Field type or bound | Operation |
| --- | --- | --- |
| `&T` | `T` | Borrow directly |
| `&str` | `String` | `.as_ref()` |
| `Option<&T>` | `Option<T>` | `.as_ref()` |
| `Option<&str>` | `Option<String>` | `.option_as_ref()` |
| `&[T]` | `AsRef<[T]>` | `.as_ref()` |
| `MRef<'_, T>` | `T` | Wrap the borrow as `MRef::Ref(..)` |
| Owned path, tuple, or array | Matching field type (`Copy` since `cgp` v0.9.0) | copied through `copy_value` since `cgp` v0.9.0; `.clone()` on v0.8.0 |
| `&mut T` | `T` | Borrow mutably |
| `&mut str` | `String` | `.as_mut()` |
| `&mut [T]` | `AsMut<[T]>` | `.as_mut()` |
| `Option<&mut T>` | `Option<T>` | `.as_mut()` |
| `Option<&mut str>` | `Option<String>` | `.as_deref_mut()` |

[`MRef`](type-level-primitives.md) lets an accessor return an owned or borrowed value; the generated
getter supplies the borrowed form.

A getter takes its access mode from the receiver, not the return type, which differs from an
implicit argument. So a `&mut self` getter returning a shared `Option<&T>` or `Option<&str>` fails
with `E0308`, because the body converts with `.as_mut()`; return `Option<&mut T>` or take `&self`.

Both families recognize a form by its shape. Since `cgp` v0.9.0, a type in parentheses or from a
`$t:ty` fragment of a `macro_rules!` macro reads as the type inside, and a path that ends in
`Option` or `MRef` counts as the bare name. On v0.8.0, write the plain form, since a borrow spelled
in one of these ways is read by value: it fails with `E0637` or asks for an unsized field, unless
its lifetime is written, as in `&'static str`.

The `Option<&T>` form needs a sized `T`, in a getter and an implicit argument alike. The macro
rejects `Option<&[T]>` and `Option<&dyn Trait>` with a message naming the sized container to read,
such as `Option<&Vec<T>>` from an `Option<Vec<T>>` field. An unsized type named by a path, such as
`Option<&Path>`, reaches the compiler as an `E0277` on the attribute; return `Option<&PathBuf>`
instead. A plain `&Path` or `&dyn Trait` compiles, and no context can have its field, so use
`&PathBuf` or `&Box<dyn Trait>`. A field that holds a `'static` borrow is read by value through a
type alias, as `type Label = &'static str;`.

A trait can declare several getter methods. Each method selects its own field and generates a
corresponding bound and body. For example, `fn width(&self) -> &f64; fn height(&self) -> &f64;`
generates access to both fields.

A single-method getter can infer a local associated type from its field. Declare exactly one
method returning `&Self::AssocType`, or `&mut Self::AssocType`, `MRef<'_, Self::AssocType>`, or
the type itself when it is `Copy`. The macro adds an impl parameter for the associated type and
binds it through the field’s `Value`:

```rust
#[cgp_auto_getter]
pub trait HasName {
    type Name: Display;
    fn name(&self) -> &Self::Name;
}
// → impl<__Context__, __Type__> HasName for __Context__
//   where __Type__: Display, __Context__: HasField<Symbol!("name"), Value = __Type__>
//   { type Name = __Type__; … }
```

The bound may name `Self`, a supertrait's type, as `type Reason: Into<Self::Error>`, or an imported
type. Since `cgp` v0.9.0, the type may also be named like the trait in its bound, as
`type Error: Error`. On v0.8.0, such a type fails with an `E0404`, because the impl's parameter has
the type's own name and hides the trait. Write the bound by its path there, as
`type Error: core::error::Error`.

A getter can read from another type by accepting a typed reference as its first argument. The first
argument need not be `self`, so the context can name a type whose field the getter reads:

```rust
#[cgp_auto_getter]
pub trait HasFooBar: HasFooType + HasBarType {
    fn foo_bar(foo: &Self::Foo) -> &Self::Bar;
}
// → bound falls on __Context__::Foo, not on the context:
//   __Context__::Foo: HasField<Symbol!("foo_bar"), Value = __Context__::Bar>
//   and the method is called as an associated function: App::foo_bar(&foo)
```

The macro rewrites `Self` in argument and return types to the context type. A shared or mutable
first reference determines the access mode. This supports field access on another type. Since
`cgp` v0.9.0, a function that only reads the field of its own argument uses `#[implicit(in foo)]`
instead.

A getter may accept one additional `PhantomData` argument, as in
`fn foo(&self, _tag: PhantomData<Foo>) -> &Foo;`. The generated method preserves that argument but
does not use it for field lookup. Other additional argument types are rejected. `#[cgp_getter]` uses
the same parser and accepts both method forms.

A context with a matching `HasField` impl gains the auto-getter without wiring. The field name must
match the method name, and the generated implementation cannot be replaced. A default body on the
method is accepted and never used. The attributes of a component, `#[prefix]`, `#[derive_delegate]`,
and `#[derive_dyn]`, are accepted and do nothing. So are `#[derive_dispatch]` and
`#[derive_dyn_dispatch]`, apart from an error for a method without a `#[dispatch]` marker.
`#[cgp_getter]` takes the first two and refuses the others. Use `#[cgp_getter]` only when the
context needs to choose a different source field or provider.

Use [`#[use_type]`](abstract-types.md) with `in Context` when a getter’s return type belongs to a
generic parameter rather than `Self`. This supplies the required bound and avoids handwritten
projections:

```rust
#[cgp_auto_getter]
#[use_type(HasUserIdType.UserId in App)]
pub trait HasLoggedInUser<App> {
    fn logged_in_user(&self) -> &Option<UserId>;
}
```

The `in App` clause adds `App: HasUserIdType` to the generated trait and rewrites `UserId` to
`<App as HasUserIdType>::UserId`. The plain `<App>` parameter is sufficient; neither the bound nor
the qualified path needs to be repeated.

## `#[cgp_getter]` and `UseField`

Reserve `#[cgp_getter]` for contexts that must select a getter’s source field or provider through
[wiring](wiring.md). It defines a full [component](components.md) and accepts the same method
forms as `#[cgp_auto_getter]`. On v0.8.0, the bound of an associated type cannot name `Self`, a
supertrait's type, or an import there, as in `type Name: Into<Self::Error>` (`E0220`), which
`#[cgp_auto_getter]` accepts. Prefer implicit arguments or auto-getters for routine access.

The provider name defaults to the trait name with a leading `Has` removed and `Getter` appended.
`HasName` therefore produces `NameGetter` and `NameGetterComponent`. Override the provider name
with an argument such as `#[cgp_getter(GetName)]`. A trait whose name does not start with `Has`
has no default and must pass one, or it fails with ``the `provider` key must be given``. Since
`cgp` v0.9.0, `Has` counts only as a word, so `trait Hashes` has no default either. On v0.8.0, its
default is `hesGetter`.

The generated `UseField<Tag>` impl lets wiring select a field independently of the method name.
`UseField` is a zero-sized provider containing only `PhantomData`; it is named in wiring and never
instantiated. Here, the `name` method reads `first_name`:

```rust
#[cgp_getter]
pub trait HasName {
    fn name(&self) -> &str;
}

#[derive(HasField)]
pub struct Person {
    pub first_name: String,
}

delegate_components! {
    Person {
        NameGetterComponent: UseField<Symbol!("first_name")>,
    }
}
// person.name() now reads the first_name field
```

The entry `NameGetterComponent: UseField<Symbol!("first_name")>` selects the field for `name`. The
generated provider impl leaves the field tag generic, while an auto-getter fixes it to the method
name.

`#[cgp_getter]` also generates a `UseFields` provider that reads fields by method name. Only a
single-method getter receives the `UseField<Tag>` impl and the `WithProvider` adapter, since both
presuppose one field; a multi-method getter wired to `UseField` fails with an unmet `IsProviderFor`
bound that never mentions the method count, so wire `UseFields` or split the trait.

Use `UseFieldRef<Tag, Value>` when `AsRef` or `AsMut` converts the stored field to the exposed
type, for a getter returning `&Value` with `Value` sized. For example, a
`fn config(&self) -> &Config` getter wired to `WithFieldRef<Symbol!("config"), Config>` reads a
field holding a wrapper that implements `AsRef<Config>`. It cannot serve a `-> &str` getter, since
`str` is unsized and the getter macros already read a `String` field for that return type; plain
`UseField` covers `&str`, `&[T]`, and `Option<&T>` returns. Import this provider from
`cgp::core::field::impls`; it is not in the prelude, and a getter component takes it only through
its `WithFieldRef` alias.

`WithField` and `WithFieldRef` are the `WithProvider` aliases for `UseField` and `UseFieldRef`; see
[wiring](wiring.md). An entry such as `NameGetterComponent: WithField<Symbol!("first_name")>`
supplies the getter from that named field.

## Reaching a nested field with `ChainGetters`

Use `ChainGetters<Getters>` to reach a field through nested values. It applies a `Product!` list of
field getters in order, passing each returned reference to the next, and wires inside
`WithProvider`, since it implements the foundational `FieldGetter` rather than the getter's own
provider trait. This chain reads a timeout through the context's configuration and connection:

```rust
use cgp::core::component::WithProvider;
use cgp::core::field::impls::ChainGetters;

delegate_components! {
    App {
        TimeoutGetterComponent: WithProvider<
            ChainGetters<Product![
                UseField<Symbol!("config")>,     // App    -> Config
                UseField<Symbol!("connection")>, // Config -> Connection
                UseField<Symbol!("timeout")>,    // Connection -> Duration
            ]>,
        >,
    }
}
```

Each step is a `FieldGetter` provider, usually `UseField`, applied to the value the preceding step
returned. Wired without `WithProvider`, the chain fails the check with an unsatisfied
`IsProviderFor<TimeoutGetterComponent, App>`. A chain only reads, so a `&mut self` getter over a
nested field is written by hand. `ChainGetters` is a zero-sized provider selected through wiring,
so the chain replaces a custom provider that would traverse the nested fields manually.

## Explicit getter implementations

A getter can be implemented directly as an ordinary Rust trait. This is useful when the context
lacks `HasField` or stores the value under a different name. The macros generate access code, but
the consumer trait still supports a concrete impl:

```rust
pub struct Person {
    pub full_name: String,
}

impl HasName for Person {
    fn name(&self) -> &str {
        &self.full_name
    }
}
```

The direct impl requires only ordinary Rust trait knowledge. `HasField`, blanket impls, and getter
macros automate this access when useful.

## Choosing between the constructs

Use `#[implicit]` by default when a provider reads its own context’s fields, and since `cgp` v0.9.0
`#[implicit(in foo)]` for the fields of another argument. This keeps the dependency local and works
even when several providers read the same field.

Use a getter trait for a value that is not an argument, a write to another type, a named accessor
required by other code, or a field-inferred associated type. On v0.8.0, use one for every field on
another type. Choose `#[cgp_auto_getter]` for fields matching the method name and
`#[cgp_getter]` with `UseField` when wiring must select the source field.

Use `#[cgp_fn]` for an operation with one implementation and a full [component](components.md) for
interchangeable providers. These forms can share the same field-access traits and rules. Since
`cgp` v0.9.0, use `#[cgp_module]` when several one-implementation functions share concrete types
that hold abstract types.

## Further reference

These online references describe these constructs:

- [`#[cgp_fn]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/macros/cgp_fn.md)
- [`HasField`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/traits/has_field.md)
- [`ValueGetter`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/traits/value_getter.md)
- [`#[implicit]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/implicit.md)
- [`#[uses]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/uses.md)
- [`#[extend]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/extend.md)
- [`#[extend_where]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/extend_where.md)
- [`#[cgp_module]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/macros/cgp_module.md),
  since `cgp` v0.9.0
- [`#[generics]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/generics.md)
  and [`#[bounds]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/bounds.md),
  since `cgp` v0.9.0
- [`#[builder]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/builder.md),
  since `cgp` v0.9.0
- [`#[cgp_auto_getter]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/macros/cgp_auto_getter.md)
- [`#[cgp_getter]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/macros/cgp_getter.md)
- [`UseField`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/use_field.md)
- [`UseFieldRef`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/use_field_ref.md)
- [`CopyField`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/traits/value_getter.md) and
  [`CloneField`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/traits/value_getter.md),
  since `cgp` v0.9.0
- [implicit-arguments concept](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/concepts/implicit-arguments.md)
