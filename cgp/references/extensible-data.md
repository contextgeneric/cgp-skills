# Extensible data

Extensible data lets generic code read, build, deconstruct, and convert structs and enums through
named fields and variants. It represents a struct as a product of fields and an enum as a sum of
variants, with each name encoded at the type level.

Extensible-data derives expose a type’s structure to generic code. Ordinary struct literals and enum
matches name every field or variant directly. The derives instead generate a type-level description
and operations that construct, extract, and convert values through it.

Independent providers can then contribute fields or handle variants without knowing the complete
type. This supports row polymorphism and structural sum types: generic operations depend on named
parts of a type’s structure. Resolution happens at compile time. Builders, variant dispatchers, and
structural casts use the generated operations to assemble and process contexts.

Records and variants use related representations. A record contains every field at once, while an
enum contains one variant at a time. Their operations share marker, casting, and dispatch
mechanisms, with different rules for representing absent fields and excluded variants.

The examples describe CGP v0.8.0, apart from the builder functions, which `cgp` v0.9.0 adds, and
assume `use cgp::prelude::*;`. The prelude carries the derives but not the traits whose methods they
generate, so the examples also import the builder, extractor, and variant traits (`HasBuilder`,
`BuildField`, `FinalizeBuild`, `HasExtractor`, `ExtractField`, `FinalizeExtractResult`, and
`FromVariant`) from `cgp::core::field::traits`, `CanBuildFrom` from `cgp::core::field::impls`, and
the handler names they wire from `cgp::extra::handler` and `cgp::extra::dispatch`.

## The umbrella derive and its shape-specific faces

Use `#[derive(CgpData)]` to generate the full extensible-data support for a struct or enum.
`CgpRecord` and `CgpVariant` generate the same support but accept only structs and enums
respectively. Applying either to the wrong item kind is an error.

Choose a narrower derive when only part of the support is needed. `HasFields`, `HasField`,
`BuildField`, `ExtractField`, and `FromVariant` each generate a subset. The umbrella derive covers
both shapes:

```rust
#[derive(CgpData)]
pub struct Person { pub first_name: String, pub last_name: String }

#[derive(CgpData)]
pub enum Shape { Circle(Circle), Rectangle(Rectangle) }
```

Generated operations identify fields and variants by type-level tags. Named fields and variants use
`Symbol!("name")`, while tuple-struct fields use positional tags such as `Index<0>`. The same tag
identifies an entry across its generated impls.

Variant construction and extraction require each variant to carry one unnamed payload or no fields.
Wrap multiple values in a dedicated struct to give the variant one payload type. A variant with no
fields, written `Closed`, `Closed()`, or `Closed {}`, carries the payload `Nil`: build it with
`from_variant(PhantomData::<Symbol!("Closed")>, Nil)`, and extract it as `Nil`, `&Nil`, or
`&mut Nil`. Multi-field tuple variants and struct-style variants with fields are rejected, and
individual variants cannot opt out of the derive.

Variants with no fields have three practical consequences:

- **Value dispatch merges them:** a value matcher hands every such variant the same `Nil`, so use a
  field matcher (`MatchWithFieldHandlers`), whose provider receives `Field<Tag, Nil>`, to tell them
  apart.
- **`#[cgp_auto_dispatch]` cannot serve the enum:** the dispatched trait would need an impl for the
  foreign `Nil`, which conflicts with the macro's blanket impl. Use the dispatch combinators with a
  provider instead, or, since `cgp` v0.9.0, `#[derive_dispatch]` with `UseDispatch`, under which
  `Nil` implements the trait directly, as [wiring](wiring.md#dispatching-an-enum-on-its-variants)
  describes.
- **A `no_std` crate needs `Box` in scope:** the mutable extractor builds the `&mut Nil` with
  `Box::leak(Box::new(Nil))`, resolving `Box` where the derive is used.

The builder and extractor companions (`__Partial{Name}`) carry none of the type's derives, and from
each field or variant they keep only documentation. A helper attribute of another derive, such as
`#[serde(rename = "x")]` beside `Serialize`, stays on the input type, so the two derives combine
freely.

The companions are copies of the type, so these derives reject some correct types:

- **A type that implements `Drop`** and holds a field that is not `Copy` (`E0509`), also under
  `#[derive(HasFields)]`. Move the resource with its `Drop` impl into a type of its own.
- **A default on a generic parameter**, as `struct Page<T = u32>`. Leave the default out.
- **`Self` in a field, a payload, or the `where` clause** (`E0308`). Write the type's name.
- **An enum with explicit discriminants** (`E0732`). Adding a `#[repr]` does not help.

Wide types are slow to compile: `cargo check` takes about 6 seconds for an enum with 60 variants
and over 20 for one with 100. A type with more than about 120 fields or variants passes rustc's
`recursion_limit`. Group the members in types of their own.

`#[derive(HasFields)]` accepts all variant shapes because it describes their structure without
generating variant construction or extraction. A unit variant contributes `Nil`, a newtype variant
contributes its payload, a multi-field tuple variant contributes an `Index<N>`-keyed product, and a
named-field variant contributes a `Symbol!`-keyed product inside its `Field` entry. The variant
derives agree with it for a variant with no fields, which is `Nil` in both. An enum with multi-field
or named-field variants can therefore have a structural description even though the constructor and
extractor derives reject it.

## Record fields

`#[derive(HasFields)]` describes a struct through its `Fields` associated type. The type is a
[`Product!`](type-level-primitives.md) containing a `Field<Symbol!("name"), Type>` entry for each
field:

```rust
impl HasFields for Person {
    type Fields = Product![
        Field<Symbol!("first_name"), String>,
        Field<Symbol!("last_name"), String>,
    ];
}
```

Write this shape as `Struct! { first_name: String, last_name: String }` wherever code names it;
the macro expands to exactly the derived `Fields`. See
[type-level primitives](type-level-primitives.md#struct-and-enum).

The derive generates conversions between the struct and its field representation. `ToFields`
consumes a value to produce its field product, `FromFields` rebuilds the value, and `ToFieldsRef`
returns a product of references. Generic algorithms can use `HasFields`, `ToFields`, or
`FromFields` to process this structure without naming the concrete struct.

Keep two limits in mind when you write such code:

- **Bounds on the borrowed shape:** name one lifetime, as in
  `fn describe<'a, T: ToFieldsRef>(value: &'a T) where T::FieldsRef<'a>: Describe`. A bound for
  every lifetime, `for<'a> T::FieldsRef<'a>: Describe`, rejects a type that holds a borrow
  (`E0597` or `E0477`).
- **`Into` bounds on the type:** since `cgp` v0.9.0, the derive accepts
  `struct User<Name: Into<String>> { name: Name }`. On v0.8.0, the derive fails for this type
  (`E0308`), so put the bound on the functions that need it.

Derive `HasField` as well when code needs access to individual fields by tag. `HasField<Tag>`
supplies the per-field access used by getters, while `HasFields` describes the complete
structure. See [functions and getters](functions-and-getters.md).

## Building records

`#[derive(CgpRecord)]` and `#[derive(BuildField)]` support incremental construction checked at
compile time. They generate a partial-record struct named `__Partial{Name}` with a `MapType` marker
for each field. `IsPresent` stores a field’s value, while `IsNothing` stores `()`. The builder
starts with every field absent and can be finalized once every field is present:

```rust
let employee: Employee = Employee::builder()                    // every field IsNothing
    .build_from(person)                                         // first_name + last_name now IsPresent
    .build_field(PhantomData::<Symbol!("employee_id")>, 1)      // employee_id now IsPresent
    .finalize_build();                                          // exists only at the all-present configuration
```

`HasBuilder::builder()` creates an empty partial record, and `BuildField::build_field` changes one
field from `IsNothing` to `IsPresent`. `FinalizeBuild::finalize_build` exists only when every field
is present, so incomplete construction fails at compile time. Fields can be supplied in any order.

`IntoBuilder` converts a complete struct to an all-present partial record, and `TakeField` removes
fields individually. Both `BuildField` and `TakeField` use `UpdateField<Tag, M>`, which changes one
marker and returns the old value with the rebuilt partial record. The target marker `M` is not
inferred from the value, so a direct call names it, as `UpdateField::<Tag, IsPresent>::update_field`;
otherwise it fails with `E0284`. Import `TakeField` from `cgp::core::field::traits` to call
`take_field`; it is not in the prelude.

Generated `__Partial…` companions do not inherit the original struct or enum’s attributes. A
`#[derive(Debug, Clone)]` therefore does not make a partial record or extraction remainder printable
or cloneable. Tests using `assert_eq!` on an `extract_field` result can fail for this reason. Use
`.ok()`, `.is_ok()`, or a `match` as appropriate, and read present fields through the companion’s
per-field `HasField` impls.

Use the `cgp-field-extra` optional-field extension when fields may be absent or have defaults. It
reuses `UpdateField` to fill unset fields with `Default::default()` during finalization or
represent them as `Option` through `IsOptional`. Absence can then be a runtime value. The strict
builder that requires every field remains the default. On an all-optional builder,
`finalize_with_default` needs `Default` on every field's type, set or not, because a set field is
still `IsOptional`; `finalize_optional` needs none. Each unset field gets the default of its own
type, and the `Default` impl of the record is not used. Since `cgp` v0.9.0, the error of
`finalize_optional` is a `MissingField` with the `name` of the first unset field, which prints as
`missing field: port`. A test can build one with `MissingField::new("port")`. On v0.8.0, the
error is the name of the last unset field, a `&'static str`. `finalize_optional` takes no tuple
struct in either version. An optional builder takes neither `build_from` nor a
[builder step](#builder-steps), so call those before `to_optional`.

## The extensible builder pattern

`CanBuildFrom` merges a source struct’s fields into a target builder with one `build_from` call. It
walks the source’s field product, taking each field with `TakeField` and inserting it with
`BuildField`. Source and target share field names without needing to name each other. Every source
field must exist on the target; an extra one fails on an unsatisfied `UpdateField` bound rather than
being dropped.

The source must derive `HasFields` as well as `BuildField`. The recursion reads `HasFields::Fields`,
so deriving only `BuildField` produces a missing `HasFields` bound. The target needs only
`BuildField`.

The extensible builder pattern uses these operations to assemble a context from independent
providers. Each subsystem produces a small output struct, and a dispatcher merges those outputs into
the target builder before finalization. The providers need not know the final context type or one
another:

```rust
delegate_components! {
    FullAppBuilder {
        HandlerComponent:
            BuildAndMergeOutputs<App, Product![
                BuildSqliteClient,
                BuildHttpClient,
                BuildOpenAiClient,
            ]>,
    }
}
```

The dispatcher is generic over the target struct and provider list. Change one provider entry to
replace a subsystem, or use code-based dispatch to select among target structs. See
[handlers](handlers.md) for `BuildAndMergeOutputs` and related routing.

Since `cgp` v0.9.0, [builder functions](#builder-functions) give the pattern a second form, whose
steps run on the target's own partial record. `BuildAndMergeOutputs` suits independent subsystems
that each context chooses by wiring. Builder functions suit steps that read each other's results.

## Builder functions

Since `cgp` v0.9.0, builder functions build a context field by field from `#[cgp_fn]` functions.
Each step runs on the context's partial record, reads the fields that earlier steps built, and uses
the context's own wiring. On v0.8.0, build the record with `build_field` calls or
`BuildAndMergeOutputs`, as above. `cgp_builder` is in the prelude. To call `HasBuilder`,
`BuildField`, and `FinalizeBuild`, import them from `cgp::core::field::traits`.

### Builder steps

`#[builder(field => method)]` on a `#[cgp_fn]` generates a **builder step** beside the function's
own trait. The step is a blanket trait, named after the method in PascalCase, whose method consumes
a partial record, runs the function on it, and inserts the function's value into `field` with
`BuildField`. The function reads the fields that earlier steps built as `#[implicit]` arguments:

```rust
use cgp::core::error::{ErrorRaiserComponent, ErrorTypeProviderComponent};
use cgp::core::field::traits::FinalizeBuild;
use cgp::extra::error::RaiseFrom;

#[cgp_fn]
#[use_type(HasErrorType.Error)]
#[uses(CanRaiseError<String>)]
#[builder(config => init_config)]
pub fn parse_config(text: &str) -> Result<Config, Error> {
    let name = text.trim();
    if name.is_empty() {
        return Err(Self::raise_error("empty config".to_owned()));
    }

    Ok(Config { name: name.to_owned() })
}

#[cgp_fn]
#[builder(database => build_database)]
pub fn connect_database(&self, #[implicit] config: &Config) -> Database {
    Database { url: format!("db://{}", config.name) }
}

#[cgp_fn]
#[builder(cache => build_cache)]
pub fn open_cache(&self, #[implicit] config: &Config) -> Cache {
    Cache { capacity: config.name.len() * 4 }
}

#[derive(CgpData)]
pub struct App {
    pub config: Config,
    pub database: Database,
    pub cache: Cache,
}

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseType<String>,
        ErrorRaiserComponent: RaiseFrom,
    }
}

let app = App::init_config("main")?.build_database().build_cache().finalize_build();
```

The source function's receiver, return type, and the attribute's target decide the step's form:

- **`&self` or `&mut self`:** the step continues a build, as `build_database` does. Its method takes
  `self` and the source's explicit arguments, and returns `Self::Output`, the partial record after
  the step, in the source's wrapper: `Result<Self::Output, E>` for a `Result<T, E>` source, and an
  `async fn` for an `async` source under `#[async_trait]`.
- **Without a receiver:** an **initializer step**, as `init_config`, starts a build from
  `<App as HasBuilder>::builder()`, so a chain starts as `App::init_config(text)`. The trait is
  implemented on the context type, not on its partial records.
- **`#[builder(.. => method)]`:** a **record step** inserts every field of the returned record with
  `CanBuildFrom`, as `build_from` does. The returned record needs `HasFields` and `IntoBuilder`,
  which `#[derive(CgpData)]` supplies. Each of its fields must exist on the target and still be
  absent.
- **Other targets:** a raw identifier, as `r#type`, takes the field's tag, `Symbol!("type")`, and a
  tuple index, as `0`, takes `Index<0>`.

`#[builder]` also works on a `pub` function of a `#[cgp_module]`, whose step requires the whole
module trait, as [functions and getters](functions-and-getters.md#builder-steps-in-a-module)
describes. `#[cgp_impl]` rejects it.

Each step's trait takes a marker supertrait from `cgp::core::field::traits`:
`IsFieldBuilderStep<Symbol!("database")>` for a field step and `IsRecordBuilderStep<Storage>` for a
record step, initializers included, and a composite's trait takes `IsCompositeBuilderStep`. A
marker's blanket impl holds for every type, so it adds no bound for a context to meet. The marker
lets tools recognize a step and the field or record it builds, and `cargo cgp expand` shows it among
the step trait's supertraits.

### Wiring of partial records

Since `cgp` v0.9.0, `#[derive(CgpData)]`, `CgpRecord`, and `CgpVariant` make each partial type
forward every component to the type itself, through a `DelegateComponent` impl with
`type Delegate = App` and a forwarding `IsProviderFor` impl. A step on `__PartialApp<…>` therefore
raises errors, logs, and calls components through `App`'s wiring, as `init_config` raises through
`RaiseFrom` above. `#[derive(BuildField)]` and `#[derive(ExtractField)]` alone leave the forwarding
out.

The forwarding covers wiring alone, which sets these limits:

- **Fields:** a partial record implements `HasField` only for the fields it holds. A provider
  that reads a context field, such as an error raiser with a context, therefore needs that field
  built first.
- **Direct impls:** a consumer trait that `App` implements directly, such as `impl CanGreet for App`
  or `#[cgp_impl(Self)]`, and a provider written for `App` alone do not reach the partial record.
  Providers written with `#[cgp_impl]` are generic over the context and serve both.
- **Types that name the context:** a partial record is a different context. A
  [`UseDyn`](wiring.md#choosing-a-provider-at-runtime) field of type `Arc<dyn DynGreeter<App>>` does
  not serve it. A step therefore cannot call a component that `App` wires to `UseDyn`.

### Ordering

The partial record's markers order the steps, as they order `build_field` calls:

- **Reads:** a step that reads a field compiles only after an earlier step builds it.
- **Builds:** a field built twice fails at `BuildField`, which needs the field absent. A chain that
  leaves a field absent lacks `finalize_build`.
- **Own fields:** a step reads only other fields. A source that reads its own step's field needs
  that field both present and absent. Every call of such a step therefore fails.
- **Owned values:** the step moves the partial record into the insertion after the source returns.
  The source therefore returns an owned value rather than one borrowed from `self`.
- **`Result` fields:** a source that returns `Result<T, E>` builds a field of type `T`. For a
  field whose own type is a `Result`, return an alias of another name.
- **Predicates and supertraits:** a step repeats the function's `#[use_type]` imports and
  `#[extend_where]` predicates. A composite over the step states such a predicate in its own
  `where` clause (`E0277` without it). A step does not know a type of an `#[extend]` supertrait, as
  `Self::Unit` (`E0220`); import the type with `#[use_type]`.

A step called before the field it reads fails with an `E0599`. The error names the source trait but
not the field:

```text
error[E0599]: the method `build_database` exists for struct `__PartialApp<IsNothing, IsNothing, IsNothing>`, but its trait bounds were not satisfied
note: the trait `ConnectDatabase` must be implemented
```

Call the step through its trait path to see the cause.
`BuildDatabase::build_database(App::builder())` fails with `E0277`, whose help names the missing
`HasField` for `config`. Its notes lead through `ConnectDatabase` to `BuildDatabase`.
`cargo cgp check` names `config` in both forms, as ``field `config` of `App` is not set``, with
a help that names the step that sets it, ``set `config` first, with `build_config` ``.

### Composite builders

`#[cgp_builder]` turns a function that calls builder steps into a **composite builder**. The
composite is itself a builder step. `#[use_builder(...)]` declares the steps the body calls, in
order. Each `Step => Name` binds that step's output to a type parameter of the composite's impl,
which the body and the function's `where` clause can name. The last name becomes the composite's
`Output`:

```rust
#[cgp_builder]
#[use_builder(BuildDatabase => WithDatabase, BuildCache => Built)]
pub fn build_storage(self) -> Built {
    let with_database: WithDatabase = self.build_database();
    with_database.build_cache()
}

#[cgp_builder]
#[finalize]
#[use_type(HasErrorType.Error)]
#[use_builder(InitConfig, BuildStorage)]
pub fn load_app(text: &str) -> Result<Self, Error> {
    Ok(Self::init_config(text)?.build_storage())
}

let app = App::load_app("main")?;
```

The body calls the builder methods, not the source functions, since each builder method returns the
next partial record. A composite follows these rules:

- **Receivers:** `self` or `mut self` continues a build. A composite without a receiver starts one,
  and its first step is an initializer, as in `load_app`. A borrowing receiver is rejected.
- **Shared types:** each `#[use_type]` import bounds every step output, the last one included, to
  share the context's type. `#[use_type(HasErrorType.Error)]` gives each output
  `HasErrorType<Error = <Self as HasErrorType>::Error>`, so `?` converts each step's error into the
  composite's. Steps with a concrete error, such as `ParseIntError`, chain without the import.
- **`#[finalize]`:** the composite calls `finalize_build` itself and returns the finished context:
  `Self` in a composite without a receiver, `Self::Target` in one that takes `self`, or a concrete
  type such as `App`. With `self`, a return type `Self` compiles and fails at every call. Its last
  step needs no name. Its body runs in a `move` closure, or an `async move` block, so `?` and
  `return` leave with the last step's output. A finalizing composite ends a chain, so another
  composite cannot call it as a step.
- **Branches:** several `#[use_builder]` attributes declare several chains, which the body chooses
  among with `if` or `match`. Every chain ends at the one output, so the chains must build the
  same set of fields, in any order. The impl carries every chain's bounds. A context therefore
  needs the fields and wiring of every chain, even a chain that a run skips. Chains that end in
  different partial records compile at the definition and fail at every call with an `E0599`,
  which omits the cause. Call the composite through its trait to get an `E0271` that names the two
  records.
- **Names:** either every chain names its last step with one shared name, or none does. Unnamed
  last steps need `#[finalize]`. An unnamed step before the last gets a hidden parameter, such as
  `__Chain0Step1__`. A name hides any type of the same name in the body, so name the partial
  record, as `WithDatabase`, rather than a record such as `Storage`. Give two steps of one chain
  two names, since one name for both makes every call fail.
- **Shared steps:** two chains' steps with the same input and the same trait take one output: the
  name one of them gives, or the first chain's hidden name when neither names it. The steps after
  them share by the same rule. Two different names on such steps keep two outputs, so the definition
  fails with `E0284`. A last step beside another chain's intermediate step shares the last output,
  so the definition compiles and every call fails with `E0599`.
- **Attributes:** a composite takes `#[use_builder]`, `#[use_type]`, `#[finalize]`, generics, and a
  `where` clause, which can bound a named output, as `where Built: CanRaiseError<String>`. It
  rejects `#[uses]`, `#[extend]`, `#[extend_where]`, `#[use_provider]`, `#[impl_generics]`,
  `#[handle_error]`, `#[handle_log]`, `#[builder]`, and `#[implicit]` arguments.

Return the last step's output, and declare only steps that the body calls. A composite that returns
an earlier step's output compiles, and still requires the fields and wiring of the steps it skips.

rustc checks the steps that a composite's body calls against its declared chains at the definition.
A body that calls a step out of the declared order fails with `E0599` on a type parameter,
`__Context__` or a chain's intermediate output. rustc's help then suggests a bound on it. Fix the
call order or the declared chain instead of adding that bound. The bound would make the composite
demand the step where the chain does not run it. `cargo cgp check` reads the failure as
`[CGP-E072]`, which names the step to call first, or says that the body has already run the step.

## Constructing and deconstructing variants

`#[derive(HasFields)]` represents an enum’s variants as a [`Sum!`](type-level-primitives.md) of
`Field<Symbol!("Variant"), Type>` entries using `Either` and `Void`, written as an enum body with
`Enum! { Circle(Circle), Rectangle(Rectangle) }`. `#[derive(FromVariant)]`
supplies a constructor for each variant, selected by its type-level tag:

```rust
fn wrap_circle(circle: Circle) -> Shape {
    Shape::from_variant(PhantomData::<Symbol!("Circle")>, circle)   // == Shape::Circle(circle)
}
```

Write the tag whenever the enum has two or more variants; a bare `PhantomData` fails with `E0283`,
since the payload type does not select the impl. Only a one-variant enum infers it.

`#[derive(ExtractField)]` generates a partial-variant companion enum named `__Partial{Name}`. Each
variant carries a `MapType` marker. A present variant uses `IsPresent`; an excluded variant uses
`IsVoid`, which maps its payload to the uninhabited `Void` type.

`HasExtractor::to_extractor` starts with all variants marked `IsPresent`.
`ExtractField::extract_field` returns `Ok(value)` when the requested variant matches. Otherwise, it
returns `Err(remainder)` with that variant marked `IsVoid`, so later operations know it has been
ruled out:

```rust
fn area(shape: Shape) -> f64 {
    match shape.to_extractor().extract_field(PhantomData::<Symbol!("Circle")>) {
        Ok(circle) => core::f64::consts::PI * circle.radius * circle.radius,
        Err(remainder) => {
            // remainder's type now has Circle ruled out (IsVoid); try the next variant
            let rect = remainder
                .extract_field(PhantomData::<Symbol!("Rectangle")>)
                .finalize_extract_result();   // remainder is now empty; this cannot fail
            rect.width * rect.height
        }
    }
}
```

Variant extraction checks exhaustiveness at compile time. Each failed extraction rules out a
variant, and a remainder with every marker set to `IsVoid` cannot contain a value.
`FinalizeExtract::finalize_extract` handles that uninhabited remainder with an empty `match`.
`FinalizeExtractResult::finalize_extract_result` uses this guarantee to return the final `Ok` value
directly.

Adding an unhandled variant makes the final remainder inhabited and prevents compilation until the
new case is covered. This preserves the exhaustiveness guarantee of a concrete `match` without a
wildcard arm. `HasExtractorRef` and `HasExtractorMut` provide equivalent operations on borrowed
values, over a second companion `__PartialRef{Name}` with the same `ExtractField` and
`FinalizeExtract` impls, so a borrowed chain finalizes too. Extracting a variant twice fails
without naming the mistake: with an `E0277` on the partial type's `ExtractField`, or, for an enum
with two variants, with an `E0308` (`expected 9, found 6`, the lengths of the two tags).

## The extensible visitor pattern

The extensible visitor pattern routes each enum value to a provider for its current variant. New
variants can be added without changing existing handlers, and handlers can serve several enums that
share variants. This addresses the expression problem by separating data variants from the
operations on them.

A dispatcher derives extraction and handling steps from the enum’s `Fields`. The pipeline stops at
the matching variant and otherwise passes the remainder to the next step:

```rust
delegate_components! {
    Interpreter {
        open ComputerComponent;

        @ComputerComponent.<Code> Code.MathExpr: DispatchEval,        // the whole enum → dispatcher
        @ComputerComponent.<Code> Code.Plus<MathExpr>: EvalAdd,        // one provider per variant
        @ComputerComponent.<Code> Code.Times<MathExpr>: EvalMultiply,
        @ComputerComponent.<Code> Code.Literal<u64>: EvalLiteral,
    }
}
```

Each key dispatches on the input type, the second segment of the path, whatever the `Code`. Older
code wires the same table as `ComputerComponent: UseInputDelegate<new EvalComponents { … }>`; see
[wiring](wiring.md#dispatching-on-a-later-parameter).

`MathExpr` selects a context-specific provider that calls the matcher combinator. This wrapper
breaks the trait-resolution cycle between the matcher and the variant providers it calls. Since
`cgp` v0.9.0, call `UseDispatch` in the wrapper instead. See [handlers](handlers.md) for
`MatchWithValueHandlers`, its borrowed form, and the handler families.

## The type-level lists underneath

Records and variants use nested type-level lists that generic providers can process one entry at a
time. A record’s `Product![A, B, C]` expands to `Cons<A, Cons<B, Cons<C, Nil>>>`. The final `Nil` is
constructible because an empty record is a valid value. Lowercase `product![..]` constructs a value
of that product type.

An enum’s `Sum![A, B]` expands to `Either<A, Either<B, Void>>`. Each step offers a choice, and the
final `Void` is uninhabited because an empty enum cannot contain a value. See [type-level
primitives](type-level-primitives.md) for both representations.

`MapFields` transforms each entry of a product or a sum, and names the result `Mapped`. Import it
from `cgp::core::field::traits`; it is not in the prelude. The transformation is evaluated during
type checking without runtime cost. The derives generate partial records directly, without this
trait; in the library, `MapFields` rewrites provider lists, as `PipeMonadic` does with
`TryPromoteProviders`.

The library has no operation that appends an entry or joins two lists. On v0.8.0, `AppendProduct`
and `ConcatProduct` do so for products. Since v0.9.0, write a trait with one impl for `Cons` and
one for `Nil`.

## Structural casts between records and variants

Structural casts convert between types with compatible named fields or variants. They match entries
by name without a handwritten `From` or `TryFrom` impl. Import `CanUpcast`, `CanDowncast`,
`CanDowncastFields`, and `CanBuildFrom` from `cgp::core::field::impls`; these traits are not in the
prelude.

`CanUpcast` converts a smaller enum into one containing all its variants. It always succeeds by
extracting the source variant and rebuilding it through `FromVariant`, so the source needs
`HasFields` and `ExtractField` while the target needs only `FromVariant`. `CanDowncast` narrows an
enum when its current variant exists in the target, returning a remainder otherwise; every target
variant must exist in the source, or the downcast fails to compile. Use `CanDowncastFields`, not a
second `downcast`, on that remainder to try another target, and close a chain whose candidates cover
every variant with `finalize_extract_result`. To narrow a borrowed enum, call
`value.extractor_ref().downcast_fields(…)` with a target that holds references, as
`enum NarrowRef<'a> { Foo(&'a u64) }`; the other casts consume their value.

A cast compares payload types and does not convert them, so a recursive `Expr` with a `Box<Expr>`
does not upcast into a wider enum whose variant holds a box of the wider type. On Rust 1.89 to
1.98.1, an `upcast` from an enum with 14 variants or more takes seconds to check, and minutes from
18 on. Name both types there, as `<Small as CanUpcast<Wide>>::upcast(value, PhantomData)`, which is
fast.

`CanBuildFrom` performs the corresponding record operation by moving every source field into a
target builder; a source field the target lacks, or one already set, is a compile error at
`build_from`. The enum casts behave as follows:

```rust
use cgp::core::field::impls::{CanDowncast, CanUpcast};               // not in the prelude

let wide = FooBar::Foo(1).upcast(PhantomData::<FooBarBaz>);          // always succeeds
assert_eq!(wide, FooBarBaz::Foo(1));

FooBarBaz::Bar("hi".into()).downcast(PhantomData::<FooBar>).ok();    // Some(FooBar::Bar(..))
FooBarBaz::Baz(true).downcast(PhantomData::<FooBar>).ok();           // None: FooBar lacks a Baz variant
```

A provider can construct a small local enum and upcast it into a larger type. This lets it work with
only the variants it needs, much as a getter accesses one field without depending on the complete
record.

## Dispatching over extensible data

Dispatch combinators use the exposed data structure to select providers generically.
`BuildAndMergeOutputs` assembles record fields from provider outputs, while
`MatchWithValueHandlers` selects the handler for a value’s variant. Since `cgp` v0.9.0, start with
[`UseDispatch`](wiring.md#dispatching-an-enum-on-its-variants) for an enum and with [builder
functions](#builder-functions) for a record whose steps read each other's results. The
combinators derive and sequence operations from the type’s `Fields`.

See [handlers](handlers.md) for the combinators and their handler families. The examples above
select providers through ordinary `delegate_components!` entries for each
[component](components.md).

## Further reference

These online references describe extensible data:

- [Extensible records](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/concepts/extensible-records.md):
  Generic record construction and access.
- [Extensible variants](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/concepts/extensible-variants.md):
  Generic enum construction and extraction.
- [Derive
  references](https://github.com/contextgeneric/cgp-knowledge-base/tree/main/cgp/reference/derives):
  `derive_cgp_data.md`, `derive_cgp_record.md`, `derive_cgp_variant.md`, `derive_build_field.md`,
  `derive_extract_field.md`, and `derive_from_variant.md`.
- [`#[builder]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/builder.md),
  [`#[cgp_builder]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/macros/cgp_builder.md),
  [`#[use_builder]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/use_builder.md),
  and
  [`#[finalize]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/finalize.md):
  builder functions, since `cgp` v0.9.0.

Consult the trait references for the operations generated by those derives:

- [`HasBuilder`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/traits/has_builder.md)
- [`ExtractField`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/traits/extract_field.md)
- [`FromVariant`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/traits/from_variant.md)
- [`HasFields`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/traits/has_fields.md)
- [Structural casts](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/traits/cast.md)

The type-macro references explain the underlying list representations:

- [`Product!`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/macros/product.md)
- [`Sum!`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/macros/sum.md)
