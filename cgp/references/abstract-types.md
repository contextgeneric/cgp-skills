# Abstract types

An abstract type lets generic code use an associated type while each context chooses its concrete
form. A CGP abstract-type trait declares that type, and wiring selects it for the context.

## The idea

An abstract-type trait names a type without fixing its concrete form. For example,
`trait HasNameType { type Name; }` lets generic code refer to `Self::Name` instead of choosing
`String` or another concrete type. The context supplies the type, just as it supplies the values a
provider needs through getters.

Providers can reuse the same abstract type across contexts with different concrete choices. Code
written in terms of `Self::Name` can work with `String`, `&'static str`, or a custom name type. The
abstraction remains an ordinary Rust associated type: generic functions require
`Context: HasNameType` and use `Context::Name`. CGP adds macros for declaring and wiring the trait.

## Direct implementation

Implement an abstract-type trait directly to choose a concrete type for a context. In this example,
the ordinary Rust impl sets `Person::Name` to `String`:

```rust
#[cgp_type]
pub trait HasNameType {
    type Name;
}

pub struct Person;

impl HasNameType for Person {
    type Name = String;
}
```

The direct impl fixes `Person::Name` to `String` for generic code using `HasNameType`. Use this form
to explain abstract types to newcomers: the context implements a trait and specifies its associated
type. The wiring form below makes the same choice through a delegation table.

## Making a type swappable with `#[cgp_type]`

`#[cgp_type]` generates a component whose associated type can be selected through wiring. Apply it
to a trait with exactly one associated type and without methods. It generates the consumer trait,
provider trait, blanket impls, and component marker that `#[cgp_component]` would generate, with
impls forwarding the associated type:

```rust
#[cgp_type]
pub trait HasNameType {
    type Name;
}
```

The associated type determines the default provider name. `type Name;` produces `NameTypeProvider`
and `NameTypeProviderComponent`. Override the provider name with an argument such as
`#[cgp_type(ProvideName)]`. The associated type must be sized, and cannot have parameters or a
`where` clause. For an unsized or generic associated type, use `#[cgp_component]` with a provider
written by hand.

Bounds on the associated type apply throughout the expansion. For example, `type Name: Clone;`
requires the concrete type selected by the context to implement `Clone`. Since `cgp` v0.9.0, a bound
may also name the context as `Self`, a supertrait's type as `Self::Amount`, or an imported type, as
`type Price: Into<Amount>;` under `#[use_type(HasAmountType.Amount)]`, and the type may be named
like the trait in its bound, as `type Error: Error;`. On v0.8.0, a bound may name only the type
itself, as `Self::Name`, and other traits and types by a name that differs from the type's.

`#[cgp_type]` differs from a plain component in one extra blanket impl, for the [`UseType`
provider](#wiring-a-concrete-type-with-usetype). That impl lets a context pick a concrete type
without writing a provider of its own. Since `cgp` v0.9.0, the macro also gives the key a short
name, described next.

## Binding a concrete type with `type`

Since `cgp` v0.9.0, a `type` statement in the wiring table selects the concrete type. Its left side
is a short name of the key, `Name` for `NameTypeProviderComponent`. `#[cgp_type]` writes it into a
module beside the trait, which is called like the provider trait in snake case:

```rust
use crate::types::name_type_provider::Name;

delegate_components! {
    Person {
        type Name = String;
    }
}
```

The statement means the same as the entry `NameTypeProviderComponent: UseType<String>`, the form
that v0.8.0 needs. It stands before the entries of the table and ends with `;`. The key can take
any form that an entry takes:

- **The full key, or a path of the module:** `type NameTypeProviderComponent = String;`, or
  `type name_type_provider::Name = String;`. In the module of the trait itself, write the path
  instead of an import.
- **A key with arguments or parameters:** `type Value<NameTag> = String;`, or
  `type <Tag> Value<Tag> = Vec<Tag>;`, with the parameter in front.
- **A list:** `type [Width, Height] = u32;`.
- **A path:** `type @cgp.core.error.Error = AppError;` in a context that joins a namespace, where
  the plain form conflicts with the namespace's route (`E0119`), and `type @Label.u32 = String;`
  under `open Label;`.

Keep `:` for any other provider, and in the body of a `for` loop.

**Import the short name only in the module that wires the context.** In a signature, a `Name` from
that module is the key. The trait compiles, and the error comes later, as "expected
`NameTypeProviderComponent`". Editors offer this import for an unknown `Error` or `Name` in
ordinary code too, so look for the `…_type_provider` in its path, and write `#[use_type]` instead.

A wrong name on the left side fails in the statement:

- **Another type of that name,** as `std::fmt::Error`: `E0277`,
  `` `std::fmt::Error` is not the key of an abstract type ``. Import the short name, or write
  `type error_type_provider::Error = AppError;`.
- **A trait of that name,** as `std::error::Error`: `E0782`, "expected a type, found a trait".
- **A name that is not in scope:** `E0425`. rustc proposes the import for a type of the same crate,
  and not for `Error`, which is at `cgp::core::error::error_type_provider::Error`.

Since `cargo-cgp` v0.2.0, `cargo cgp check` reports the first two as `[CGP-E063]`, with the path
of the right key in a `help`, and the last as `[CGP-E041]`, with the import as a fix. It also
names the type in two other errors. A context that binds no `Name` reads
``the abstract type `Name` of `HasNameType` is not bound on `Person` ``, and a type without the
bound of `Name` reads as `[CGP-E006]`, which says what the type is bound to and what it requires.

This mistake compiles where the abstract type has no bound: `type Name = Name;` binds the type to
its own key. Give the concrete type its path, as `type Name = model::Name;`.

`IsTypeComponent`, from `cgp::core::component`, marks a key that the statement accepts. A component
from `#[cgp_component]` whose provider trait has an impl for `UseType` can implement it by hand.

## Wiring a concrete type with `UseType`

Wire an abstract-type component to `UseType<T>` to select `T` as its concrete type. This is the
form on `cgp` v0.8.0, and the provider behind the `type` statement. `#[cgp_type]` generates a
blanket provider impl for `UseType<__Type__>` that sets the associated type to `__Type__`, so the
context can name its choice directly in the table:

```rust
delegate_components! {
    Person {
        NameTypeProviderComponent: UseType<String>,
    }
}
```

This entry makes `Person` implement `HasNameType` with `Name = String` without a custom provider.
The selected type must satisfy any associated-type bounds. `UseType<T>` is a zero-sized marker named
in the table and never constructed. It supplies a type much as `UseField` supplies a getter value;
see [functions and getters](functions-and-getters.md).

`#[cgp_type]` generates this blanket impl to supply the associated type from the provider parameter:

```rust
impl<__Type__, __Context__> NameTypeProvider<__Context__> for UseType<__Type__> {
    type Name = __Type__;
}
```

This says `UseType<T>` is a provider that supplies `T` as the abstract type, for any context. If the
associated type carried a bound, that bound would be copied into the impl's `where` clause, so the
concrete type must satisfy it.

`UseType<T>` and `#[use_type]` serve different purposes. The provider struct `UseType<T>` selects a
concrete type through wiring. The attribute `#[use_type]` imports an abstract type into a definition
and rewrites bare uses of its name.

## The built-in `HasType` / `TypeProvider` component

`HasType<Tag>` is CGP's tag-indexed abstract-type component. Its provider trait is `TypeProvider`, and
each tag identifies a separate type choice. A context can therefore select several abstract types
through wiring:

```rust
#[cgp_component(TypeProvider)]
pub trait HasType<Tag> {
    type Type;
}
```

A `#[cgp_type]` trait is a component of its own, and does not use `HasType`. The two meet at the
providers. The macro also generates an impl for `WithProvider<P>`, through which any `TypeProvider`,
such as `UseDelegatedType` below, supplies a named abstract type. `UseType<T>` implements both kinds
of component itself.

Prefer a descriptive trait such as `HasNameType` for routine use. It exposes `Self::Name` and has a
key of its own. `WithType<T>`, an alias in the [WithProvider family](wiring.md), supplies the same
type as `UseType<T>` through the adapter.

## Sharing types between contexts

To share a group of types between contexts, register them under a common prefix, bind them in one
aggregate provider, and forward the prefix to it in each context. Prefer this form to repeated
bindings and to `UseDelegatedType`:

```rust
#[cgp_type]
#[prefix(@app.types in DefaultNamespace)]
pub trait HasUserIdType {
    type UserId;
}

#[cgp_type]
#[prefix(@app.types in DefaultNamespace)]
pub trait HasQuantityType {
    type Quantity;
}

delegate_components! {
    new AppTypes {
        type user_id_type_provider::UserId = String;
        type quantity_type_provider::Quantity = u64;
    }
}

delegate_components! {
    App {
        namespace DefaultNamespace;

        @app.types: AppTypes,
    }
}
```

A new type under the prefix needs only a statement in `AppTypes`. The entry also covers longer
prefixes, such as `@app.types.finance`. On v0.8.0, bind the types in `AppTypes` with `UseType`, as
`QuantityTypeProviderComponent: UseType<u64>`. See [namespaces](namespaces.md) for prefixes.

**A context cannot replace a single type of the shared table.** Its own statement under the prefix
conflicts with the entry (`E0119`). Give a longer prefix to types that contexts choose separately,
and forward only the longer prefixes that a context shares.

**The entry for `@app.types` leaves out the error type,** which stands under `@cgp.core.error`. Bind
it in `AppTypes` too, and forward its key alone, as
`@cgp.core.error.ErrorTypeProviderComponent: AppTypes`.

Check the types on a context that forwards the prefix, with `check_components!`, and not on
`AppTypes`.

For types without a prefix, list their keys in the context, as
`[UserIdTypeProviderComponent, QuantityTypeProviderComponent]: AppTypes`.

## Choosing types with `UseDelegatedType`

`UseDelegatedType<Components>` chooses types from a table that maps tags directly to types. To share
types between contexts, prefer [a common prefix](#sharing-types-between-contexts). The provider
looks up each concrete type in an inner `DelegateComponent` table. Wired directly as
`TypeProviderComponent: UseDelegatedType<Table>`, the key is the `Tag` of `HasType<Tag>`; wired to a
`#[cgp_type]` component through `WithDelegatedType<Table>`, the key is the component's marker, such
as `ScalarTypeProviderComponent`. One provider can then supply several abstract-type components. For
a single concrete type per component, bind the type itself.

`UseDelegatedType` reads the same kind of table as `UseDelegate`, but returns a type. Its
`WithProvider` alias is `WithDelegatedType`. See [wiring](wiring.md) for the corresponding per-value
dispatch of behavior.

## Abstract type as a getter return type

Declare an associated type directly in `#[cgp_auto_getter]` when only that getter needs it. The
field determines the concrete type, so a separate `#[cgp_type]` trait is unnecessary:

```rust
#[cgp_auto_getter]
pub trait HasName {
    type Name;

    fn name(&self) -> &Self::Name;
}
```

The context supplies both the concrete `Name` and the value through its field. This keeps the type
local to the getter that uses it. See [functions and getters](functions-and-getters.md) for the
generated field access.

## Importing an abstract type with `#[use_type]`

Prefer `#[use_type]` when a definition needs an abstract type from another trait. It lets the
definition use a bare name such as `Scalar` or `Error` while the macro generates a qualified path
such as `<Self as HasScalarType>::Scalar`.

Declare imports alongside `#[cgp_fn]`, `#[cgp_impl]`, or `#[cgp_component]` with
`#[use_type(Trait.AssocType)]`. `#[cgp_type]` and the getter macros take it as well, and since
`cgp` v0.9.0 `#[cgp_builder]`, and `#[cgp_module]` at the module level, for every item. The dot
separates the trait from its associated type, including when the trait has a path or generic
arguments, as in `errors::HasErrorType.Error` or `HasFooType<X>.Foo`.

The attribute rewrites the imported name and adds the required trait bound. For `#[cgp_component]`,
it adds a supertrait; for `#[cgp_impl]` and `#[cgp_fn]`, it adds a `where` bound. Here,
`rectangle_area` uses the imported `Scalar` for its fields and return type:

```rust
pub trait HasScalarType {
    type Scalar: Clone + Mul<Output = Self::Scalar>;
}

#[cgp_fn]
#[use_type(HasScalarType.Scalar)]
fn rectangle_area(
    &self,
    #[implicit] width: Scalar,
    #[implicit] height: Scalar,
) -> Scalar {
    width * height
}
```

The expansion qualifies each `Scalar` and adds the trait requirements. Since `cgp` v0.9.0, the
resulting trait and impl are:

```rust
pub trait RectangleArea: HasScalarType {
    fn rectangle_area(&self) -> <Self as HasScalarType>::Scalar;
}

impl<Context> RectangleArea for Context
where
    CopyField: ValueGetter<Self, Symbol!("width"), Value = <Self as HasScalarType>::Scalar>,
    CopyField: ValueGetter<Self, Symbol!("height"), Value = <Self as HasScalarType>::Scalar>,
    Self: HasScalarType,
{
    fn rectangle_area(&self) -> <Self as HasScalarType>::Scalar {
        let width: <Self as HasScalarType>::Scalar =
            <CopyField as ValueGetter<Self, Symbol!("width")>>::get_value(
                self,
                PhantomData,
            );
        let height: <Self as HasScalarType>::Scalar =
            <CopyField as ValueGetter<Self, Symbol!("height")>>::get_value(
                self,
                PhantomData,
            );
        width * height
    }
}
```

On v0.8.0, each owned argument contributed a `HasField` bound and a `get_field` call with `.clone()`
instead. The impl therefore carried two `Self: HasField<...>` bounds and read each field with
`self.get_field(PhantomData::<Symbol!("…")>).clone()`.

The substitution matches single-segment type paths without arguments whose identifier equals the
imported name. It rewrites matching return types, implicit-argument annotations, and `let`
bindings alike, and a qualifier in an expression, as `Scalar::default()`. The qualified result
identifies which trait supplies the type and avoids ambiguity. Inside a macro call, as
`vec![Scalar::default()]` or `Product![Scalar]`, the name is not rewritten (`E0433` or `E0425`):
compute the value outside the call, or write `<Self as HasScalarType>::Scalar` in it.

Additional import forms support named contexts, dependent types, aliases, and equality constraints.

Use `in Context` to import an associated type from a named type instead of `Self`. For example,
`#[use_type(HasScalarType.Scalar in Types)]` rewrites `Scalar` to `<Types as HasScalarType>::Scalar`
and adds `Types: HasScalarType` as a `where` bound. The bound appears on the generated impl and, for
`#[cgp_fn]` and `#[cgp_component]`, on the generated trait. A plain `<Types>` parameter is
sufficient; do not repeat the bound manually. A generic caller of the generated trait does repeat
it, as `Types: HasScalarType`, since Rust implies only supertraits.

Imports can refer to other imports in the same attribute. A context can be an imported type:
`HasTypes.Types, HasScalarType.Scalar in Types` resolves `Scalar` to
`<<Self as HasTypes>::Types as HasScalarType>::Scalar`. A trait argument can also be imported:
`HasDbType.Db, HasPoolType<Db>.Pool` projects against `HasPoolType<<Self as HasDbType>::Db>`. Import
order does not matter, and several imports may use the same context.

Import dependencies must not form a cycle. For example, `HasA.A in B, HasB.B in A` and
`HasAType.A in A` are rejected, and the macro's error names the cycle.

Use a braced list to import several types from one trait, rename them with `as`, or constrain them
with `=`. For example, `#[use_type(HasScalarType.{Scalar = f64})]` imports `Scalar` and adds
`Self: HasScalarType<Scalar = f64>`. Existing trait arguments are retained:
`HasFooType<u8>.{Foo = u32}` produces `Self: HasFooType<u8, Foo = u32>`. Prefer this equality form
over an explicit associated-type equality bound on `#[cgp_impl]` or `#[cgp_fn]`.

Equality constraints also substitute imported aliases on the right-hand side.
`#[use_type(HasPasswordType.Password, HasHashedPasswordType.{HashedPassword = Password})]` equates
the types by adding
`Self: HasHashedPasswordType<HashedPassword = <Self as HasPasswordType>::Password>`. Substitution
also applies inside a larger type:
`#[use_type(HasDbType.Db, HasTransactionType.{Transaction = Tx<Db>})]` adds
`Self: HasTransactionType<Transaction = Tx<<Self as HasDbType>::Db>>`.

Use equality constraints only on `#[cgp_fn]` and `#[cgp_impl]`, and since `cgp` v0.9.0 on a
`#[cgp_module]` or a `#[cgp_builder]`. `#[cgp_component]`, `#[cgp_type]`, and the getter macros
reject the `= ...` form because it produces an impl-side equality constraint. Two pins that name
each other overflow (`E0275`), so pin one of the two types.

Combine imports from several traits in one comma-separated attribute, as in
`#[use_type(HasUserIdType.UserId, HasCurrencyType.Currency, HasErrorType.Error)]`. Stacked
attributes behave identically, but prefer one import list unless there is a reason to separate it.

Every imported identifier or alias must be unique across the attribute specifications and within
each braced list. Duplicate names make substitution ambiguous and produce a compile error on every
host macro. Do not give a generic parameter or a local type the name of an import, either: the
import replaces it, on a trait's parameter without an error. `#[handle_error]` imports `Error` in
the same way.

## Importing a module type

Since `cgp` v0.9.0, a [`#[cgp_module]`](functions-and-getters.md#cgp_module)'s public types are
associated types of its trait, which code outside the module imports with `#[use_type]`. On v0.8.0,
CGP has neither modules nor the `open` form. With the module `transfers` and its `Amount` from that
reference, an import takes one of two forms:

- **Plain,** `#[use_type(Transfers.Amount)]`: the type stays opaque. The item calls the module's
  functions on it and uses the bounds the module's `#[bounds]` declares, or its own, as
  `where Amount: Clone`. A struct literal or a field read fails, with `E0609` for the read. A
  literal, or a call that takes the opaque type for the struct behind it, fails with `E0308`, which
  `cargo cgp check` reads as `[CGP-E073]`, with a help that opens the type.
- **Open,** `#[use_type(Transfers.{open Amount})]`: the type is pinned to the module's alias, so the
  item builds the struct with a literal, matches it, and reads its fields.

Both forms add `Self: Transfers`, so the item applies only to contexts that meet every dependency of
the module's functions. Keep a module's types and their builders in a module of their own when
consumers should not need the other functions' fields. These two functions import `Amount` each
way:

```rust
#[cgp_fn]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity, Transfers.Amount)]
pub fn twin_amounts(&self, currency: Currency, quantity: Quantity) -> (Amount, Amount) {
    let amount = Self::new_amount(currency, quantity);
    (amount.clone(), amount)
}

#[cgp_fn]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity, Transfers.{open Amount})]
pub fn amount_of(&self, currency: Currency, quantity: Quantity) -> Amount {
    Amount { currency, quantity }
}
```

`twin_amounts` clones the opaque `Amount` through the module's `#[bounds(Clone)]`. An open import
emits the bound `Self: Transfers<Amount = Amount<Self>>`, where the alias's path is the trait's
path with its last segment replaced by the type's name. It rewrites the body's expressions and
patterns that name the type so they reach the alias with its arguments:

- **Structs:** `Amount { .. }`, in an expression or a pattern, becomes `Amount::<Self> { .. }`.
- **Variants:** `Outcome::Held { .. }` and `Outcome::Done(x)` become `Outcome::<Self>::Held { .. }`
  and `Outcome::<Self>::Done(x)`.
- **Tuple structs:** `Pair(a, b)`, called or matched, becomes `Pair::<Self> { 0: a, 1: b }`, and a
  trailing `..` stays as the pattern's rest.

`{open Amount as Money}` renames the import, and with `in Bank` the alias takes `Bank` in place of
`Self`. A module with `#[generics]` is opened through the trait's instantiation, as
`Tags<u8>.{open Tag}`, which pins `Tag<Self, u8>`: the alias takes the trait path's lifetimes, then
the import's context, then the trait path's type and const arguments in order, then the open name's
own arguments. So `Tags<'a, u8, 3>.{open Tag}` pins `Tag<'a, Self, u8, 3>`, and a generic associated
type opens one instance, as `Tags<u8>.{open Tagged<V>}`, pinned to `Tagged<Self, u8, V>`, with `V` a
concrete type or a parameter of the consumer's own item. A `#[cgp_fn]` names the trait path's
lifetime as a lifetime of its function, as `fn read_tag<'a>(&self, currency: &'a Currency)`, or as
`'static`; a lifetime from `#[impl_generics]` fails with `E0261`. When the opened type borrows an
abstract type for that lifetime, the consumer writes its own outlives bound, as
`#[uses(HasCurrencyType<Currency: 'a>)]`, since the module's bound does not reach its impl.

An open import is accepted on `#[cgp_fn]`, `#[cgp_impl]`, `#[cgp_module]`, and `#[cgp_builder]`,
and rejected on `#[cgp_component]`, `#[cgp_type]`, `#[cgp_getter]`, and `#[cgp_auto_getter]`,
which have no impl to carry the pin. It is also rejected beside an equality, as
`{open Amount = T}`, and with a binding or a bound among its own arguments, as
`{open Tagged<Item = u8>}`, which no associated type takes. A lifetime passes, since an open
import can also name a hand-written trait's associated type, and compiles when that type and its
alias take one. A plain import of a generic associated type, `{Tagged<u8>}`, is rejected, since
only an open import takes the type's own arguments. The open import fails at compile time in these
cases, which `#[use_type]` cannot see, since the module is another item:

- **The alias is out of scope:** a consumer that imports only the trait gets "cannot find type
  `Amount`" on a bound it never wrote. Import the alias beside the trait, as
  `use crate::ledger::{Amount, Transfers};`, or name the trait by a path whose prefix reaches it.
- **A type without abstract types** has no alias, so the pin fails with `E0107`; name the type
  directly.
- **An omitted defaulted argument** of a generic module's trait works for a type without type or
  const parameters of its own, whose alias keeps the `#[generics]` default, but fails with `E0107`
  for a generic associated type, whose alias keeps none: `Tags.{open Tagged<V>}` beside
  `#[generics(T = u8)]` pins `Tagged<Self, V>` against `Tagged<Context, T, V>`. Write the trait's
  argument, as `Tags<u8>.{open Tagged<V>}`.
- **A macro body:** the rewrite skips it, so `matches!(o, Outcome::Done(_))` fails with `E0284`,
  which `cargo cgp check` reads as `[CGP-E074]`; write `Outcome::<Self>::Done(_)` there. Plain code
  outside the CGP macros names the context in the same way, as `Outcome::<App>::Done(_)`.
- **A `..` before another element,** as `Pair(.., b)`, stays as written and fails with `E0532`.

## Sharing one type across contexts

A context can select one abstract type for all providers and traits that depend on it. Every use of
its `Self::Scalar` refers to the same choice. For example, a context implementing
`CanCalculateAreaOfShape<Shape>` for several shapes can supply `Scalar` through `HasScalarType`. The
shapes need not define scalar types themselves. Changing the context's wiring from `UseType<f32>` to
`UseType<f64>` changes the scalar for all those shapes.

The same pattern shares an error type across an application. `HasErrorType` is defined with
`#[cgp_type]`, and fallible providers use the context's common `Self::Error`; see [error
handling](error-handling.md).

## Fields of a context's own abstract types

A context's field can hold a type that the context itself chooses. Name it through the context, as
`<App as HasQuantityType>::Quantity`, or as `Amount<App>` for a `#[cgp_module]` type since `cgp`
v0.9.0. Two cases fail with `E0275`, "overflow evaluating the requirement", at the field and at the
wiring:

- **The bare abstract type is the last field.** Put another field last.
- **The type trait has `Send` as a supertrait,** as `trait HasQuantityType: Send`. The field fails
  in any position, and `Amount<App>` fails too. When the trait is yours, put the bound on the type,
  as `type Quantity: Send`.

Otherwise, take the types from a table. A unit struct wires them, the fields name them through it,
and the context delegates its type components to it:

```rust
pub struct AppTypes;

delegate_components! {
    AppTypes {
        QuantityTypeProviderComponent: UseType<u64>,
    }
}

#[derive(HasField)]
pub struct App {
    pub name: String,
    pub limit: <AppTypes as HasQuantityType>::Quantity,
}

delegate_components! {
    App {
        QuantityTypeProviderComponent: AppTypes,
    }
}
```

Where the types have [a common prefix](#sharing-types-between-contexts), one entry for the prefix
takes the place of the entries for each key.

An impl by hand on the context, `impl HasQuantityType for App { type Quantity = u64; }`, in place
of the wiring entry avoids both failures as well, and so does the concrete type in the field. A
[builder step](extensible-data.md#builder-functions) does not find a type from an impl by hand,
since partial records forward the wiring alone.

## Related references

These references explain how abstract types connect to other CGP constructs:

- [Components](components.md): The traits and providers used to wire an abstract type.
- [Functions and getters](functions-and-getters.md): Code that uses abstract types and reads values.
- [Higher-order providers](higher-order-providers.md): Provider composition and generic parameters.
- [Error handling](error-handling.md): Sharing one error type across a context.

## Further reference

Consult the online knowledge base for complete syntax and expansions:

- [`#[cgp_type]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/macros/cgp_type.md)
- [`HasType`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/components/has_type.md)
- [`UseType` provider](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/use_type.md)
- [`#[use_type]` attribute](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/use_type.md),
  with its [open imports](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/use_type_open.md) since `cgp` v0.9.0
