# Wiring

Wiring selects the provider for each component on a context. A [component](components.md) separates
the consumer trait callers use from the provider trait implementations supply; the context's
type-level table connects them. `delegate_components!` defines that table, and generated blanket
impls resolve calls through it at compile time. This reference describes CGP v0.8.0 and assumes
`use cgp::prelude::*;`.

## `DelegateComponent`

`DelegateComponent<Key>` maps a key type to a delegate type on `Self`:

```rust
pub trait DelegateComponent<Key: ?Sized> {
    type Delegate;
}
```

The table consists of trait impls and contains neither methods nor runtime data. Implementing
`DelegateComponent<Key>` sets the entry; projecting `<Self as DelegateComponent<Key>>::Delegate`
reads it. Rust's coherence rules permit at most one applicable impl for each `Self` and `Key`, so a
lookup has an unambiguous result.

Component entries map `…Component` markers to provider types. The compiler resolves these
associations and emits statically dispatched calls, without a runtime table or vtable lookup. Two
entries resolve the same way and then call through a vtable. `UseDyn` calls a trait object stored in
a field, as [Choosing a provider at runtime](#choosing-a-provider-at-runtime) describes, and
`UseDynDispatch` one that is the value itself, as [Trait objects as
values](#trait-objects-as-values) describes.

A component entry connects the context to the selected provider through generated blanket impls.
Once the provider's dependencies are satisfied, the context implements the consumer trait and calls
such as `app.greet()` forward to that provider.

`DelegateComponent` can also use arbitrary keys, such as shape types or tags. A
[higher-order provider](higher-order-providers.md) can read such a dispatch table without each key
naming a component.

## `delegate_components!`

Use `delegate_components!` to generate wiring impls from `Key: Provider` entries. This table selects
`RectangleArea` for `Rectangle`'s area component:

```rust
#[derive(HasField)]
pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

delegate_components! {
    Rectangle {
        AreaCalculatorComponent: RectangleArea,
    }
}
```

With this wiring, `rect.area()` resolves to `RectangleArea` when its dependencies are met. The
target before the braces identifies the context or intermediary provider table carrying the entries.

Use a bracketed key list when several components share a provider. The macro emits a separate entry
for each marker:

```rust
delegate_components! {
    Rectangle {
        [
            AreaCalculatorComponent,
            PerimeterCalculatorComponent,
        ]: RectangleGeometry,
        GreeterComponent: GreetHello,
    }
}
```

The geometry entries both select `RectangleGeometry`, while `GreeterComponent` selects `GreetHello`.
The bracketed form has the same effect as listing each geometry entry separately.

Add `new` before the target to declare its struct along with its wiring. Since `cgp` v0.9.0, a doc
comment above `new` goes to that struct. This is the usual way to define an **aggregate provider**,
a zero-sized provider that delegates a group of components to other providers:

```rust
delegate_components! {
    new GeometryComponents {
        AreaCalculatorComponent: RectangleArea,
        PerimeterCalculatorComponent: RectanglePerimeter,
    }
}
```

Other contexts can reuse the aggregate by delegating the grouped components to it. For example,
`delegate_components! { App { [AreaCalculatorComponent, PerimeterCalculatorComponent]: GeometryComponents } }`
gives `App` the geometry providers selected above.

Wire aggregate providers with plain `delegate_components!` and verify them through the contexts that
use them. `delegate_and_check_components!` would check the aggregate as though it were its own
context, which does not test its intended use. See [checking](checking.md) for aggregate-provider
checks.

A leading generic list applies the wiring to a family of types. For example,
`delegate_components! { <T> MyContext<T> { … } }` defines entries for every `MyContext<T>`.

### Binding an abstract type

Since `cgp` v0.9.0, a `type` statement binds the abstract type of a `#[cgp_type]` trait, before the
entries of the table:

```rust
use cgp::core::error::error_type_provider::Error;

delegate_components! {
    App {
        type Error = AppError;

        GreeterComponent: GreetHello,
    }
}
```

It means the same as `ErrorTypeProviderComponent: UseType<AppError>`, which v0.8.0 needs. The left
side is a key by its short or its full name, a list, or an `@`-path. See [abstract
types](abstract-types.md#binding-a-concrete-type-with-type) for the forms, where to import the
short name, and the errors.

### What the macro generates

Each entry generates a `DelegateComponent` impl for lookup and an `IsProviderFor` impl for
dependency propagation. The rectangle entry's lookup impl is:

```rust
impl DelegateComponent<AreaCalculatorComponent> for Rectangle {
    type Delegate = RectangleArea;
}
```

The provider blanket impl reads `DelegateComponent` to find the chosen provider. The companion
`IsProviderFor` impl propagates that provider's requirements, allowing checks to identify missing
transitive [impl-side dependencies](components.md). The blanket impl requires both impls on the
table, so a hand-written `DelegateComponent` impl alone does not wire the component: a call then
fails with `E0599`. Write wiring with `delegate_components!`. Defining the wiring alone does not
prove those dependencies are satisfied; verify the context with [checking](checking.md).

`cargo cgp check` names the common mistakes in a table. A consumer trait written as a key is
`[CGP-E040]`, a component that exists but is not imported `[CGP-E041]`, a key built by appending
`Component` to a consumer trait's name where the marker follows the provider trait `[CGP-E042]`,
and a provider nothing declares `[CGP-E043]`. A misspelled component name is `[CGP-E042]` too,
since `cargo-cgp` v0.2.0. That version also words the mistakes in a `type` statement: `[CGP-E063]`
for a name that is not the key of an abstract type, and `[CGP-E041]` or `[CGP-E042]` for a short
name that is not in scope or misspelled. A key the tool cannot settle, such as one that two
components share the name of, keeps rustc's own message. A provider that does not fit its entry
gets a `help` naming the right one, such as `UseFields` in place of `UseField` on a getter with
several methods, or `open` in place of a `UseDelegate` whose component lacks `#[derive_delegate]`.

## Explicit delegation

A direct consumer impl can perform the same forwarding as a wiring entry. The following
implementation calls `RectangleArea`'s provider-trait method and passes `self` as its context:

```rust
impl CanCalculateArea for Rectangle {
    fn area(&self) -> f64 {
        <RectangleArea as AreaCalculator<Self>>::area(self)
    }
}
```

`AreaCalculatorComponent: RectangleArea` selects the same call path through generated blanket impls.
It covers every method in the trait without manual forwarding and also generates
dependency-propagation support. Prefer the table form; use explicit forwarding to explain the
mechanism or deliberately bypass the table for one trait.

## Direct implementation of a consumer trait

Implement the consumer trait directly when its behavior is specific to one context and a reusable
provider adds little. The consumer trait remains an ordinary Rust trait:

```rust
impl CanGreet for Person {
    fn greet(&self) {
        println!("Hello, I am {}", self.name);
    }
}
```

`person.greet()` calls this implementation directly. Do not also wire the same component on
`Person`: the wiring's blanket impl would supply a second consumer impl and conflict with the direct
one.

## `UseContext`

`UseContext` adapts a context's existing consumer-trait implementation into a provider. It is a
zero-sized marker used at the type level:

```rust
pub struct UseContext;
```

`UseContext` forwards from the provider trait to the consumer trait, reversing the usual delegation
direction. For each component, `#[cgp_component]` generates an impl like this one, which calls the
context's existing `CanGreet` implementation:

```rust
impl<Context> Greeter<Context> for UseContext
where
    Context: CanGreet,
{
    fn greet(context: &Context) {
        <Context as CanGreet>::greet(context)
    }
}
```

Use `UseContext` as an inner provider when a [higher-order provider](higher-order-providers.md)
should defer to the context's existing implementation. Higher-order providers often make it the default
type argument, allowing wiring to name an explicit inner provider only when that choice should
differ. Since `cgp` v0.9.0, `CopyField` and `CloneField` also default their inner getter to
`UseContext`. It reads the field named by the argument's tag through the context's `HasField` impl.

Never delegate a component to `UseContext` when that delegation is the context's only implementation
of the component. Resolution would require the consumer trait to obtain the provider trait, then
require the same consumer trait again. The cycle produces an overflow or unsatisfied-bound error. An
inner `UseContext` call must resolve through an independently available implementation.

## `WithProvider` and `UseDefault`

`WithProvider` adapts a lower-level provider to a named component, while `UseDefault` selects a
component's default method bodies. Both are zero-sized providers that can appear in ordinary wiring
entries.

`WithProvider<Inner>` connects a general provider mechanism to a component-specific interface. For
example, [`FieldGetter`](functions-and-getters.md) reads a tagged field without knowing the getter
component's name, and [`TypeProvider`](abstract-types.md) supplies a type without naming an
abstract-type component. The adapter forwards the component's operation to that mechanism.

Common aliases avoid spelling out the adapter:

- **`WithField` and `WithFieldRef`:** Adapt a field getter to a getter component.
- **`WithType` and `WithDelegatedType`:** Adapt a type provider to an abstract-type component.
- **`WithContext`:** Answer the component from the context's own generic `HasType` or `HasField`
  entry, keyed by the component's marker. It is not `UseContext`: wiring a component to `UseContext`
  calls that same component back through the context and overflows.

An entry such as `NameGetterComponent: WithField<…>` selects the field getter named inside the
adapter. `WithType` and `WithField` match the bare `UseType` and `UseField` on the components that
have both impls, but a `#[cgp_type]` component takes a field's type only as `WithField<Tag>`, since
the macro generates no `UseField` impl.

`UseDefault` supplies a provider name for a component whose methods all have default bodies. The
author writes an empty `#[cgp_impl(UseDefault)]` impl to accept those defaults, then wires the
component to `UseDefault`. The macros do not automatically implement every component for it. A
concrete context can also accept consumer-trait defaults through an empty direct impl.

## Dispatching a component per type with `open`

Use `open` to select a provider per type argument of a generic component. It stores the per-type
entries in the context's own table. For a `CanCalculateArea<Shape>` component, this wiring chooses
the area provider by `Shape`:

```rust
delegate_components! {
    MyApp {
        open AreaCalculatorComponent;

        @AreaCalculatorComponent.Rectangle: RectangleArea,
        @AreaCalculatorComponent.Circle: CircleArea,
    }
}
```

Place `open` before plain `Component: Provider` mappings or the macro will fail to parse. A single
component may use `open AreaCalculatorComponent;` or `open { AreaCalculatorComponent };`. Open
several with `open { A, B };`.

Each `@Component.Key: Provider` entry selects a provider for one dispatch type. The example resolves
`CanCalculateArea<Rectangle>` through `RectangleArea` and `CanCalculateArea<Circle>` through
`CircleArea`, provided their dependencies are satisfied.

Bracketed path groups select alternatives for one segment and allow more segments afterward.
`@AreaCalculatorComponent.[Rectangle, Circle]: SomeProvider` wires both shapes to one provider.
Groups on several segments expand to every combination, as in
`@app.[FooComponent, BarComponent].[u64, String]: P`.

Braced groups select complete path tails and must end the path. Their alternatives may differ in
length and may nest. For example,
`@app.{ErrorRaiserComponent.{&'static str, String}, ErrorWrapperComponent}: AppErrors` covers
three routes, for a provider `AppErrors` that implements both components. Appending `.bool` after
the closing brace is invalid and produces `expected ':'`.

Put per-key generic parameters before the dispatch type.
`@SomeComponent.<'a, T> &'a T: SomeProvider` selects `SomeProvider` for references of that form
across all `'a` and `T`.

`open` uses the `RedirectLookup` impl generated by `#[cgp_component]` and does not require
`#[derive_delegate]`. It is suited to a context defining its own per-type wiring.

### Dispatching on a later parameter

An `open` key can select on any type parameter of the component, not only the first. The redirect
appends every type parameter of the consumer trait to the lookup path, in declaration order, and
skips lifetimes and consts. For `CanCompute<Code, Input>` the path is
`@ComputerComponent.Code.Input`, so a key has one segment per parameter:

```rust
use cgp::extra::handler::ComputerComponent;

delegate_components! {
    Interpreter {
        open ComputerComponent;

        @ComputerComponent.<Code> Code.MathExpr: DispatchEval,
        @ComputerComponent.<Code> Code.Plus<MathExpr>: EvalAdd,
        @ComputerComponent.<Code> Code.Literal<u64>: EvalLiteral,
    }
}
```

The per-key generic `<Code> Code` matches every code, so these entries dispatch on the input alone.
This replaces a legacy `UseInputDelegate` table. Write a concrete first segment to select on both
parameters, as in `@ComputerComponent.Eval.Plus<MathExpr>: EvalAdd`. A key that stops after the first
segment, such as `@ComputerComponent.Eval: EvalProvider`, matches that code with every input.

Every key ends in a wildcard, so a shorter key covers every longer key beneath it. Within one table,
key a first-parameter value either on its own or per later parameter, never both.
`@ComputerComponent.Eval` beside `@ComputerComponent.Eval.Plus<MathExpr>` fails with `E0119`, which
`cargo cgp check` reports as `[CGP-E011]`. A generic segment matches every value, so
`@ComputerComponent.<Code> Code.Plus<MathExpr>` also overlaps `@ComputerComponent.Eval`: a table
that dispatches on the input alone cannot key any code on its own.

A key that leaves out a parameter's segment, such as `@ComputerComponent.Shape` for an input
`Shape`, keys the first parameter instead. `cargo cgp check` then names the whole path that the
lookup reads, such as `@ComputerComponent.Area.Shape`, and the short key as a similar one. Write
the missing segment, as `@ComputerComponent.<Code> Code.Shape`, unless the table keys a code on
its own or `Shape` under a concrete code, which the generic key would overlap.

Use full namespace paths when the context joins a namespace that registers the component with
`#[prefix(...)]`. Opening that same component at its bare name conflicts with its namespace route.
See [namespaces](namespaces.md) for shared tables, prefixed paths, and the `namespace` statement.

### The legacy form

Legacy `UseDelegate` wiring stores the per-type entries in a separate table. The nested `new` form
declares that table inside the provider argument:

```rust
delegate_components! {
    MyApp {
        AreaCalculatorComponent: UseDelegate<new AreaCalculatorComponents {
            Rectangle: RectangleArea,
            Circle: CircleArea,
        }>,
    }
}
```

The macro emits a standalone `AreaCalculatorComponents` table and sets the outer delegate to
`UseDelegate<AreaCalculatorComponents>`. The resulting choices match the `open` example: `Rectangle`
uses `RectangleArea`, and `Circle` uses `CircleArea`. The difference is that the choices reside in
the separate table.

Prefer `open` for new per-type wiring. The legacy form remains for compatibility and is expected to
be deprecated and removed. See [higher-order providers](higher-order-providers.md) when reading its
dispatch mechanics in existing code.

## Choosing a provider at runtime

Since `cgp` v0.9.0, a context can choose a component's provider at runtime, from configuration, a
test, or a later assignment, by storing it as a trait object in a field. Mark the component with
`#[derive_dyn]` beside `#[cgp_component]`. The attribute generates three items:

- **`Dyn{Provider}<Context>`:** a dyn-compatible trait, the provider trait with a `&self` receiver
  added before the context parameter of each method. `#[derive_dyn(Name)]` names it otherwise, for a
  default name that would clash.
- **An impl for `AsDyn<P>`:** for every provider `P` of the component, `AsDyn::<P>::new()` is a
  value of the dyn-compatible trait whose methods call `P`. `AsDyn<P>` is `Send` and `Sync` for
  every `P`.
- **An impl for `UseDyn<Tag>`:** the provider trait, implemented by reading the field `Tag`,
  dereferencing it through any pointer, such as `Box`, `Arc`, `Rc`, or `&`, and calling the value's
  method with the context.

`UseDyn` and `AsDyn` come from `cgp::core::component`, outside the prelude. A context that sends
notifications by email or by Slack carries the fields of both providers and the chosen one:

```rust
use std::sync::Arc;

use cgp::core::component::{AsDyn, UseDyn};
use cgp::core::error::{ErrorRaiserComponent, error_type_provider};
use cgp::extra::error::RaiseFrom;

#[cgp_component(Notifier)]
#[derive_dyn]
#[use_type(HasErrorType.Error)]
pub trait CanNotify {
    fn notify(&self, recipient: &str, message: &str) -> Result<String, Error>;
}

#[derive(HasField)]
pub struct App {
    pub smtp_relay: String,
    pub slack_channel: String,
    pub notifier: Arc<dyn DynNotifier<App> + Send + Sync>,
}

delegate_components! {
    App {
        open ErrorRaiserComponent;
        type error_type_provider::Error = String;

        @ErrorRaiserComponent.String: RaiseFrom,
        NotifierComponent: UseDyn<Symbol!("notifier")>,
    }
}

check_components! {
    App {
        NotifierComponent,
    }
}

check_components! {
    #[check_trait(CheckSelectableNotifiers)]
    #[check_providers(NotifyByEmail, NotifyBySlack)]
    App {
        NotifierComponent,
    }
}

pub fn notifier_from_config(kind: &str) -> Option<Arc<dyn DynNotifier<App> + Send + Sync>> {
    match kind {
        "email" => Some(Arc::new(AsDyn::<NotifyByEmail>::new())),
        "slack" => Some(Arc::new(AsDyn::<NotifyBySlack>::new())),
        _ => None,
    }
}
```

`NotifyByEmail` and `NotifyBySlack` are ordinary `#[cgp_impl]` providers of `Notifier`, each reading
its own field. The email provider also raises a `String` error through the context, which the
`open` entry wires to `RaiseFrom`. Each `app.notify(...)` reads the field and makes one indirect
call, and the provider behind that call keeps its static wiring. Follow these rules:

- **Check every selectable provider.** `check_components!` on the `UseDyn` entry checks the field
  and its dyn type, not the providers the field may hold. Without the `#[check_providers]` check, a
  provider whose field the context lacks fails only at its conversion to the trait object, with an
  `E0277` that leads with the provider and its provider trait, as ``the trait bound
  `NotifyBySlack: Notifier<App>` is not satisfied``, and names the missing field only in a `help:`
  note, as a truncated `HasField<Symbol<…>>` bound.
- **Name an associated type in the dyn type.** A component's associated type without parameters
  passes through, and the field names it, as `dyn DynTemplateRenderer<App, Output = String>`;
  omitting it fails with `E0191`.
- **Stateful values implement the trait directly.** A type of the user's own, such as a test's
  recording notifier, implements `DynNotifier<Context>` for every context and is stored in the field
  like an `AsDyn` value.
- **Write a lifetime that an output holds.** `-> &str`, `-> Option<&str>`, and `-> Cow<'_, str>`
  borrow from the context through a dyn value too. A hidden lifetime, as in `Cow<str>`, fails with
  lifetime errors on generated types. Beside a second borrowed argument, every component needs the
  lifetime named, as `fn find<'a>(&'a self, key: &str) -> &'a str`.
- **A higher-ranked field for a lifetime parameter.** A component `CanLabel<'a>` gets
  `DynLabeler<'a, Context>`, stored as `Box<dyn for<'a> DynLabeler<'a, App>>`.
- **`open` for a type parameter.** A component with a type parameter gets one dyn trait over it, and
  `open` wires each value to its own field, as
  `@PriceFormatterComponent.Usd: UseDyn<Symbol!("usd_formatter")>`.

The macro rejects, with a message on the item, every component it cannot serve: a method without a
receiver or with any receiver but `&self`, a method with type or const parameters, `impl Trait` in
an argument or the return type, `impl Future` included, a generic associated type, and an associated
const. `#[cgp_type]` and `#[cgp_getter]` reject the attribute, and `#[cgp_auto_getter]` drops it
without an error. The error components cannot take it, since `raise_error` has no receiver.

An `async fn` passes the check, and the async attribute beside it decides whether the dyn type
compiles. Under CGP's `#[async_trait]`, the dyn type fails with `E0038`, because a trait object
cannot serve an `async fn`. Use the `async-trait` crate's `#[async_trait::async_trait]` below
`#[cgp_component]`, which boxes each future. Its default form returns a `Send` future and needs a
`Sync` context, such as through `#[extend(Sync)]`. The field must then keep the context `Sync`, as
`Arc<dyn DynNotifier<App> + Send + Sync>` does. The crate's `?Send` form needs neither.

## Dispatching an enum on its variants

Since `cgp` v0.9.0, a component can send an [extensible enum](extensible-data.md) to the provider
wired for its current variant's payload. Mark the component with `#[derive_dispatch]` beside
`#[cgp_component]`. Mark the value that each method dispatches on with `#[dispatch]`. The attribute
implements the provider trait for `UseDispatch<Inner = UseContext>`, which comes from
`cgp::core::component`, outside the prelude:

```rust
use cgp::core::component::UseDispatch;
use cgp::core::error::error_type_provider;

#[cgp_component(Encoder)]
#[derive_dispatch]
#[use_type(HasErrorType.Error)]
pub trait CanEncode<T> {
    fn encode(&self, #[dispatch] value: &T) -> Result<String, Error>;
}

#[derive(CgpData)]
pub enum FooBar {
    Foo(Foo),
    Bar(Bar),
}

delegate_components! {
    App {
        open EncoderComponent;
        type error_type_provider::Error = String;

        @EncoderComponent.Foo: EncodeFoo,
        @EncoderComponent.Bar: EncodeBar,
        @EncoderComponent.FooBar: UseDispatch,
    }
}

check_components! {
    App {
        EncoderComponent: [Foo, Bar, FooBar],
    }
}
```

`App.encode(&FooBar::Bar(bar))` returns what `App.encode(&bar)` returns, through `EncodeBar`. The
default `Inner`, `UseContext`, sends each payload back through the context's own wiring. A payload
that is itself an enum wired to `UseDispatch` therefore dispatches again. `UseDispatch<EncodeDebug>`
names one provider for every variant instead, without an entry per payload.

When every method marks its receiver, the enum is the context. Each payload then becomes the
context of its own call, and the enum is wired once:

```rust
#[cgp_component(AreaCalculator)]
#[derive_dispatch]
pub trait HasArea {
    fn area(#[dispatch] &self) -> f64;
}

#[derive(CgpData)]
pub enum Shape {
    Circle(Circle),
    Square(Square),
}

delegate_components! {
    Shape {
        AreaCalculatorComponent: UseDispatch,
    }
}
```

Each payload implements `HasArea`, directly or through its own wiring, and
`Shape::Square(square).area()` calls the square's. A payload may be a foreign type with a direct
impl. A fieldless variant's payload is `Nil`, so one impl for `Nil` serves every fieldless variant.
`#[cgp_auto_dispatch]` gives a plain trait the same receiver dispatch without a component or wiring,
but it cannot serve foreign or `Nil` payloads. Since `cgp` v0.9.0, it generates its dispatch through
the same walk, as [handlers](handlers.md#dispatching-over-extensible-data) describes.

A hidden walk trait per method, over the enum's variant list, resolves the match at compile time.
A variant without a provider fails at `check_components!` with an error that names the
payload, such as an unsatisfied `UseContext: Encoder<Partial, Bar>`. Follow these rules:

- **One marker per method.** Every method marks exactly one argument of type `P`, `&P`, or
  `&mut P` for one type parameter `P` of the trait, at any position, or marks `self`, `&self`, or
  `&mut self`. Every method dispatches on the same type, which may appear nowhere else in its
  signature or bounds.
- **Associated types agree.** Each associated type takes its value from the first variant's
  provider, and every other variant's provider must give the same type, which may be `str` for a
  `type Name: ?Sized;`. An associated const is rejected.
- **Imported types under receiver dispatch.** Import each supertrait type with `#[use_type]`, such
  as `Error`. For each imported type that a method names, the walk requires each payload's type to
  equal the enum's. A type projected on `Self` by hand, as `Self::Error`, is rejected.
- **Bounds on `P` carry over.** A bound such as `trait CanSummarize<T: Debug>` is copied to each
  payload, so every payload must meet it. A `?Sized` on `P` is not, so a component that also serves
  `str` may take the attribute.

The macro rejects a method without a marker, a typed receiver, and a use of the dispatched type
that breaks these rules, each with a message on the item. `#[cgp_getter]` and `#[cgp_type]` reject
the attribute. These limits remain, without a message of the macro:

- **A borrowing enum must be `'static`,** such as `Borrowing<'x>` or `Event<&'x str>`, under
  `&self`, `&mut self`, or a marked `&P` with an elided or method lifetime. An owned form, or a
  borrow for a lifetime parameter of the trait, takes any lifetime.
- **An async method that returns a borrow of its dispatched value** gives a future that is not
  provably `Send`, with rustc's "not general enough" error. Other async methods, the borrowed
  handler traits such as `CanHandleRef` included, give `Send` futures when each variant's is.
- **An async method that returns a borrow of an abstract type,** as `&Text` for an imported `Text`,
  fails with `E0309`. Return an owned value or a concrete type such as `&str`.
- **A self-containing enum behind `Box`** dispatches on an argument only when the boxed payload's
  provider is written for the concrete context. A provider generic over the context that names the
  trait in `#[uses]` overflows with `E0275`.
- **An enum without variants** gets no impl of a trait with associated types.
- **An imported type without a known size,** such as `str`, works under receiver dispatch only
  where the methods name it behind a reference, as `&Name`. Elsewhere, as in `Box<Name>`, declare
  it as the component's own `type Name: ?Sized;`.
- **A returned `impl Trait`,** other than `impl Future<Output = T>`, gives `E0308`, since each
  provider returns a type of its own. Return a boxed value. A further bound on the future, as
  `+ Send`, gives `E0277`. Leave it out: the future of a concrete enum is `Send` when each variant's
  is.
- **A bound on the lifetime of a marked borrow,** as
  `fn pick<'a: 'b, 'b>(#[dispatch] &'a self, other: &'b str) -> &'b str`, is lost in the method's
  parameter list ("lifetime may not live long enough"). Write it in the method's `where` clause,
  as `where 'a: 'b`.
- **A lifetime left out of the output** gives `E0106` in a method without a receiver, and where the
  type hides it, as `Cow<str>`. Write `fn encode<'a>(#[dispatch] value: &'a T) -> &'a str`, and
  `Cow<'_, str>`.
- **An associated type with generic parameters or a `where` clause** gives `E0107` or `E0277`. For
  a type that borrows, declare `type Out: ?Sized;` and return `&'a Self::Out`.
- **An import that names the dispatched parameter,** as `#[use_type(HasOutType.Out in T)]`, gives
  `E0425` on `T` once a method names it. Declare `type Out;` on the component, which each provider
  sets.
- **A supertrait's type projected by hand** beside an own type of the same name gives `E0425` on
  `__Context__`. Import it with `#[use_type(HasOtherUnit.{Unit as OtherUnit})]`.

## Trait objects as values

Since `cgp` v0.9.0, a context can wire a pointer to a trait object like any other value type, so one
list can hold values of several types. Use it where an enum cannot name every type, such as where
other crates add types. Mark the component with `#[derive_dyn_dispatch]` beside `#[cgp_component]`,
and mark one argument of each method with `#[dispatch]`. The attribute generates three items:

- **`DynDispatch{Provider}<Context>`:** a dyn-compatible trait whose receiver is the marked value.
  `#[derive_dyn_dispatch(Name)]` names it otherwise.
- **A blanket impl of it** for every value type that the context can pass to the component.
- **An impl for `UseDynDispatch`:** the provider trait, for every pointer to such a trait object. It
  comes from `cgp::core::component`, outside the prelude.

```rust
use cgp::core::component::UseDynDispatch;

#[cgp_component(Encoder)]
#[derive_dyn_dispatch]
pub trait CanEncode<Value> {
    fn encode(&self, #[dispatch] value: &Value) -> String;
}

#[cgp_impl(new EncodeList)]
#[uses(CanEncode<Value>)]
impl<Value> Encoder<Vec<Value>> {
    fn encode(&self, values: &Vec<Value>) -> String {
        let items: Vec<String> = values.iter().map(|value| self.encode(value)).collect();
        format!("[{}]", items.join(","))
    }
}

pub type AnyValue = Box<dyn DynDispatchEncoder<App>>;

delegate_components! {
    App {
        open EncoderComponent;

        @EncoderComponent.String: EncodeText,
        @EncoderComponent.u64: EncodeNumber,
        @EncoderComponent.<Value> Vec<Value>: EncodeList,
        @EncoderComponent.AnyValue: UseDynDispatch,
    }
}

check_components! {
    App {
        EncoderComponent: [String, u64, Vec<AnyValue>],
    }
}

pub fn encode_all() -> String {
    let values: Vec<AnyValue> = vec![Box::new("a".to_owned()), Box::new(1_u64)];

    App.encode(&values)
}
```

Each element reaches the provider that `App` wires for its type. The context still chooses: two
contexts can encode a `String` in different ways, where a plain `Box<dyn Encode>` has one
implementation per type. Each call makes one indirect call, and the provider behind it keeps its
static wiring. Follow these rules:

- **Name each value type in the check.** A check of the `Box` covers the pointer alone. A type
  without an entry otherwise fails at its `Box::new`, with an `E0277` on
  `RedirectLookup<App, …>: Encoder<App, bool>` that does not say that the entry is missing.
- **The key is the whole pointer type.** `Box<dyn X>` and `Box<dyn X + Send>` need an entry each. A
  borrowed trait object takes its lifetime, as
  `@EncoderComponent.<'a> &'a (dyn DynDispatchEncoder<App> + 'a)`. A `Box` without a lifetime holds
  only `'static` values, so write `<'a> Box<dyn DynDispatchEncoder<App> + 'a>` for a value that
  borrows. One entry
  `@EncoderComponent.<T: ?Sized> Box<T>` covers every `Box`, and conflicts with any other entry for
  a `Box` (`E0119`).
- **Any pointer works for `&P`,** such as `Box`, `Rc`, `Arc`, or `&`. One method with `&mut P` makes
  every method need `DerefMut`, which `Box` and a `&mut` reference have.
- **Call the component,** as `app.encode(&boxed)`, never the generated `dyn_encode`. Never implement
  the generated trait by hand, which conflicts with the blanket impl (`E0119`). Wire the type.
- **Cast in an iterator chain,** as `.map(|n| Box::new(n) as _)`, since `Box::new` converts only
  where the target type is known.
- **Name an associated type in the trait object,** as
  `dyn DynDispatchRenderer<App, Html, Output = String>`.
- **Combine the traits for several components.** Rust allows one trait beside the auto traits in a
  trait object (`E0225`). Write a trait `DynBlock<Context>` with
  `DynDispatchEncoder<Context>`, `DynDispatchSizer<Context>`, and `Send` as its supertraits, mark it
  with `#[blanket_trait]` from `cgp::core::macros`, and give each component an entry for
  `Box<dyn DynBlock<App>>`.
- **A bound on the value holds for the pointer too.** `Box` passes on many standard traits, such as
  `Debug`. For a trait of your own, write `impl<T: ?Sized + Named> Named for Box<T>` beside it. A
  supertrait such as `CanMeasure<Value>` needs an entry for the pointer as well. With
  `Value: Clone`, the trait object fails with `E0038`, so put the bound on the providers.
- **Let a crate register its own type.** A provider with
  `#[default_impl(Star in DefaultImpls1<EncoderComponent>)]` needs no entry in a context that loads
  these defaults in a [`for` loop](namespaces.md) beside the entry for the `Box`.
- **Do not import a type from the value,** as `#[use_type(HasUnit.Unit in Value)]`, which gives
  `E0425` on `Value` once a method names the type. Declare `type Unit;` on the component, which each
  provider sets.
- **Combine it with the other two.** A component may carry `#[derive_dispatch]` and `#[derive_dyn]`
  too. An enum can hold an `AnyValue` in one variant, and the entry for a value type can be a
  `UseDyn` field.
- **Do not box a provider's own value and pass it back.** The call finds the same provider until the
  stack overflows, and the compiler accepts it.

The macro rejects, with a message on the item, a marked receiver, a marked value taken by ownership,
a method without exactly one marker, methods that mark different type parameters, the dispatched
type elsewhere in a signature, and every item that a dyn-compatible trait cannot have, such as a
method with type parameters. A component that acts on its own context needs no attribute, since
`Box<dyn HasArea>` is valid as it is. `#[cgp_getter]` and `#[cgp_type]` reject the attribute.

An `async fn` needs the `async-trait` crate below `#[cgp_component]`, as for [a provider chosen at
runtime](#choosing-a-provider-at-runtime). Its default form also needs `Value: Sync` on the
component, beside a `Sync` context.

## Related constructs

Consult these references for the constructs used in wiring:

- [Components](components.md): Consumer and provider traits, markers, and generated impls.
- [Checking](checking.md): Verifying wiring and transitive dependencies, and
  [`#[check_providers]`](checking.md#checking-providers-directly-with-check_providers) for the
  providers a `UseDyn` field may hold.
- [Namespaces](namespaces.md): Shared tables and path-based dispatch.
- [Higher-order providers](higher-order-providers.md): `UseContext`, provider composition, and legacy `UseDelegate` dispatch.
- [Handlers](handlers.md): `UseDispatch` and `UseDynDispatch` on the handler traits, and the dispatch
  combinators.

## Further reference

The knowledge base provides complete definitions and expansions:

- [`delegate_components!`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/macros/delegate_components.md).
- [`DelegateComponent`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/traits/delegate_component.md).
- [`UseContext`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/use_context.md).
- [`#[derive_dyn]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/derive_dyn.md),
  [`UseDyn`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/use_dyn.md),
  and [`AsDyn`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/as_dyn.md),
  with the [configured notifier](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/examples/configured-notifier.md)
  example.
- [`#[derive_dispatch]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/derive_dispatch.md)
  and [`UseDispatch`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/use_dispatch.md).
- [`#[derive_dyn_dispatch]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/derive_dyn_dispatch.md)
  and [`UseDynDispatch`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/use_dyn_dispatch.md).
