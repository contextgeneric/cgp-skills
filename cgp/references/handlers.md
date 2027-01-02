# Handlers

CGP handlers provide reusable computations selected through wiring. They differ in whether they are
synchronous or async, can fail, and consume or borrow their input. Producers supply values without
input, while runners execute tasks. This reference covers those components, function macros,
composition, dispatch, and `Send` bounds.

The examples use CGP v0.8.0 and assume `use cgp::prelude::*;` and `use cgp::extra::handler::*;`.
Each handler is an ordinary [component](components.md): a consumer trait for callers, a provider
trait for implementations, and a marker selected through [wiring](wiring.md). The prelude carries
only the macros `#[cgp_computer]`, `#[cgp_producer]`, and `#[cgp_auto_dispatch]`. Every handler
trait and marker, the promotion bundles, and the one-step combinators (`Promote`, `PromoteAsync`,
`PromoteRef`, `TryPromote`, `ReturnInput`, `ComposeHandlers`, `PipeHandlers`) come from
`cgp::extra::handler`, and the dispatch combinators, such as `MatchWithValueHandlers`, from
`cgp::extra::dispatch`. A provider written with `#[cgp_impl]` on `Computer` imports
`ComputerComponent` beside it, because the macro derives the key from the trait's path, or names
the trait by its path, as `impl<Code> cgp::extra::handler::Computer<Code, u64>`; see
[components](components.md#importing-the-component-key). A concrete context that
delegates a handler also implements its provider trait, so calling `App::compute(&app, …)` by bare
name is ambiguous (`E0034`) when the consumer trait and that provider trait are both in scope; use
method syntax or name the consumer trait.

## The shared shape and the axes

A handler maps a context, `Code` tag, and input to an output type selected by its provider. `Code`
is carried as `PhantomData<Code>` and lets one context select different handlers for different tags.
`Output` is an associated type, so callers do not fix it as a generic parameter.

Choose the simplest handler form that expresses the computation, then use promotion combinators when
a caller needs a more general form. The family distinguishes synchronous from async execution,
infallible from fallible results, and owned from borrowed inputs. Async forms return futures,
fallible forms return `Result<Output, Error>` using [`HasErrorType`](abstract-types.md), and `*Ref`
forms take `&Input`. Promotion can adapt simpler behavior to these interfaces without requiring the
original provider to implement them all.

The main families cover different computation requirements. `Computer` is synchronous and
infallible; `TryComputer` adds failure; and `Handler` combines async execution with failure.
`AsyncComputer` and borrowed variants cover the corresponding intermediate forms. `Producer` takes
only a context and tag, while `CanRun` and `CanSendRun` execute named tasks.

## The computation components

Start with `CanCompute` for synchronous, infallible computation. Its method consumes the input and
returns the provider’s chosen `Output`:

```rust
#[cgp_component(Computer)]
#[derive_delegate(UseDelegate<Code>)]
#[derive_delegate(UseInputDelegate<Input>)]
pub trait CanCompute<Code, Input> {
    type Output;
    fn compute(&self, _code: PhantomData<Code>, input: Input) -> Self::Output;
}
```

The generated provider trait is `Computer<Context, Code, Input>`, with marker `ComputerComponent`.
A context dispatches it by `Code`, by `Input`, or by both with the `open` statement, whose path keys
take one segment per parameter; see [wiring](wiring.md#dispatching-on-a-later-parameter). The
`#[derive_delegate]` attributes keep the legacy `UseDelegate` and `UseInputDelegate` tables working
for existing code.

`AsyncComputer`/`CanComputeAsync` declares `async fn compute_async` under `#[async_trait]`.
`ComputerRef` and `AsyncComputerRef` borrow `&Input`. Since `cgp` v0.9.0, the input of every
borrowed member may be unsized, such as `str` or a slice; on v0.8.0, use the owned member with
`&str` as its input. These infallible components do not require `HasErrorType`.

`CanTryCompute` supports synchronous computation that may fail. It requires `HasErrorType`, allowing
providers to return the context’s abstract error without selecting an error backend:

```rust
#[cgp_component(TryComputer)]
#[derive_delegate(UseDelegate<Code>)]
#[derive_delegate(UseInputDelegate<Input>)]
#[use_type(HasErrorType.Error)]
pub trait CanTryCompute<Code, Input> {
    type Output;
    fn try_compute(&self, _code: PhantomData<Code>, input: Input)
        -> Result<Self::Output, Error>;
}
```

A `TryComputer` provider carries a `Context: HasErrorType` bound and typically converts a concrete source error into the abstract one with [`CanRaiseError`](error-handling.md). `TryComputerRef` is the by-reference sibling.

`CanHandle` supports async computation that may fail. Generic pipeline code can use this bound for
providers promoted from `Computer`, `AsyncComputer`, or `TryComputer`:

```rust
#[async_trait]
#[cgp_component(Handler)]
#[derive_delegate(UseDelegate<Code>)]
#[derive_delegate(UseInputDelegate<Input>)]
#[use_type(HasErrorType.Error)]
pub trait CanHandle<Code, Input> {
    type Output;
    async fn handle(&self, _tag: PhantomData<Code>, input: Input)
        -> Result<Self::Output, Error>;
}
```

A function bounded by `Context: CanHandle<Code, Input>` accepts any wired computation regardless of which traits the underlying provider depends on. `HandlerRef` borrows the input.

`CanProduce` creates a value without input. It takes a context and `Code` tag, supports tag-based
delegation, and does not require `HasErrorType`:

```rust
#[cgp_component(Producer)]
#[derive_delegate(UseDelegate<Code>)]
pub trait CanProduce<Code> {
    type Output;
    fn produce(&self, _code: PhantomData<Code>) -> Self::Output;
}
```

Use a producer for pipeline inputs such as constants or context-derived defaults. Promotion adapts
it to input-taking handlers by ignoring their input.

Handler providers use the ordinary provider structure. For example, built-in `UseField<Tag>`
implements `Computer` and `AsyncComputer`, and no other member, by forwarding computation to the
value in the context’s tagged field. The combinators below compose and adapt these providers.

A provider of a borrowed member cannot return a borrow of its input, since one `Output` serves every
lifetime. Use the owned member over a reference there, as `Computer<Context, Code, &'a String>` with
`Output = &'a str`.

## Task runners

Use runners for tasks that return `Result<(), Error>` rather than transforming input. `CanRun<Code>`
is the async interface, and `CanSendRun<Code>` exposes a `Send` future for spawning:

```rust
#[cgp_component(Runner)]
#[async_trait]
#[derive_delegate(UseDelegate<Code>)]
#[use_type(HasErrorType.Error)]
pub trait CanRun<Code> {
    async fn run(&self, _code: PhantomData<Code>) -> Result<(), Error>;
}

#[cgp_component(SendRunner)]
#[derive_delegate(UseDelegate<Code>)]
#[use_type(HasErrorType.Error)]
pub trait CanSendRun<Code> {
    fn send_run(&self, _code: PhantomData<Code>)
        -> impl Future<Output = Result<(), Error>> + Send;
}
```

A context can select task providers by `Code`. With `open RunnerComponent;` and an entry such as
`@RunnerComponent.ActionA: RunA` for each task, `app.run(PhantomData::<ActionA>)` and
`app.run(PhantomData::<ActionB>)` select different providers. A runner uses `HasRuntime` for
runtime access. See [recovering `Send` bounds](#recovering-send-bounds) for the `CanSendRun`
pattern.

Since `cgp` v0.9.0, both runners have paths under `@cgp.extra.run` in `DefaultNamespace`, and
`RuntimeTypeProviderComponent` and `RuntimeGetterComponent` under `@cgp.extra.runtime`. A context
that joins the namespace wires them there, as `@cgp.extra.run.RunnerComponent.ActionA: RunA`, and
fails with `E0119` on a bare key and on an impl of `CanSendRun` for the context itself. Write that
proxy as a provider for the concrete context, with the header `impl SendRunner<ActionA> for App`
under `#[cgp_impl(new SendA)]`, and wire it at `@cgp.extra.run.SendRunnerComponent.ActionA`. On
v0.8.0, the four have no path, and such a context uses the bare keys.

## The runtime

CGP keeps runtime access abstract so code can use a production executor, a test mock, or another
runtime selected by its context. `HasRuntimeType` defines the associated `Runtime` type, chosen
through [abstract-type wiring](abstract-types.md). `HasRuntime` requires that type and exposes
`fn runtime(&self) -> &Self::Runtime`.

Require `HasRuntimeType` when code only needs to name the runtime’s types. Require `HasRuntime` when
it needs the runtime value to perform operations such as spawning, sleeping, opening sockets, or
reading the clock.

## Defining handlers from functions

`#[cgp_computer]` generates a computation provider from a function and uses promotion to support the
other handler forms. This function becomes the `Add` provider:

```rust
#[cgp_computer]
fn add(a: u64, b: u64) -> u64 {
    a + b
}
```

The provider name defaults to the function’s PascalCase name, with a raw identifier's `r#` dropped
(`r#type` names `Type`). Override it with an argument such as `#[cgp_computer(MyAdder)]`.
Parameters become one input tuple, and the return type becomes `Output`. `impl Trait` cannot appear
in either, since a provider impl cannot name it; declare a generic parameter instead. The provider
is always `pub`, so each type in the output, the error of a `Result` included, has to be `pub` too
(`E0446`).

The macro preserves the function and generates a base provider impl that destructures the input
tuple. It also generates a delegation table that selects promotion providers for the remaining
handler components:

```rust
#[cgp_new_provider]
impl<__Context__, __Code__> Computer<__Context__, __Code__, (u64, u64)> for Add {
    type Output = u64;
    fn compute(_context: &__Context__, _code: PhantomData<__Code__>,
        (arg_0, arg_1): (u64, u64)) -> Self::Output {
        add(arg_0, arg_1)
    }
}
// delegate_components! routes the rest of the family to PromoteComputer<Self>
```

That is the input the macro builds for `#[cgp_new_provider]` and `delegate_components!`. It lowers
the input itself rather than emitting those attributes, so its output names every CGP item by full
path and compiles without `cgp::prelude::*` in scope.

The function signature determines the base provider and promotion bundle. A synchronous function
uses `Computer`; an async function uses `AsyncComputer`. A `Result` return remains the base
provider’s `Output`, while its promotion bundle exposes success and failure through fallible
components.

The signature selects these generated forms:

| Function signature | Base provider | Promotion bundle |
| --- | --- | --- |
| Synchronous, plain return | `Computer` | `PromoteComputer` |
| Synchronous, `Result` return | `Computer` with `Result` output | `PromoteTryComputer` |
| Async, plain return | `AsyncComputer` | `PromoteAsyncComputer` |
| Async, `Result` return | `AsyncComputer` with `Result` output | `PromoteHandler` |

The `Result` check reads the tokens: only a return type written `Result<T, E>` selects a fallible
bundle. `core::result::Result<T, E>`, `io::Result<T>`, `anyhow::Result<T>`, an alias of another
name, and a `Result` in parentheses are plain values, so `try_compute` and `handle` return their
error as a success, `Ok(Err(…))`. Any other form that starts with `Result`, such as a one-argument
alias `Result<T>` or `Result<T, E,>`, is rejected with an error asking for `Result<T, E>`. Write
the full type in a fallible computer's signature, as `Result<(), std::io::Error>`. The fallible
bundles pass the `Err` through unconverted, so `E` must be the context's `HasErrorType::Error`, or
the fallible members fail with `E0271`.

Generic parameters and `where` bounds are preserved on the provider impl. The members that a
provider answers follow from its function. `Add` serves `compute`, `try_compute`, `compute_async`,
and `handle`, and an `async` function only the async ones. The `*Ref` components need a function
with one parameter that it takes by reference, as `&Value`, `&str`, or `&[T]`, and an output that
does not borrow from it. A parameter `value: T` works too when `&T` meets the bounds of `T`, as
for `Display`, and the output does not name `T`.

Write the lifetime of a returned borrow, as `fn first<'a>(text: &'a str) -> &'a str`, since the
macro does not fill in one that the signature leaves out. Name the provider in the attribute when
the function's name gives that of a type, as `#[cgp_computer(MakeCircle)]` on
`fn circle(…) -> Circle` (`E0428`).

`#[cgp_producer]` generates a `Producer` from a function without arguments and uses
`PromoteProducer` to support the other handler forms:

```rust
#[cgp_producer]
fn magic_number() -> u64 {
    42
}
```

Producer functions must be synchronous and have neither parameters, generics, nor an `impl Trait`
return type. The generated `MagicNumber` provider returns `42` through `produce` and the promoted
computation interfaces. `PromoteProducer` ignores the supplied input for `compute`, `try_compute`,
`handle`, and their borrowed forms. Since `cgp` v0.9.0, a return type written `Result<T, E>`
selects `PromoteTryProducer`, so `try_compute` and `handle` fail with the `Err`, under the same
rules as for a computer. On v0.8.0, they give it as a success, `Ok(Err(…))`, so write such a
producer as a `#[cgp_computer]` function without parameters.

## Composing and promoting with handler combinators

Handler combinators compose and adapt providers. They are zero-sized providers from `cgp-handler`,
with inner provider types carried in `PhantomData`.

`ComposeHandlers<ProviderA, ProviderB>` runs `ProviderA`, then passes its output to `ProviderB`.
Each stage must support the requested handler form. Fallible forms stop on an error with `?`, and
async forms await each step.

`PipeHandlers<Providers>` extends composition to a `Product!` list. It constructs a right-nested
composition, so `PipeHandlers<Product![A, B, C]>` becomes
`ComposeHandlers<A, ComposeHandlers<B, C>>` and executes `A`, then `B`, then `C`:

```rust
delegate_components! {
    MyContext {
        ComputerComponent:
            PipeHandlers<Product![
                Multiply<Symbol!("foo")>,
                Add<Symbol!("bar")>,
                Multiply<Symbol!("baz")>,
            ]>,
    }
}
// input 5 over foo=2, bar=3, baz=4 -> ((5 * 2) + 3) * 4
```

A pipeline of two or more stages serves no `*Ref` component. Wire
`ComputerRefComponent: PromoteRef<PipeHandlers<…>>`, with a first stage that takes a borrow. A
`#[cgp_producer]` provider can be the first stage, and one written by hand goes in as
`Promote<P>`.

`ReturnInput` returns its input unchanged, ignoring the context and tag. Fallible forms wrap the
input in `Ok`. Use it as a placeholder stage that preserves the result of surrounding computations.

Promotion combinators adapt an inner provider to another handler interface. `Promote<Provider>`
handles conversions such as producer to computer, computer to fallible computer, and async computer
to handler. It supplies the missing behavior by ignoring input or wrapping successful output in
`Ok`.

`PromoteAsync<Provider>` adapts synchronous execution to an async interface. `PromoteRef<Provider>`
adapts value and reference interfaces through dereferencing or reborrowing. Since `cgp` v0.9.0, it
also lets a provider that borrows a `str` take a `String`. `TryPromote<Provider>` converts between
a `Result`-valued `Computer` and `TryComputer` in either direction, and likewise between a
`Result`-valued `AsyncComputer` and `Handler`.

Prefer promotion bundles when wiring several related interfaces. `PromoteComputer`,
`PromoteTryComputer`, `PromoteProducer`, `PromoteAsyncComputer`, `PromoteHandler`, and, since
`cgp` v0.9.0, `PromoteTryProducer` are delegation tables that select the appropriate adapters for
a base provider. The function macros use these bundles automatically, passing `Self`. Since `cgp`
v0.9.0, a bundle needs only the member that it starts from, so a context lifts a hand-written
`Computer` with `HandlerComponent: PromoteComputer<MyComputer>`. On v0.8.0, a bundle expects a
provider that is wired to that same bundle, because some entries start from another member:
`HandlerComponent` is `PromoteAsync<P>`, which needs `P: TryComputer`. There, chain the
single-step adapters, which works on both versions: `PromoteAsync<Promote<MyComputer>>` for a
`Handler` from a `Computer`, or `PromoteAsync<TryPromote<MyCheckedComputer>>` from a `Computer`
returning `Result`. The `*Ref` entries also need a base that accepts a borrow as its input; a base
over an owned `u64` answers none of them.

## Dispatching over extensible data

Dispatch combinators select handlers from an [extensible-data](extensible-data.md) type’s fields or
variants. Enum dispatch runs the handler for the current variant, while record dispatch builds
fields through their providers. The same generic dispatcher can therefore work with several data
types.

Use `#[cgp_auto_dispatch]` to extend a trait’s payload implementations to extensible enums
containing those payloads. The macro generates a blanket impl that forwards each variant to its
payload’s impl:

```rust
#[cgp_auto_dispatch]
pub trait HasArea {
    fn area(&self) -> f64;
}
// with impls for Circle and Rectangle, and a #[derive(CgpData)] enum Shape,
// HasArea is now implemented for Shape too:
let shape = Shape::Rectangle(Rectangle { width: 2.0, height: 2.0 });
assert_eq!(shape.area(), 4.0);
```

In every release, the receiver must be `self`, `&self`, or `&mut self`, and the attribute takes no
arguments. Elided lifetimes in a method follow Rust's elision rules. The enum must also implement
each supertrait, for instance by dispatching it too. An impl of the trait for a foreign payload
type, or for the `Nil` of a fieldless variant, conflicts with the blanket impl (`E0119`). Such an
enum dispatches through the combinators, or since `cgp` v0.9.0 through `#[derive_dispatch]`.

A payload without the trait is an error where the enum is used. On stable Rust, a method call on
the enum gives an `E0599`, and since `cgp` v0.9.0, a call by path or a bound gives an `E0277` that
names `Rectangle: HasFields`. Implement the trait for the payload, and do not derive `HasFields`
for it.

Since `cgp` v0.9.0, the macro generates its dispatch through the walk that `#[derive_dispatch]`
uses: a hidden trait per method, `__CgpDispatchWalk__{Trait}__{method}`, over the enum's variant
list, and a blanket impl that bounds the enum by `HasFields` and the extractor trait of each
receiver. The macro comes from `cgp::prelude` and `cgp_core`'s prelude; `cgp_extra`'s prelude no
longer exports it. It does not generate computers, and it accepts these shapes:

- **Method generics:** a method may take type and const parameters.
- **Associated types:** a trait may declare them, without parameters or a `where` clause, and every
  payload must give each the same type. An associated const is rejected.
- **Shared method names:** two dispatch traits in one module may share a method name.

In a method, `Self` may appear only in the receiver, in the trait's own associated types, and in
`where Self: Sized`. The macro rejects any other use, as `other: &Self` or `-> Self`, with a
message. It also rejects a supertrait's type projected on `Self`, as `Self::Error`, a method
without a receiver, and a trait without methods.

Two shapes have no message of their own and fail in the generated code. A method that returns
`impl Trait`, other than `impl Future<Output = T>`, gives `E0308`, so return a boxed value. A
supertrait that names the trait's own associated type, as `Into<<Self as Tr>::Out>`, overflows with
`E0275`, so require it where the trait is used.

These failures and limits hold since `cgp` v0.9.0:

- **An impl on the enum itself:** it conflicts with the blanket impl only when every payload
  implements the trait.
- **A hidden lifetime:** a return type that hides its lifetime, as `Cow<str>`, fails with `E0106`,
  so write `Cow<'_, str>`. The same type in an argument compiles.
- **A borrowing enum:** an enum such as `Borrowing<'x>` or `Event<&'x str>` dispatches through
  `&self` or `&mut self` with an elided or a method lifetime only as `'static`. A receiver borrowed
  for a lifetime parameter of the trait, as `&'a self` in `CanPrefix<'a>`, takes the enum's own
  lifetime.
- **Lifetimes and futures:** a bound on the receiver's lifetime in a method's parameter list, and
  a returned `impl Future<Output = T> + Send`, fail as they do under
  [`#[derive_dispatch]`](wiring.md#dispatching-an-enum-on-its-variants). The future of an async
  method that returns a borrow of its payload, as `async fn label(&self) -> &str`, is not provably
  `Send`, so return an owned value to spawn it. On v0.8.0, that future is `Send`.

On v0.8.0, each method generates a per-variant computer named `Compute` plus the method name, from
a private helper function named `__compute_` plus the method name plus `__`. The enum impl uses
`MatchWithValueHandlersRef` for `&self`, `MatchWithValueHandlersMut` for `&mut self`, and
`MatchWithValueHandlers` for `self`, with the `MatchFirstWith…` forms when the method takes extra
arguments; an async method keeps the same matcher and bounds it as an `AsyncComputer`. These shapes
fail on v0.8.0:

- **Shared method names:** two dispatch traits in one module must not share a method name, because
  their generated helpers and computers collide, which `cargo-cgp` v0.1.0 reports as one
  `[CGP-E061]`.
- **Hidden lifetimes:** a lifetime hidden in a path, as in `Cow<str>`, must be written out as
  `Cow<'_, str>` so the macro can name it.
- **Method generics:** a method's type and const parameters are rejected, because the generated
  impl would need a quantified bound Rust cannot express. Use dispatch combinators directly for
  those methods.
- **Associated types:** the macro accepts only methods in the trait.

Since `cgp` v0.9.0, `#[derive_dispatch]` with `#[dispatch]` on the receiver serves the same
dispatch for a `#[cgp_component]` trait, as [wiring](wiring.md#dispatching-an-enum-on-its-variants)
describes. It also serves foreign and `Nil` payloads and dispatch that a context wires.

Since `cgp` v0.9.0, wire an enum to `UseDispatch`, as shown below, and take a matcher only for
what it leaves out:

- **Arguments beside the enum:** `MatchFirstWithValueHandlers`, for a handler whose input is a pair
  such as `(Shape, f64)`.
- **A borrow as the input of `CanCompute`:** `MatchWithValueHandlersRef` for `&Shape`, and
  `MatchWithValueHandlersMut` for `&mut Shape`. `CanComputeRef` takes `UseDispatch`. An enum that
  borrows, such as `Token<'a>`, needs this form, since `CanComputeRef` serves it only as
  `'static`.
- **The variant's name:** `MatchWithFieldHandlers`, such as to tell variants without fields apart.
- **A handler per variant:** `MatchWithHandlers` with a list, when two variants hold the same
  payload type, since `UseDispatch` chooses by that type.
- **A group of variants:** `DowncastAndHandle` in such a list.

On v0.8.0, which lacks `UseDispatch`, wire a matcher.

`MatchWithHandlers<Handlers>` converts an enum input to an extractor and runs the supplied
per-variant adapters. It also has borrowed, mutable, and `MatchFirstWith…` forms.
`ExtractFieldAndHandle<Tag, Provider>` tries one variant, `HandleFieldValue` removes the `Field`
wrapper before invoking a computer, and `DowncastAndHandle<Inner, Provider>` hands a group of
variants to a provider as the smaller enum `Inner`. The last one serves `MatchWithHandlers` alone,
since a borrowed extractor holds references where `Inner` holds the payloads.

Matching stops at the first successful extraction. Each miss excludes a variant from the remainder,
and an uninhabited final remainder proves exhaustiveness without a wildcard: a list that misses a
variant fails on `__PartialShape<IsVoid, IsPresent>: FinalizeExtract`.
`MatchWithValueHandlers<Provider>` builds the adapter list automatically from the enum’s field list,
and `MatchWithFieldHandlers<Provider>` does the same but passes each payload as a
`Field<Tag, Value>`, whose tag names the variant. Both apply to enums only, not structs.

The matchers implement only `Computer` and `AsyncComputer`. To fill a fallible slot, lift the
matcher: `TryComputerComponent: Promote<M>` and `HandlerComponent: PromoteAsync<Promote<M>>`, or
`TryPromote<M>` when the per-variant handlers return `Result`.

Dispatch by input type with `open` and a two-segment path key. The `open` redirect appends both
`Code` and `Input` to the lookup path, and a per-key generic `<Code> Code` first segment matches
every code, so these entries assign payload computations and an enum matcher by input alone:

```rust
delegate_components! {
    App {
        open ComputerComponent;

        @ComputerComponent.<Code> Code.[Circle, Rectangle]: ComputeArea,
        @ComputerComponent.<Code> Code.Shape: MatchWithValueHandlers,
    }
}
```

The table sends `Circle` and `Rectangle` to `ComputeArea`, while `Shape` uses the matcher, which
routes each payload back through the context's own wiring. `ComputeArea` is a `Computer` provider
for the payloads, such as one that `#[cgp_computer]` writes from a function calling
`HasArea::area`. On v0.8.0, `#[cgp_auto_dispatch]` on `HasArea` also generates a provider of that
name; since `cgp` v0.9.0, it does not. A bracketed segment lets several inputs share one
provider. See [wiring](wiring.md#dispatching-on-a-later-parameter) for the key
forms and the one overlap rule.

Since `cgp` v0.9.0, every handler trait with an input carries
[`#[derive_dispatch]`](wiring.md#dispatching-an-enum-on-its-variants) with `#[dispatch] input`:
`CanCompute`, `CanComputeRef`, `CanTryCompute`, `CanTryComputeRef`, `CanComputeAsync`,
`CanComputeAsyncRef`, `CanHandle`, and `CanHandleRef`. `UseDispatch`, from `cgp::core::component`,
then serves an enum input in the matcher's place:

```rust
delegate_components! {
    App {
        open ComputerComponent;

        @ComputerComponent.<Code> Code.[Circle, Rectangle]: ComputeArea,
        @ComputerComponent.<Code> Code.Shape: UseDispatch,
    }
}
```

`app.compute(code, shape)` then returns what the call with the variant's payload returns. The code
passes through unchanged, and every variant's provider must give the same `Output`. Unlike the
matchers, `UseDispatch` also serves the fallible members, `TryComputer` and `Handler`, without
promotion. `CanProduce` takes no input and does not carry the attribute. For a concrete context and
an owned or a borrowed input, the dispatched future of an async member is `Send` when each variant's
is.

Since `cgp` v0.9.0, `CanComputeRef` and `CanTryComputeRef` also carry
[`#[derive_dyn_dispatch]`](wiring.md#trait-objects-as-values), so inputs of several types can share
one `Box`. The trait object names the code and the output:

```rust
use cgp::core::component::UseDynDispatch;
use cgp::extra::handler::{ComputerRefComponent, DynDispatchComputerRef};

pub type AnyShow = Box<dyn DynDispatchComputerRef<App, Show, Output = String>>;

delegate_components! {
    App {
        open ComputerRefComponent;

        @ComputerRefComponent.Show.u64: ShowNumber,
        @ComputerRefComponent.Show.String: ShowText,
        @ComputerRefComponent.Show.AnyShow: UseDynDispatch,
    }
}
```

`DynDispatchTryComputerRef` serves `CanTryComputeRef` in the same way. The other handler traits take
their input by value or are async under CGP's `#[async_trait]`, which the attribute does not
support.

**Legacy form (read but don't write):** older code wires the same dispatch through a nested
`UseInputDelegate` table. It still works, since the handler components keep
`#[derive_delegate(UseInputDelegate<Input>)]`:

```rust
ComputerComponent:
    UseInputDelegate<new AreaComputers {
        [Circle, Rectangle]: ComputeArea,
        [Shape]: MatchWithValueHandlers,
    }>,
```

`BuildWithHandlers<Output, Handlers>` constructs a record by passing an empty builder through field
adapters, then finalizing it. `BuildAndSetField<Tag, Provider>` computes one field, and
`BuildAndMerge<Provider>` merges a source record’s fields. Each step's provider receives a reference
to the partial record, which implements `HasField` for the fields already set, so a later step can
read an earlier one's field; order the list accordingly. Finalization requires every field to be
present, so an omitted field handler causes a compile error.
`BuildAndMergeOutputs<Output, Providers>` takes a list of providers that each build a sub-record and
wraps each in `BuildAndMerge`, the form the extensible builder pattern uses. The builders implement
`Computer`, `TryComputer`, and `Handler`, and ignore their input, so call them with `()`.

## Composing through a monad

Use monadic handlers when a step’s result determines whether a pipeline continues. The monad selects
which branch passes a value to the next step and which returns immediately. For `TryComputer` and
`Handler`, plain `PipeHandlers` already stops at the context's first error, so a pipeline that only
has to do that needs no monad. `PipeMonadic<M, Providers>` combines a monad marker with a `Product!`
list to form a computation provider:

```rust
use cgp::extra::monad::monadic::and_then::AndThenMonadic;
use cgp::extra::monad::providers::PipeMonadic;

PipeMonadic::<AndThenMonadic, Product![Increment, Increment, Increment]>::compute(
    &context, code, 253,
)
// 253 -> Ok(254) -> Ok(255) -> Err("overflow"); the third overflow becomes the output
// On v0.8.0, the marker is `ErrMonadic`, from `cgp::extra::monad::monadic::err`.
```

Choose the monad marker according to the branch that should stop the pipeline. Since `cgp` v0.9.0,
the `Result` markers are named after the `Result` combinator their pipeline matches:

| Marker since `cgp` v0.9.0 | On v0.8.0 | Continues on | Stops on |
| --- | --- | --- | --- |
| `IdentMonadic` | `IdentMonadic` | every value | never |
| `AndThenMonadic` | `ErrMonadic` | `Ok(value)` | the first `Err`, without converting it |
| `OrElseMonadic` | `OkMonadic` | `Err(value)` | `Ok`, for retry-until-success and variant matching |

`PipeMonadic<AndThenMonadic, Product![A, B, C]>` computes `a.and_then(b).and_then(c)`, and
`IdentMonadic` matches ordinary `PipeHandlers`. The markers and steps come from
`cgp::extra::monad::monadic::{ident, and_then, or_else}`, and `PipeMonadic` from
`cgp::extra::monad::providers`. On v0.8.0, the modules are `ident`, `err`, and `ok`. The old
names have no alias, so code on v0.9.0 uses the new ones.

`OrElseMonadicTrans<M>` and `AndThenMonadicTrans<M>` combine result branching with a base monad. On
v0.8.0, they are `OkMonadicTrans<M>` and `ErrMonadicTrans<M>`. The base `M` handles the outer
`Result`. So `OrElseMonadicTrans<AndThenMonadic>` over `Result<Result<T, E>, F>` goes on with the
`E` of an `Ok(Err(_))`, and stops at every other value.

`AndThen<M, Cont>` and `OrElse<M, Cont>` supply the individual steps that `PipeMonadic` composes.
On v0.8.0, they are `BindErr` and `BindOk`. They can also appear directly in a `PipeHandlers` list.
`AndThen` runs `Cont` on an `Ok` value and stops on `Err`. `OrElse` does the reverse:

```rust
PipeHandlers::<Product![Increment, AndThen<IdentMonadic, Increment>]>::compute(&context, code, 1)
// Ok(3)
```

The same marker means another pipeline for the fallible members, since the context's error always
stops them and the marker branches on a `Result` inside the success. Choose the pipeline by the
goal, where `L` is the list of steps and the names are those since `cgp` v0.9.0:

| Goal | `Computer`, `AsyncComputer` | `TryComputer`, `Handler` |
| --- | --- | --- |
| stop at the first error | `PipeMonadic<AndThenMonadic, L>` | `PipeHandlers<L>` |
| go on after an error, until a step succeeds | `PipeMonadic<OrElseMonadic, L>` | `TryPromote<PipeMonadic<OrElseMonadic, L>>`, and `PromoteAsync` around it for `Handler` |
| branch on a `Result` inside the success | `AndThenMonadicTrans<AndThenMonadic>` or `OrElseMonadicTrans<AndThenMonadic>` as the marker | `AndThenMonadic` or `OrElseMonadic` as the marker |

Moving `PipeMonadic<AndThenMonadic, L>` from `ComputerComponent` to `HandlerComponent` therefore
fails with `E0277` on a `ComposeHandlers<TryPromote<…>, …>` when the steps return
`Result<T, Error>`.

A monad of your own is a marker with an impl of `MonadicBind<Cont>`, whose associated type `Bound`
is a step that you write as a `Computer`. That serves a pipeline for `Computer`. Since `cgp` v0.9.0,
implement `MonadLayer<Output>`, with the value that goes on and `lift`, to stack a `Result` monad
inside it. The fallible members need `MonadicTrans<M>`, with `Stacked`, and a step that takes the
layer around it as a parameter, as `AndThen<M, Cont>` does. On v0.8.0, `ContainsValue` and
`LiftValue` stand in place of `MonadLayer`, and the two associated types are `Provider` and `M`.

## Recovering `Send` bounds

An async trait method does not promise callers a `Send` future, and CGP's `#[async_trait]` adds
neither a box nor a `Send` bound. An executor that moves suspended tasks between threads needs that
guarantee when spawning.

Return Type Notation would express the required bound as `handle(..): Send`. The stable Rust version
covered by this skill does not support that notation, so a separate trait must state the stronger
return type.

Declare a companion trait whose method explicitly returns `impl Future + Send`:

```rust
pub trait CanHandleApiSend<Api>:
    CanHandleApi<Api, Request: Send, Response: Send> + Send + Sync
{
    fn handle_api_send(&self, _api: PhantomData<Api>, request: Self::Request)
        -> impl Future<Output = Result<Self::Response, Self::Error>> + Send;
}
```

The companion is an ordinary trait that adds a stronger future bound without changing wiring.
Implement it for each concrete context and API pair. A generic blanket impl cannot prove that the
opaque future returned by `handle_api` is `Send`, even when wrapped in an async block.

For a concrete pair, wiring resolves to a concrete future whose auto-traits the compiler can check.
This impl forwards the call and compiles only when that future is `Send`:

```rust
impl CanHandleApiSend<TransferApi> for MockApp {
    async fn handle_api_send(&self, api: PhantomData<TransferApi>, request: Self::Request)
        -> Result<Self::Response, Self::Error> {
        self.handle_api(api, request).await
    }
}
```

Each concrete forwarding impl proves `Send` for one context and API pair. This requires more impls
than a generic return-type bound would, but keeps the stronger requirement out of the abstract
interface. The built-in `CanSendRun` runner uses the same pattern through a `SendRunner` proxy on
the concrete context, allowing a spawning provider to clone the context into a `Send` future.

## Further reference

These online references describe the constructs:

- [concepts/handlers.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/concepts/handlers.md)
- [concepts/dispatching.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/concepts/dispatching.md)
- [concepts/monadic-handlers.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/concepts/monadic-handlers.md)
- [concepts/send-bounds.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/concepts/send-bounds.md)
- [components/computer.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/components/computer.md)
- [components/try_computer.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/components/try_computer.md)
- [components/handler.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/components/handler.md)
- [components/producer.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/components/producer.md)
- [components/runner.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/components/runner.md)
- [macros/cgp_computer.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/macros/cgp_computer.md)
- [macros/cgp_producer.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/macros/cgp_producer.md)
- [macros/cgp_auto_dispatch.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/macros/cgp_auto_dispatch.md)
- [providers/handler_combinators.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/handler_combinators.md)
- [providers/dispatch_combinators.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/dispatch_combinators.md)
- [providers/monad_providers.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/monad_providers.md)
- [providers/use_dispatch.md](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/use_dispatch.md)
