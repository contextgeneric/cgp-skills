# Macro grammar and expansion rules

Use this reference to check CGP macro syntax, understand generated code, and interpret compiler
errors. It describes each macro’s custom grammar and the expansion rules that connect its input to
ordinary Rust.

Valid CGP code must satisfy both the macro parser and the Rust compiler. The grammars below describe
accepted input; the expansion rules explain the resulting traits and impls. The error guide covers
failures at either stage. Examples assume `use cgp::prelude::*;` and CGP v0.8.0, except the forms
marked with a later release.

## How to read the grammars

The grammars follow the [Rust Reference notation](https://doc.rust-lang.org/nightly/reference/notation.html).
Each line in an `ebnf` block defines a production as `Name -> Expression`. Backticks mark literal
tokens, and CamelCase names refer to other productions.

Read the operators as follows:

| Notation | Meaning |
| --- | --- |
| `x?` | Optional occurrence |
| `x*` | Zero or more occurrences |
| `x+` | One or more occurrences |
| `A` or `B`, separated by a vertical bar | Choice between alternatives |
| `( … )` | Grouping |
| Adjacent expressions | Sequence |

Undefined CamelCase names refer to existing Rust grammar productions. These include `Type`,
`Generics` for parameter lists, `GenericArgs` for argument lists, `WhereClause`, `TypePath`, and
`Expression`. Uppercase names denote lexer tokens, such as `IDENTIFIER` and `STRING_LITERAL`.

Each grammar describes only the tokens parsed by the macro. For an attribute, these are the
arguments inside `#[name(…)]` or `#[name{…}]`; for a function-like macro, they are the contents of
`name!{ … }`. The surrounding delimiters and the annotated Rust item are outside that grammar.

## Reserved identifiers the expansions introduce

Generated identifiers use double underscores to distinguish them from user-defined names.
Recognizing these names helps connect raw expansions and diagnostics to the original code. This
reference sometimes uses `Context`, `Provider`, and `Params` for readability; generated code uses
the reserved forms listed below.

The generated names identify these roles:

| Identifier | Role |
| --- | --- |
| `__Context__` | Context type parameter; can be overridden |
| `__Provider__` | Provider type parameter |
| `__context__` | Rewritten `self` receiver |
| `__Component__` | Component key parameter |
| `__Components__` | Inner delegation table |
| `__Delegate__` | Provider selected from a table |
| `__Params__` | The component's parameters, as passed to `IsProviderFor` |
| `__Tag__` | Field tag parameter of a getter, or since `cgp` v0.9.0 of `UseDyn` |
| `__Value__` | Since `cgp` v0.9.0, the type of the field a `UseDyn` impl reads |
| `__Dyn__` | Since `cgp` v0.9.0, the dyn-compatible type that field dereferences to |
| `__Table__` | Namespace table parameter |
| `__Output__` | Since `cgp` v0.9.0, the partial record after a builder step |
| `__Last__` | Since `cgp` v0.9.0, a composite builder's unnamed last output |
| `__Chain{c}Step{s}__` | Since `cgp` v0.9.0, an unnamed intermediate output in a composite builder's chain `c`, which a matching step of a later chain shares |

Generated references to CGP constructs use `::cgp::macro_prelude::<Name>`. This allows expansions
to compile when the crate has `cgp` in scope without separate imports for every generated name. Do
not write these internal paths yourself, and do not import from `cgp::macro_prelude`, also when a
nightly compiler proposes it. The path is fixed, so a project that renames the dependency gets an
`E0433`, "cannot find `cgp` in the crate root", from the macros. Write
`extern crate my_cgp as cgp;` in the crate root then.

---

## Component-definition macros

Component macros generate consumer and provider traits from a trait definition. Their arguments
select the generated names.

### `#[cgp_component]`

The argument is either a bare provider name or a comma-separated set of keyed values:

```ebnf
CgpComponentArgs -> ProviderName
                  | KeyValueArg ( `,` KeyValueArg )* `,`?

ProviderName     -> IDENTIFIER

KeyValueArg      -> `name` `:` ComponentName
                  | `provider` `:` IDENTIFIER
                  | `context` `:` IDENTIFIER

ComponentName    -> IDENTIFIER ( `<` NameParam ( `,` NameParam )* `,`? `>` )?

NameParam        -> LIFETIME_OR_LABEL
                  | IDENTIFIER
                  | `const` IDENTIFIER `:` Type
```

A bare provider name is shorthand for setting `provider` alone. In the keyed form, use braces as in
`#[cgp_component { … }]`. Keys may appear in any order, but each may appear only once and `provider`
is required.

The component name defaults to the provider name plus `Component`, as in `AreaCalculatorComponent`,
and the context name defaults to `__Context__`. The provider name and the context name take no
generics. The component name may list bare parameter names, as in `name: ShapeComponent<Shape>`, and
each must be one of the trait's own parameters: the macro rejects an undeclared one with
``the component name's parameter `T` is not a generic parameter of the trait `CanShape` ``. A bound,
a default, or a type that is not a single identifier is rejected, and a const parameter parses but
is always rejected, since a component trait cannot declare one. A provider for such a component
names it explicitly, as in `#[cgp_impl(new SquareArea: AreaCalculatorComponent<Square>)]`.

`#[cgp_component]` preserves the consumer trait and generates the provider trait, component marker,
and connecting blanket impls. In the provider trait, it moves `Self` to a leading context parameter,
rewrites the receiver accordingly, and adds `IsProviderFor<{Name}Component, Context, Params>` as a
supertrait.

The consumer blanket impl makes `Context: {Provider}<Context>` imply the consumer trait. The
provider blanket impl forwards through `DelegateComponent<{Name}Component>`, using the zero-sized
component marker as the key.

The macro also generates `UseContext` and `RedirectLookup` impls, a dispatcher impl for each
`#[derive_delegate]`, prefix impls for `#[prefix]`, and since `cgp` v0.9.0, for `#[derive_dyn]`, a
dyn-compatible trait with its `AsDyn` and `UseDyn` impls, for `#[derive_dispatch]`, a hidden trait
per method and a `UseDispatch` impl, and for `#[derive_dyn_dispatch]`, a dyn-compatible trait with
its blanket impl and a `UseDynDispatch` impl. Trait generics follow the context parameter in the
provider trait and make up the `Params` of `IsProviderFor`: `()` without parameters, one parameter
alone, and a tuple of several. See [components](components.md) for a complete expansion.

### `#[cgp_type]` and `#[cgp_getter]`

Both reuse `CgpComponentArgs` verbatim and differ only in the default when `provider` is omitted:

```ebnf
CgpTypeArgs   -> CgpComponentArgs   // default provider: {AssocType}TypeProvider
CgpGetterArgs -> CgpComponentArgs   // default provider: strip leading `Has`, append `Getter`
```

`#[cgp_type]` derives the default provider name from the associated type: `type Scalar;` produces
`ScalarTypeProvider` and `ScalarTypeProviderComponent`. It adds a `UseType<T>` blanket impl that
supplies `T` and a `WithProvider` impl adapting the built-in `TypeProvider`. Since `cgp` v0.9.0,
the macro also exports a public module beside the trait, `scalar_type_provider`. It holds the
short name `Scalar`, an alias of the key for a `type` statement. The module's name is that of the
provider trait in snake case, so `#[cgp_type(ProvideScalar)]` gives `provide_scalar`. The key
itself stands in a private module, `__has_scalar_type`, and is exported beside the trait. See
[abstract-types](abstract-types.md).

`#[cgp_getter]` derives its provider name by removing a leading `Has` and appending `Getter`, so
`HasName` produces `NameGetter`. A trait whose name does not start with `Has` gets no default and
fails with ``the `provider` key must be given`` unless it names one. Since `cgp` v0.9.0, a name
that goes on with a lowercase letter, as `Hashes`, gets no default either. On v0.8.0, its default
is `hesGetter`. The macro always adds a `UseFields` impl. For single-method traits, it also adds
`UseField<Tag>` and `WithProvider` impls. See [functions-and-getters](functions-and-getters.md).

---

## Provider-writing macros

Provider macros generate implementations and matching dependency markers. Choose `#[cgp_impl]` for
consumer-style method signatures or the lower-level macros for explicit provider-trait impls.

### `#[cgp_impl]`

The argument names the provider, optionally preceded by `new` and followed by a component override:

```ebnf
CgpImplArgs   -> `new`? ProviderType ( `:` ComponentType )?

ProviderType  -> Type
ComponentType -> Type
```

`ProviderType` becomes the implementing type in the generated provider impl. It can be a name, a
generic type such as `ScaledArea<Inner>`, or the literal `Self`. Adding `new` also declares the
public provider struct.

The optional `: ComponentType` overrides the component used in `IsProviderFor`. Without it, the
component is the provider trait’s path as the header writes it, with `Component` appended to the
last segment and the trait's generic arguments dropped: `impl AreaCalculator` names
`AreaCalculatorComponent`, which must be in scope, and `impl crate::shapes::AreaCalculator` names
`crate::shapes::AreaCalculatorComponent`. The key carries the span of the trait's name, so a key
that does not resolve fails with `E0425` there. Use the override when the derived name is not the
component's: a key that `name:` renames or gives parameters, or a trait imported under another name.
See [components](components.md#importing-the-component-key).

Prefer an impl header that omits `for Context`; the macro inserts `__Context__`. That form takes
every bound on `Self`, also a higher-ranked one. Use `impl<Context> Trait for Context` for an
`unsafe` component trait, or when a name for the context reads better.

`#[cgp_impl(Self)]` emits a direct consumer-trait impl while still applying companion attributes
such as `#[use_provider]`. This form requires `for Context` and ignores `new` and the component
override.

`#[cgp_impl]` expands through `#[cgp_provider]`, or `#[cgp_new_provider]` when `new` is present. It
places the context in the provider trait’s leading parameter and the provider type in the impl’s
`Self` position. It rewrites `&self` to `__context__: &__Context__`, uses of `self` to the context
value, and uses of `Self` to the context type.

Body rewriting respects nested items’ own `self` and `Self` meanings. Macro invocations are an
exception: the token rewrite cannot identify their scopes, so it rewrites those names inside
`macro!(…)` tokens too. See [components](components.md).

### `#[cgp_provider]` and `#[cgp_new_provider]`

Both take a single optional component type. `#[cgp_new_provider]` additionally declares the provider struct, implied by the name rather than the argument:

```ebnf
CgpProviderArgs    -> ComponentType?
CgpNewProviderArgs -> ComponentType?

ComponentType      -> Type
```

Without an argument, the component is derived from the provider trait's path, as for
`#[cgp_impl]`. These macros preserve the provider-trait impl and generate `IsProviderFor` with the
same `where` bounds. The marker impl omits method bodies and associated types. Its arguments are
the selected component, the provider trait’s leading context argument, and the trailing parameters
as `Params`, in the form that `#[cgp_component]` gives them.

A const argument in the provider trait’s argument list is rejected because `Params` holds types
alone. Const generics on the provider struct are preserved.

---

## Function, getter, and handler macros

Function, getter, and handler macros derive most of their behavior from the annotated Rust item.
Their custom arguments select names:

```ebnf
CgpFnArgs       -> TraitName?      // #[cgp_fn]:       default = fn name in PascalCase
CgpModuleArgs   -> TraitName?      // #[cgp_module]:   default = module name in PascalCase
CgpBuilderArgs  -> TraitName?      // #[cgp_builder]:  default = fn name in PascalCase
CgpComputerArgs -> ProviderName?   // #[cgp_computer]: default = fn name in PascalCase
CgpProducerArgs -> ProviderName?   // #[cgp_producer]: default = fn name in PascalCase
BlanketTraitArgs -> ContextName?   // #[blanket_trait]: default = __Context__

TraitName    -> IDENTIFIER
ProviderName -> IDENTIFIER
ContextName  -> IDENTIFIER
```

A default name drops a raw identifier's `r#`, so `fn r#type` gives `Type`. In `cgp` v0.8.0,
`#[cgp_fn]` panics on such a name, so name the trait there, as `#[cgp_fn(Type)]`.

`#[cgp_auto_getter]`, `#[cgp_auto_dispatch]`, and `#[async_trait]` do not accept arguments. Their
behavior comes from the annotated trait and supported companion attributes.

`#[cgp_fn]` puts function generics on the generated trait and impl, keeps ordinary `where` bounds on
the impl, and converts implicit arguments to field reads. It does not generate method-level
generics: parameters written on the function become trait and impl parameters.

Since `cgp` v0.9.0, `#[cgp_module]` on an inline module emits the module private under its own name,
with an inner module for the structs and enums that hold an abstract type, their aliases, one trait
for its public functions and types, a private trait for its private functions, both blanket impls,
and a glob re-export with the module's visibility. Unlike `#[cgp_fn]`, it keeps each function's
generics on its method. See [functions-and-getters](functions-and-getters.md#cgp_module).

Since `cgp` v0.9.0, `#[cgp_builder]` emits a composite builder from a function that takes `self` or
`mut self`, or lacks a receiver. The macro emits a trait with an `Output` type and the function's
method, and its blanket impl, whose `where` clause chains the steps of the `#[use_builder]`
attributes. See [extensible-data](extensible-data.md#composite-builders).

`#[cgp_computer]` combines function parameters into one input tuple. Whether the function is async
and whether it returns `Result` determine the base component and promotion bundle.
`#[cgp_producer]` requires a synchronous function without parameters or generics. `#[async_trait]`
silences the lint on `async fn` in a trait. See [functions-and-getters](functions-and-getters.md)
and [handlers](handlers.md) for expansions.

---

## Attribute modifiers

Modifier attributes are interpreted by a host macro; they do not expand independently. The following
table lists their accepted forms, effects, and hosts:

| Attribute | Effect | Host macros |
| --- | --- | --- |
| `#[implicit]` | Replaces an argument with a field read through `CopyField`, a named getter, or a reference conversion, from the context or, since `cgp` v0.9.0, from an earlier argument | `cgp_fn`, `cgp_impl`, and since `cgp` v0.9.0 a `cgp_module`'s functions |
| `#[uses(Trait, Trait<P>, …)]` | Adds `Self` bounds to the impl | `cgp_fn`, `cgp_impl`, and since `cgp` v0.9.0 `cgp_module` |
| `#[extend(Trait, Trait<P>, …)]` | Adds supertraits; also adds impl bounds in `cgp_fn` and `cgp_module` | `cgp_fn`, `cgp_component`, `cgp_type`, `cgp_getter`, `cgp_auto_getter`, and since `cgp` v0.9.0 `cgp_module` |
| `#[extend_where(Pred, …)]` | Adds predicates to the generated trait's `where` clause | `cgp_fn`, and since `cgp` v0.9.0 `cgp_module` |
| `#[impl_generics(Param: Bound, …)]` | Adds bounded parameters only to the impl | `cgp_fn`, and since `cgp` v0.9.0 `cgp_module` |
| `#[use_provider(Provider: Trait<…> + …)]` | Inserts the context into inner-provider bounds | `cgp_impl`, `cgp_fn`, and since `cgp` v0.9.0 `cgp_module` |
| `#[generics(Param: Bound = Default, …)]`, since `cgp` v0.9.0 | Adds lifetime, type, and const parameters to the module's traits and impls | `cgp_module` |
| `#[bounds(Bound, …)]`, since `cgp` v0.9.0 | Declares a public module type's associated-type bounds | a `pub` type inside a `cgp_module` |
| `#[derive_delegate(Wrapper<Param>)]` | Generates a parameter-keyed dispatcher impl | `cgp_component`, `cgp_type`, `cgp_getter` |
| `#[derive_dyn]` or `#[derive_dyn(Name)]`, since `cgp` v0.9.0 | Generates a dyn-compatible trait, its `AsDyn` impl, and a `UseDyn` provider | `cgp_component`; `cgp_type` and `cgp_getter` reject it |
| `#[derive_dispatch]`, with `#[dispatch]` on an argument or the receiver of each method, since `cgp` v0.9.0 | Generates a `UseDispatch` provider that sends an enum to its variant's provider | `cgp_component`; `cgp_type` and `cgp_getter` reject it |
| `#[derive_dyn_dispatch]` or `#[derive_dyn_dispatch(Name)]`, with `#[dispatch]` on a borrowed argument of each method, since `cgp` v0.9.0 | Generates a dyn-compatible trait for values and a `UseDynDispatch` provider for pointers to it | `cgp_component`; `cgp_type` and `cgp_getter` reject it |
| `#[prefix(@Path in Namespace)]` | Registers a component path through `RedirectLookup` | `cgp_component`, `cgp_type`, `cgp_getter` |
| `#[default_impl(Key in NamespacePath)]` | Registers a provider as a namespace default | `cgp_impl` |
| `#[handle_error]` or `#[handle_error(Type, …)]`, since `cgp` v0.9.0 | Imports `Error` and rewrites the body's magic methods into error-trait calls | `cgp_fn`, `cgp_impl`, `cgp_module` |
| `#[handle_log]`, since `cgp` v0.9.0 | Rewrites the body's magic macros, such as `log_info!`, into logging-trait calls | `cgp_fn`, `cgp_impl`, `cgp_module` |
| `#[builder(field => method)]` or `#[builder(.. => method)]`, since `cgp` v0.9.0 | Generates a builder step that inserts the function's value into a field, or every field of its returned record | `cgp_fn`, and a `pub` function inside a `cgp_module` |
| `#[use_builder(Step => Name, …)]`, since `cgp` v0.9.0 | Declares one chain of builder steps and names their outputs | `cgp_builder` |
| `#[finalize]`, since `cgp` v0.9.0 | Finishes the build with `FinalizeBuild` and returns the context | `cgp_builder` |

`#[implicit]` takes an argument with a type and plain identifier, such as `#[implicit] width: f64`.
Since `cgp` v0.9.0, it may also name one getter type, as in `#[implicit(CloneField)] name: String`
or `#[implicit(CloneField<UseField<Symbol!("first_name")>>)]`, and an earlier argument to read from,
as in `#[implicit(in request)]` or `#[implicit(CloneField in request)]`:

```ebnf
ImplicitArgs -> Getter Source? | Source
Getter       -> Type
Source       -> `in` IDENTIFIER
```

On v0.8.0, it was a bare marker that rejected `#[implicit(x)]`. The attribute rejects an empty list,
a name-value form such as `#[implicit = "x"]`, and more than one getter argument. The host removes
the argument, adds the field or getter bound, and binds the value at the start of the body. A bare
owned argument copies through `CopyField`, which requires `Copy` on the field. A named getter
applies no conversion: an owned getter implements `ValueGetter`, and a `&T` getter implements
`FieldGetter`. A mutable implicit must be the only one that reads from the context and requires
`&mut self`. A read from an argument cannot be mutable.
[Functions and getters](functions-and-getters.md#reading-from-another-argument) gives the rules on
the argument.

`#[uses]` accepts comma-separated bounds and accumulates repeated attributes. Prefer the simple
`Trait<Params>` form. Associated-type equality such as `HasErrorType<Error = AppError>` is also
accepted, but use `#[use_type]` to constrain an abstract type and rewrite its uses together.

`#[extend]` accepts the same simple-path list for public supertraits. It does not apply to
`#[cgp_impl]`, which does not define a trait to extend. `#[extend_where]` instead accepts full
`where` predicates, including associated-type equality. `#[impl_generics]` adds parameters only to
the generated impl, leaving the trait's parameters unchanged.

`#[use_provider]` accepts a comma-separated list of providers, each with bounds joined by `+`. A
bound may bind an associated type, as `Count: Computer<Code, Input, Output = u32>`, or have a
`for<'a>`. Both the list and such a bound need `cgp` v0.9.0: on v0.8.0, a comma fails with
`expected +`, so write one attribute per provider, and a bound with a binding goes into the `where`
clause with `<Self>`. The attribute turns a bound such as `AreaCalculator` into
`AreaCalculator<Self>` and adds it to the impl's `where` clause. It does not rewrite the body: call
`Provider::method(self)` explicitly.

Since `cgp` v0.9.0, `#[handle_error]` takes an optional comma-separated list of source error types,
each adding a `CanRaiseErrorWithContext<Type>` bound to a method with a receiver and a
`CanRaiseError<Type>` bound to one without, and may appear once per item. The trait macros reject it
with a message on the attribute, since a trait definition lacks a body to rewrite. Its magic methods
are expressions in the body, whose forms and the calls the host rejects are in [error
handling](error-handling.md#handle_error-and-its-magic-methods).

Since `cgp` v0.9.0, `#[handle_log]` is written bare and may appear once per item. The trait macros
reject it as they reject `#[handle_error]`. It composes with `#[handle_error]` in either order, and
rewrites the log calls first. Its magic macros take an optional `target: "…",`, the fields ended by
a `;`, and a format string with its arguments, as [logging](logging.md#handle_log-and-its-magic-macros)
describes with the calls the host rejects.

Since `cgp` v0.9.0, `#[cgp_module]` takes the companion attributes at the module level, where each
applies to every item, and rejects them on an item inside the module. `#[generics]` takes Rust's
generic parameters (lifetimes, types, and consts) with their bounds, and a type's or a const's
default, which stays off the impls. `#[bounds]` takes Rust bounds, and is rejected on a function or
a private type. Each may repeat, adding its entries in order. `#[builder]` is the one companion
attribute that a `pub` function inside the module takes.

Since `cgp` v0.9.0, `#[builder]` takes a target, `=>`, and the builder method's name:

```ebnf
BuilderArgs    -> BuilderTarget `=>` IDENTIFIER
BuilderTarget  -> IDENTIFIER | INTEGER_LITERAL | `..`

UseBuilderArgs -> UseBuilderStep ( `,` UseBuilderStep )* `,`?
UseBuilderStep -> TypePath ( `=>` IDENTIFIER )?
```

A function takes one `#[builder]`, and `#[finalize]` takes no arguments. Each `#[use_builder]`
declares a chain of its own, so several attributes declare branches rather than one longer chain.
See [extensible-data](extensible-data.md#builder-functions).

`#[derive_delegate]` supports a single dispatch key or a tuple, such as `Wrapper<(A, B)>`. Repeat
the attribute to generate several dispatchers. This is legacy syntax; prefer `open` for new wiring
where applicable. See [wiring](wiring.md).

Since `cgp` v0.9.0, `#[derive_dyn]` is written bare or with the dyn-compatible trait's name, and may
appear once per component. Two names, as `#[derive_dyn(A, B)]`, and the `#[derive_dyn = "A"]` form
are rejected. The macro checks the trait first and rejects, with a message on the item, a method
without a `&self` receiver, a method with type or const parameters, `impl Trait` in an argument or
return type, a generic associated type, and an associated const. See
[wiring](wiring.md#choosing-a-provider-at-runtime).

Since `cgp` v0.9.0, `#[derive_dyn_dispatch]` takes the same argument and may also appear once. It
reads the `#[dispatch]` markers of `#[derive_dispatch]`, so a component may carry both. See
[wiring](wiring.md#trait-objects-as-values).

`#[prefix]` registers a component in a namespace and generates a `RedirectLookup` impl. Its path
must not end in the component's marker, which the macro appends. Repeat it to register the
component in several namespaces.

`#[default_impl]` accepts a type key or an `@`-path key. A type key such as
`String in DefaultImpls1<Component>` names the component in the lookup trait. A path key such as
`@app.GreeterComponent in AppNamespace` binds the prefixed component's own path, so a context can
join without a `for` loop. The namespace path may name any lookup trait with a `Delegate`
associated type; the macro appends the table parameter. Repeat the attribute to register in
several tables.

The check macros carry their own modifiers, covered with them below: `#[check_trait(Name)]` and `#[check_providers(…)]` on a table, `#[check_params(…)]` and `#[skip_check]` on an entry.

### `#[use_type]`

`#[use_type]` imports associated types and rewrites their local names to qualified paths. Its
hosts are `#[cgp_fn]`, `#[cgp_impl]`, `#[cgp_component]`, `#[cgp_type]`, the getter macros, and,
since `cgp` v0.9.0, `#[cgp_module]` and `#[cgp_builder]`. Its arguments identify the trait,
imported types, and optional source context:

```ebnf
UseTypeArgs  -> UseTypeSpec ( `,` UseTypeSpec )* `,`?

UseTypeSpec  -> TraitPath `.` TypeItems ( `in` ContextPath )?

ContextPath  -> TypePath
TraitPath    -> TypePath

TypeItems    -> UseTypeIdent
              | `{` ( UseTypeIdent ( `,` UseTypeIdent )* `,`? )? `}`

UseTypeIdent -> `open` IDENTIFIER GenericArgs? ( `as` IDENTIFIER )?
              | IDENTIFIER ( `as` IDENTIFIER )? ( `=` Type )?
```

Separate the trait path from its associated-type list with `.`. The trait path retains its own `::`
segments and generic arguments. Each imported name can have an `as` alias and an `= Type` equality
constraint. Bare uses of the imported name or alias become `<Target as Trait>::Type`. An empty group,
`Trait.{}`, imports no name and adds only the trait's bound.

The target defaults to `Self`. An `in Types` suffix selects a named type and adds `Types: Trait` as
a `where` bound instead of a supertrait. The reserved keyword `in` separates the target
unambiguously from the preceding type.

Equality constraints are accepted on `#[cgp_fn]` and `#[cgp_impl]`, and since `cgp` v0.9.0 on
`#[cgp_module]` and `#[cgp_builder]`. `#[cgp_component]`, `#[cgp_type]`, and the getter macros
accept imports but reject equality constraints because they produce impl-side bounds.

Since `cgp` v0.9.0, a leading `open` imports a `#[cgp_module]` type and pins it to the module's
alias, as `Transfers.{open Amount}`. `open` is read as a keyword only before another identifier, so
a type named `open` stays a plain import. An open import takes no `= Type`, takes a generic
associated type's own arguments, as `{open Tagged<V>}`, which a plain import rejects, and is
rejected on `#[cgp_component]` and the macros that share its attributes, as the equality form is.
Its `GenericArgs` are lifetimes, types, and consts; a binding or a bound among them is rejected. The
alias takes the trait path's lifetimes, then the import's context, then the trait path's type and
const arguments in order, then the open name's own arguments. See
[abstract-types](abstract-types.md) for aliases, targets, and equality examples.

---

## Wiring and checking macros

Wiring macros select providers, and check macros assert that the selected providers satisfy their
dependencies. Namespaces share wiring across contexts.

### `delegate_components!`

The body is an optional generic list and `new` keyword, a target type, and a brace-delimited table:

```ebnf
DelegateComponents -> DocComment* Generics? `new`? TargetType `{` TableBody `}`

TargetType    -> Type

TableBody     -> Statement* ( Mapping ( `,` Mapping )* `,`? )?

Statement     -> TypeStmt | OpenStmt | NamespaceStmt | ForStmt

TypeStmt      -> `type` Key `=` Type `;`      // since cgp v0.9.0

OpenStmt      -> `open` ( `{` ( Type ( `,` Type )* `,`? )? `}` | Type ) `;`

Mapping       -> Key `:`  ProviderValue
               | Key `->` ProviderValue
               | Key `=>` PathValue

Key           -> SingleKey | MultiKey | PathKey
SingleKey     -> Generics? Type
MultiKey      -> `[` ( SingleKey ( `,` SingleKey )* `,`? )? `]`
PathKey       -> Generics? `@` PathHead

PathHead      -> KeySegment ( `.` PathHead )?
               | `[` ( KeySegment ( `,` KeySegment )* `,`? )? `]` ( `.` PathHead )?
               | `{` ( PathHead ( `,` PathHead )* `,`? )? `}`

KeySegment    -> Generics? PathSegment

PathValue     -> `@` PathSegment ( `.` PathSegment )*

PathSegment   -> Type

ProviderValue -> Type
               | IDENTIFIER `<` `new` InnerTable `>`

InnerTable    -> IDENTIFIER BoundFreeGenerics? `{` TableBody `}`
```

Place every `type`, `open`, `namespace`, and `for` statement before mappings. The parser reads
statements first, so one appearing after `Key: Value` fails to parse. A leading generic list
applies to the target table, and `new` also declares the target struct.

Choose the mapping operator according to the lookup required. `:` selects a provider directly. `->`
forwards the same key to another table and adds a `Value: DelegateComponent<Key>` bound. `=>`
redirects along an `@`-path, supporting namespaces and the `open` shorthand. The parser accepts any
operator with any key form, though not every combination is useful.

A key can be a type, a bracketed list of types, or an `@`-path. A list produces a separate entry
for each key, so a slice type is written `[[u8]]`: `[u8]` is the list with the one key `u8`. Within
paths, brackets and braces have different meanings.

Brackets provide alternatives for one path segment and allow further segments, as in
`@app.[FooComponent, BarComponent].[u64, String]`. Braces provide alternative complete tails and end
the path. They may nest and contain tails of different lengths, as in
`@app.{ErrorRaiserComponent.{&'static str, String}, ErrorWrapperComponent}`. Both forms produce all
combinations with the rest of the path. A `PathValue` on the right of `=>` does not accept groups.

A nested provider value such as `UseDelegate<new Inner { … }>` declares an inner table. This legacy
dispatch syntax supports generic table names such as `BarValue<T>` and wrappers other than
`UseDelegate`, provided the wrapper is a bare identifier. The inner table's generic list declares
the struct, so it takes lifetimes, type parameters, and `const` parameters written with their kind,
as in `new ArrayTable<const N: usize>`, without bounds or defaults; a bare `N` there declares a type
parameter. A bound, a default, or a qualified wrapper such as `cgp::prelude::UseDelegate<new …>`
fails with ``expected `,` `` at the inner table's name. A `new` target takes its parameters' kinds
from the leading generic list instead, so `<const N: usize> new ArrayTable<N>` declares
`ArrayTable<const N: usize>`.

Every bracketed and braced list may be empty and then produces no entries. A list key takes no
generic list of its own, so `<T> [A<T>, B]` fails with `expected square brackets`; put the
generics on the element. Key generics accept bounds but reject defaults
(`invalid impl generics syntax`).

`open` enables per-value `@Component.Key: Provider` entries directly on the target. Braces are
optional for one component and required for several. See [wiring](wiring.md).

Since `cgp` v0.9.0, a table with `new` takes a doc comment, which goes to the struct. Every other
attribute is rejected at its own place: any attribute on v0.8.0, one on a table without `new`, and
one on an entry, doc comments included.

Each plain `Key: Provider` mapping generates `DelegateComponent<Key>` with `Delegate = Provider` and
a forwarding `IsProviderFor` impl. The latter carries the selected provider’s dependencies through
the target.

Since `cgp` v0.9.0, `type Key = T;` generates what `Key: UseType<T>` does, with the bound
`TypeKey<Key>: Sized` on the `DelegateComponent` impl, where `TypeKey` requires `IsTypeComponent`
of the key. The bound refuses any other key than that of an abstract type. In an `@`-path, it
applies to the first segment that is a type. A path without one is rejected with
``this path names no component; a `type` statement binds the key of an abstract type``. See
[abstract types](abstract-types.md#binding-a-concrete-type-with-type).

`open Component;` delegates the component to `RedirectLookup<Target, PathCons<Component, Nil>>`. A
corresponding `@Component.Value: Provider` entry stores the provider under
`PathCons<Component, PathCons<Value, __Wildcard__>>`. The tail is a generic `__Wildcard__`, so the
entry can answer redirects with additional path segments. At resolution time, `RedirectLookup`
appends the dispatch parameter. `open C;` and `C => @C,` generate the same impl.

### `delegate_and_check_components!`

`delegate_and_check_components!` uses the wiring table grammar and adds attributes for naming the
check trait and controlling individual checks:

```ebnf
DelegateAndCheck -> TableAttr? Generics? `new`? TargetType `{` TableBody `}`

TableAttr        -> `#` `[` `check_trait` `(` IDENTIFIER `)` `]`

TableBody        -> CheckedStatement* ( CheckedMapping ( `,` CheckedMapping )* `,`? )?

CheckedStatement -> EntryAttr? TypeStmt | Statement

CheckedMapping   -> EntryAttr? Mapping

EntryAttr        -> `#` `[` `check_params` `(` ( Type ( `,` Type )* `,`? )? `)` `]`
                  | `#` `[` `skip_check` `]`
```

The table accepts only the one `#[check_trait]` attribute. The wiring half accepts the same
`Mapping`, `Key`, `ProviderValue`, and `Statement` forms as `delegate_components!`. The checking
half derives assertions only for component-name keys: `SingleKey` or `MultiKey` under `:` or `->`,
or in a `type` statement. Path keys, `=>` redirects, and `open`, `namespace`, and `for` statements
remain silently unchecked. Use separate wiring and check blocks for these forms.

The generated check trait defaults to `__CanUse{Context}`, distinct from `check_components!`’s
`__Check{Context}`. Both can therefore appear in one module. Each mapping accepts at most one entry
attribute: `#[check_params(…)]` supplies concrete parameters, while `#[skip_check]` disables its
check. They are mutually exclusive. An entry for a generic component without `#[check_params(…)]` is
checked at unit parameters, which a fully generic provider passes vacuously and a provider for
particular types fails. An empty `#[check_params()]` skips the entry silently. See
[checking](checking.md).

### `check_components!`

`check_components!` accepts any number of tables, including none. Each table names a context and
entries to check, with optional attributes, generics, and a `where` clause:

```ebnf
CheckComponents -> CheckTable*

CheckTable      -> TableAttr* Generics? ContextType WhereClause? `{` CheckEntries `}`

TableAttr       -> `#` `[` `check_trait` `(` IDENTIFIER `)` `]`
                 | `#` `[` `check_providers` `(` Type ( `,` Type )* `,`? `)` `]`

ContextType     -> Type

CheckEntries    -> ( CheckEntry ( `,` CheckEntry )* `,`? )?

CheckEntry      -> CheckKey ( `:` CheckValue )?

CheckKey        -> Type
                 | `[` ( Type ( `,` Type )* `,`? )? `]`

CheckValue      -> CheckParam
                 | `[` ( CheckParam ( `,` CheckParam )* `,`? )? `]`

CheckParam      -> Generics? Type
```

Omit the entry value for a component without parameters; otherwise, supply the parameters to check.
A generic component listed without a value is checked at unit parameters, which a fully generic
provider passes vacuously. Arrays of keys or values generate checks for every combination; an empty
value array falls back to the unit check, and an empty key array checks nothing.
`#[check_trait(Name)]` overrides the default `__Check{Context}` name, and is required when the
context is not a path, such as `&'a Person`. Each attribute may appear once.

Use `#[check_providers(…)]` to assert `IsProviderFor` on each listed provider instead of
`CanUseComponent` on the context. This gives each layer of a higher-order provider its own check
location. A generic table such as `<T> Gen<T>` checks the providers at every instantiation, since
the generated trait takes the context as a parameter. See [checking](checking.md).

A check table generates a marker trait for the asserted bound and an empty impl for each entry. The
impl compiles only if the bound holds. A successful build is the passing assertion; the checks do
not run at runtime.

Default checks assert `CanUseComponent<Component, Params>` on the context. With
`#[check_providers(…)]`, they assert `IsProviderFor<Component, Context, Params>` on each named
provider.

### `cgp_namespace!`

The body is an optional generic list and `new`, a namespace name, an optional parent, and an optional table:

```ebnf
CgpNamespace    -> Generics? `new`? NamespaceName ( `:` ParentNamespace )? ( `{` NamespaceBody `}` )?

NamespaceName   -> IDENTIFIER GenericArgs?
ParentNamespace -> TypePath GenericArgs?

NamespaceBody   -> Statement* ( Mapping ( `,` Mapping )* `,`? )?
```

`cgp_namespace!` reuses the wiring mappings, usually `=>` for path redirection or `:` for a direct
provider. The colon in the header names a parent namespace, adding its lookups to the child’s own
entries.

Omit the table when the namespace adds nothing to its parent. `new Child: Parent` generates the
struct, trait, and inheritance impl. Only `{` or the end of input may follow the header. In
contrast, `delegate_components!` always requires braces.

Contexts use the following statements inside their wiring tables to import namespace entries:

```ebnf
Statement     -> NamespaceStmt | ForStmt

NamespaceStmt -> `namespace` IDENTIFIER `;`

ForStmt       -> `for` `<` IDENTIFIER `,` IDENTIFIER `>` `in` TypePath WhereClause?
                 `{` ( NormalMapping ( `,` NormalMapping )* `,`? )? `}`

NormalMapping -> Key `:` ProviderValue
```

`namespace Name;` forwards unresolved lookups through that namespace. A `for` statement binds key
and provider variables from the table named after `in`, then generates the body’s `:` mappings for
those entries. Its optional `where` clause is added to each generated impl. Entry attributes are
rejected. See [namespaces](namespaces.md).

---

## Type-level construction macros

Type-level construction macros encode strings, lists, shapes, and paths for CGP lookups. Their
inputs are:

```ebnf
SymbolInput  -> STRING_LITERAL

ProductInput -> ( Type ( `,` Type )* `,`? )?          // Product!  (type position)
ProductExpr  -> ( Expression ( `,` Expression )* `,`? )?  // product! (value position)

SumInput     -> ( Type ( `,` Type )* `,`? )?

PathInput    -> `@` PathSegment ( `.` PathSegment )*
PathSegment  -> Type

StructInput  -> NamedFields | TupleFields               // Struct!, any delimiter
NamedFields  -> ( IDENTIFIER `:` Type ( `,` IDENTIFIER `:` Type )* `,`? )?
TupleFields  -> ( Type ( `,` Type )* `,`? )?

EnumInput    -> ( Variant ( `,` Variant )* `,`? )?
Variant      -> IDENTIFIER ( `(` TupleFields `)` | `{` NamedFields `}` )?
```

`Symbol!("abc")` expands to `Symbol<3, Chars<'a', Chars<'b', Chars<'c', Nil>>>>`. The leading const
is the byte length, so `Symbol!("世界")` records `6`. It supplies a length that the supported stable
Rust version cannot compute from `Chars` in const position.

`Product![A, B]` expands to `Cons<A, Cons<B, Nil>>`, and `product![…]` constructs the corresponding
value. Empty products use `Nil`. `Sum![A, B]` expands to `Either<A, Either<B, Void>>`, ending in the
uninhabited `Void`.

`Struct!` and `Enum!` expand to the `Fields` that `#[derive(HasFields)]` gives the same body: named
fields become `Field<Symbol!("name"), T>` entries, positional fields `Field<Index<N>, T>` entries,
and variants `Field<Symbol!("Variant"), Payload>` entries of a `Sum!`. A `Struct!` body is named
when its entries start with `name:`, whatever the delimiter. A variant with a single positional
field carries its bare type. A struct with one has a list with one entry since `cgp` v0.9.0, and
its bare type on v0.8.0. Attributes, visibility, `_`, duplicates, and discriminants are rejected,
and a keyword field name must be written raw, as in `Struct! { r#type: u8 }`.

`Path!(@app.error.FooComponent)` expands to a `PathCons` chain. Lowercase non-primitive segments
become `Symbol!` tags; capitalized or primitive segments remain types, so in a wiring path a capitalized
name nothing declares is `[CGP-E044]` under `cargo cgp check`. See
[type-level-primitives](type-level-primitives.md).

---

## Derives

Data derives do not accept custom arguments. `HasField`, `HasFields`, `CgpData`, `CgpRecord`,
`CgpVariant`, `BuildField`, `ExtractField`, and `FromVariant` generate code from the annotated
item’s structure. Named struct fields use `Symbol!` tags, and tuple fields use `Index<N>`. Since
`cgp` v0.9.0, `CgpData`, `CgpRecord`, and `CgpVariant` also make each partial type forward every
component to the type itself, as [extensible-data](extensible-data.md#wiring-of-partial-records)
describes.

`CgpVariant`, enum `CgpData`, `ExtractField`, and `FromVariant` require each variant to carry one
unnamed payload, as in `Circle(Circle)`, or no fields at all. A variant with no fields (`Closed`,
`Closed()`, or `Closed {}`) carries the payload `Nil`. Multi-field tuple variants and struct-style
variants with fields fail. Since `cgp` v0.9.0, the message names the variant and the fix, as
``the variant `Rect` holds named fields, but a variant holds one unnamed field or none; move the fields into a payload struct, as `Rect(Rect)` ``.
On v0.8.0, it reads “Expected variant to contain exactly one unnamed field, or no fields”. Wrap a
richer payload in a dedicated struct. See [extensible-data](extensible-data.md)
for the derives and their restrictions.

---

## Reading error messages

Determine whether an error comes from macro parsing or Rust type checking. Parser errors usually
identify the rejected input directly. Type errors refer to generated traits and types, which must be
traced back to the original component or wiring.

### Wiring and dependency errors

An `IsProviderFor` failure means the provider cannot satisfy the component for the given context.
For example, `X: IsProviderFor<SomeComponent, Ctx, …>` may fail because a field, abstract type, or
trait implementation is missing. Read the nearby dependency notes and supply the named requirement. Do not
write an `IsProviderFor` impl to suppress the error; the provider macros generate it. See
[components](components.md).

A failed `Ctx: DelegateComponent<SomeComponent>` bound means the context lacks wiring for that
component. Add the delegation entry. A [check](checking.md) distinguishes this from an
`IsProviderFor` failure, where a provider is selected but its dependencies are unsatisfied.

A `CanUseComponent` error reports a failed wiring assertion from `check_components!` or
`delegate_and_check_components!`. Trace the named unmet bound through the provider chain. Some
requirements are ordinary traits without component markers; satisfy those through Rust impls or
bounds rather than wiring entries.

An `overflow evaluating the requirement …` error (`E0275`) means that the compiler gave up on a
lookup. Its place tells the causes apart:

- **At a check of a component:** the wiring leads back to itself, or grows at every step. The usual
  case is a component that the context delegates to `UseContext` as its only implementation. Use
  `UseContext` as an inner provider instead. See [wiring](wiring.md).
- **At a `cgp_namespace!`, or with `__Key__` in the message:** two namespaces inherit from each
  other.
- **At a field of the context and at its wiring:** the field names an abstract type of the context,
  as `<App as HasQuantityType>::Quantity`, and is the last field, or the type trait has `Send` as a
  supertrait. Put another field last, or implement the type trait by hand in place of the entry.

Ignore the compiler's advice to raise the recursion limit for these. It is right only for a long
lookup that does end, such as one that takes a long list apart entry by entry.

### Decoding printed type-level values

Read the characters in `Symbol<N, Chars<…>>` in order to recover the field name. The leading number
is the length. Other common expanded forms identify different structures: `Cons<…, Cons<…, Nil>>` is
a product list, `Either<…, Either<…, Void>>` is a sum list, and `PathCons<…, …>` is a namespace or
redirect path. See [type-level-primitives](type-level-primitives.md) for the full representations.

### Errors that underline the whole macro block

An error that underlines a whole macro invocation often comes from one entry. Generated tokens
usually keep the place of what you wrote, but some fall back to the invocation. So the broad
underline does not mean that every entry is wrong. Examples are a table that stands where
`namespace` expects a namespace (`E0404`), and one entry that a `check_components!` lists twice
(`E0119`).

For an `E0119` on a wiring table, the two carets usually stand on the conflicting entries, or on
an entry and the `namespace` statement whose routes it repeats. For an `E0207`, look for a
parameter that nothing determines, on an entry, a `#[default_impl]` provider, a `#[cgp_computer]`
function, or `#[impl_generics]`. An unconstrained `__Context__` beside an `E0107` is another
mistake: the header names a consumer trait where the provider trait belongs.

### Macro-parser errors

Parser and expansion errors often identify a specific input restriction. Use the diagnostic to
locate the syntax to change:

- **`expected :` near `open`, `namespace`, or `for`:** A statement usually appears after a mapping.
  Move all statements before the mappings.
- **``expected `;` `` or ``expected `=` `` on a `type` statement:** The statement ends with `;` and
  not with `,`, takes no bound on its left side, and needs the `@` in front of a path.
- **"The name is defined multiple times" on a `#[cgp_type]` trait:** Since `cgp` v0.9.0, a module,
  a type, or an import beside the trait clashes with the public module when it has the same name
  (`E0255` or `E0252`), and so do two traits with one name in snake case, as `HasHTTPType` and
  `HasHttpType` (`E0428`). Ignore the help to write `as`. A provider trait such as `Move` gives no
  module name and is rejected. Give the item or the trait another name.
- **"`__has_error_type` is ambiguous" (`E0659`) on a `#[cgp_type]` trait:** Since `cgp` v0.9.0, a
  glob import of an outer module clashes when that module has a `#[cgp_type]` trait of the same
  name, as `use super::*;` does in a module that declares the parent's trait again. Import the
  names one by one, or rename the trait.
- **Unsupported entry attribute:** `delegate_components!` and `cgp_namespace!` reject attributes on
  entries. Remove the attribute or use the macro that supports it.
- **Rejected const generic:** Component-trait parameters and provider-trait arguments must fit the
  type-based dispatch representation. An associated `const` item on a trait is allowed.
- **Errors in the generated code of a component trait:** Some shapes that Rust accepts in a plain
  trait fail under `#[cgp_component]`. Leave out a default such as `T = u32`. Put a `?Sized` type
  parameter last. Bound an associated type at its declaration instead of in the trait's `where`
  clause, and name it as `Self::Out`. Replace a typed receiver such as `self: Rc<Self>` with an
  argument `this: Rc<Self>`. Put a method that needs `#[cfg]` into a component of its own.
- **``the variant `Rect` holds named fields, but a variant holds one unnamed field or none``,** or
  on v0.8.0 **“Expected variant to contain exactly one unnamed field, or no fields”:** Wrap the
  variant's fields in a separate struct and make it the variant's one unnamed field, as the
  message's `Rect(Rect)` shows.
- **``cannot find type `Box` in this scope`` on an enum variant:** A `no_std` crate is deriving
  `CgpVariant`, `CgpData`, or `ExtractField` over a variant with no fields, whose mutable extractor
  uses `Box`. Add `extern crate alloc; use alloc::boxed::Box;`.
- **Generic `#[cgp_auto_dispatch]` method:** On v0.8.0, non-lifetime method parameters require a
  quantified bound that Rust cannot express, so the macro rejects them. It also rejects every trait
  item other than a method. Since `cgp` v0.9.0, it accepts method type and const parameters and
  associated types.
- **`Self` in a `#[cgp_auto_dispatch]` method:** Since `cgp` v0.9.0, `Self` may appear only in the
  receiver, in the trait's own associated types, and in `where Self: Sized`. The macro rejects any
  other use, and a supertrait's type projected on `Self`, as `Self::Error`, each with a message
  naming the method. It also rejects an associated const, an associated type with parameters or a
  `where` clause, and a trait `where` clause on the trait's own associated type.
- **``needs at least one method`` from `#[cgp_auto_dispatch]`:** Since `cgp` v0.9.0, the macro
  rejects a trait without methods, since its bounds on the payloads come from the methods. Implement
  a marker trait for the enum by hand. On v0.8.0, a marker trait holds for an enum whose payloads
  do not implement it.
- **`E0106` on the output of a component's method:** In `#[cgp_component]` and `#[cgp_impl]`, an
  output such as `-> &str` cannot leave its lifetime out beside a second borrowed argument, because
  the receiver becomes an ordinary argument. Name the receiver's lifetime in the trait and in the
  provider, as `fn find<'a>(&'a self, key: &str) -> &'a str`, and leave `key` without it, unlike
  the compiler's suggestion.
- **Typed `#[cgp_auto_dispatch]` receiver:** A receiver such as `self: Box<Self>` is rejected; use
  `self`, `&self`, or `&mut self`. The attribute itself takes no arguments.
- **`impl Trait` in `#[cgp_computer]` or `#[cgp_producer]`:** A provider impl cannot name it, so
  declare a generic parameter for an argument and a concrete return type.
- **A `#[cgp_computer]` parameter only the return type uses:** The generated impl cannot determine
  it, so the macro rejects it. Take an argument whose type names it, or write a `Computer` provider
  by hand on a provider generic over it.
- **``must be written as `Result<T, E>` ``** from `#[cgp_computer]` or `#[cgp_producer]`: only this
  spelling selects the fallible promotion, so write the error type. A path such as `io::Result<T>`
  gives no error, and its `Err` is returned as a success.

---

## Further reference

The topic references explain these grammars through worked examples:

- [Components](components.md): Trait generation and provider impls.
- [Wiring](wiring.md): Delegation tables and dispatch.
- [Checking](checking.md): Assertions and dependency diagnostics.
- [Functions and getters](functions-and-getters.md): Function macros, field access, and modifiers.
- [Abstract types](abstract-types.md): Type components and `#[use_type]`.
- [Higher-order providers](higher-order-providers.md): Inner-provider bounds and calls.
- [Namespaces](namespaces.md): Shared wiring and defaults.
- [Handlers](handlers.md): Computation macros and promotion.
- [Extensible data](extensible-data.md): Data derives and shape restrictions.
- [Type-level primitives](type-level-primitives.md): Strings, lists, and paths.

Fetch the relevant page from the online
[CGP knowledge base](https://github.com/contextgeneric/cgp-knowledge-base/tree/main/cgp) for a
construct's exhaustive syntax, corner cases, and implementing source. The `reference/macros/`
documents contain the Syntax Grammar and Expansion sections used by this reference.
