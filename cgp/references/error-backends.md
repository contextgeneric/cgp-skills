# Error backends

The error backends are three opt-in crates that make one concrete type a context's abstract error:
`cgp-error-anyhow` for `anyhow::Error`, `cgp-error-eyre` for `eyre::Report`, and `cgp-error-std` for
`Box<dyn core::error::Error + Send + Sync>`. Each supplies a provider that sets the error type and
providers that raise errors into it and wrap detail onto it, and since `cgp` v0.9.0 an aggregate
provider that wires them to every error component in one entry. Load this reference when wiring a
backend, choosing a provider for a source type, or reading an error from backend wiring. The
components themselves are covered in [error handling](error-handling.md).

The crates are separate dependencies, not part of the `cgp` crate. Import the wiring keys from
`cgp::core::error` and the providers from the backend crate:

```rust
use cgp::core::error::{ErrorRaiserComponent, ErrorTypeProviderComponent, ErrorWrapperComponent};
use cgp::prelude::*;
use cgp_error_anyhow::{DisplayAnyhowError, RaiseAnyhowError, UseAnyhowError, UseAnyhowErrorType};
```

## The four providers each backend exports

Every backend exports one provider per role, and the roles are the same across the crates. Only
the concrete type and the library call that builds or extends it change:

| Role | anyhow | eyre | std |
|---|---|---|---|
| Since `cgp` v0.9.0, wire every error component (`@cgp.core.error`) | `UseAnyhowError` | `UseEyreError` | `UseBoxedStdError` |
| Set the error type (`ErrorTypeProviderComponent`) | `UseAnyhowErrorType` | `UseEyreErrorType` | `UseBoxedStdErrorType` |
| Raise a standard error intact; wrap a detail | `RaiseAnyhowError` | `RaiseEyreError` | `RaiseBoxedStdError` |
| Raise or wrap any `Debug` value as a message | `DebugAnyhowError` | `DebugEyreError` | `DebugBoxedStdError` |
| Raise or wrap any `Display` value as a message | `DisplayAnyhowError` | `DisplayEyreError` | `DisplayBoxedStdError` |

Before `cgp` v0.9.0, the type providers are named `UseAnyhowError`, `UseEyreError`, and
`UseBoxedStdError`, and there is no aggregate. Since `cgp` v0.9.0 those names denote the aggregates,
and a v0.8.0 wiring such as `ErrorTypeProviderComponent: UseAnyhowError` still resolves through the
aggregate's table.

The last three implement both `ErrorRaiser` and `ErrorWrapper`, so each can be wired to either
component. Since `cgp` v0.9.0, each also serves the two components with a context. Each of the
three pins the context's error to its crate's type through
`#[use_type(HasErrorType.{Error = ...})]`, so it works only on a context whose error is that type,
usually set by the same crate's type provider. Each crate re-exports its error type as `Error`, for
example `cgp_error_anyhow::Error`.

The raise providers keep the source error: `downcast_ref` still finds it, and it is the first link
of the error chain. The `Debug` and `Display` providers format the value into a new error and keep
only the message, which is how they accept values that are not standard errors at all, such as a
`String` or a `#[derive(Debug)]` struct.

Since `cgp` v0.9.0, the raise providers also raise and wrap the formatted message of
[`#[handle_error]`](error-handling.md#handle_error-and-its-magic-methods), `FormattedArguments`, as
an error holding the message's text, and wrap with that text. Each provider dispatches on the
source's kind through the kind traits in `cgp::core::base::traits`: `ErrorImplKind` for raising and
`DisplayImplKind` for wrapping. They give every standard error or `Display` type the kind
`IsImplemented` and the message type the kind `IsUnimplemented`, and a public per-kind trait such as
`IntoAnyhowError` converts each kind. The `Display…` providers reject the message, which does not
implement `Display`.

## Wiring a backend

Since `cgp` v0.9.0, a context in `DefaultNamespace` wires every error component to the backend's
aggregate in one entry. A `#[handle_error]` function then raises standard errors and formatted
messages, and wraps them, through the raise provider, with a receiver or without one:

```rust
pub struct App;

delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.error: UseAnyhowError,
    }
}
```

A context outside a namespace names the aggregate under each of the five keys instead, as
`ErrorTypeProviderComponent: UseAnyhowError`.

A context that routes source types one by one wires the type provider, then routes each source type
with `open`. This wiring raises a standard error intact, raises a `String` as a message, and wraps
any `'static` detail:

```rust
pub struct App;

delegate_components! {
    App {
        open ErrorRaiserComponent;

        ErrorTypeProviderComponent: UseAnyhowErrorType,
        @ErrorRaiserComponent.std::io::Error: RaiseAnyhowError,
        @ErrorRaiserComponent.String: DisplayAnyhowError,
        ErrorWrapperComponent: RaiseAnyhowError,
    }
}

check_components! {
    App {
        ErrorRaiserComponent: [std::io::Error, String],
        ErrorWrapperComponent: &'static str,
    }
}
```

With this wiring, `App::wrap_error(App::raise_error(std::io::Error::other("disk full")), "while saving")`
prints `while saving` with `{}` and `while saving: disk full` with `{:#}`. On `cgp` v0.8.0, write
`UseAnyhowError` for `UseAnyhowErrorType`. A context whose sources are all standard errors can use
one entry without `open`, `[ErrorRaiserComponent, ErrorWrapperComponent]: RaiseAnyhowError`, which
since `cgp` v0.9.0 also serves the formatted message of `#[handle_error]`. The same code works for
eyre or std by swapping the names.

Since `cgp` v0.9.0, a context that wires the components one by one and uses `#[handle_error]` with
a receiver also wires the components with a context. Each raiser and wrapper of a backend serves
them, by forwarding to the context's entry for the plain component, so a context names it under
both keys, or names the aggregate under those two keys and the type's key. An opened raiser looks
up every source type in the table, so such a context gives the message an entry of its own. Without
it, a call of a function that raises a message fails with `E0599`, naming the bounds its context
lacks:

```rust
@ErrorRaiserComponent.<'a> FormattedArguments<'a>: RaiseAnyhowError,
```

In `DefaultNamespace`, the error type stands at `@cgp.core.error`. Since `cgp` v0.9.0, the two
components that raise stand at `@cgp.core.error.raiser` and the two that wrap at
`@cgp.core.error.wrapper`, so one entry such as `@cgp.core.error.raiser: RaiseAnyhowError` wires
the calls with a receiver and those without one. A context that routes per type names the component
and the source type below the path. It leaves out an entry for the path itself and for
`@cgp.core.error`, which would overlap every path beneath it (`E0119`):

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.error.ErrorTypeProviderComponent: UseAnyhowErrorType,
        @cgp.core.error.raiser.ErrorRaiserComponent.std::io::Error: RaiseAnyhowError,
        @cgp.core.error.raiser.ErrorRaiserComponent.String: DisplayAnyhowError,
        @cgp.core.error.raiser.ErrorRaiserComponent.<'a> FormattedArguments<'a>: RaiseAnyhowError,
        @cgp.core.error.raiser.ErrorRaiserWithContextComponent: RaiseAnyhowError,
        @cgp.core.error.wrapper: RaiseAnyhowError,
    }
}
```

The entry for `ErrorRaiserWithContextComponent` forwards the calls with a receiver to the entries
above it. On `cgp` v0.8.0, the paths lack `.raiser` and `.wrapper`, as
`@cgp.core.error.ErrorRaiserComponent.String` and `@cgp.core.error.ErrorWrapperComponent`, and the
type provider is `UseAnyhowError`. Leave out the entries for the message and for the component with
a context, which v0.8.0 lacks.

## Routing each source type

Route each source or detail type to the provider that keeps the most information about it. The
table uses each crate's own provider names:

| Source or detail | Raise with | Wrap with |
|---|---|---|
| A standard error, such as `std::io::Error` or `ParseIntError` | `Raise…` | — |
| Since `cgp` v0.9.0, a message of `#[handle_error]`: `FormattedArguments` | `Raise…` | `Raise…` |
| `String`, `&'static str`, or another message | `Display…` | `Display…` or `Raise…` |
| A type with only `Debug` | `Debug…` | `Debug…` |
| A borrowed detail, such as `&'a str` | — | `Display…` or `Debug…` |
| The context's own error, raised again | the generic `RaiseFrom` or `ReturnError` | — |

Prefer `Display…` for a message, because `Debug…` quotes a string: raising `"bad input"` produces the
message `"bad input"` with the quotation marks. Neither `anyhow::Error`, `eyre::Report`, nor a boxed
`dyn Error` is itself a standard error, so re-raising the context's own error needs `RaiseFrom`,
which accepts it through the reflexive `From<T> for T`.

The raise providers require a standard error to be `StdError + Send + Sync + 'static`, and the
anyhow and eyre raise providers used as wrappers require a `Display` detail to be
`Display + Send + Sync + 'static`. The `'static` bound rejects a detail borrowed from a function
argument; wire the wrapper to `Display…` or `Debug…`, which copy the detail into a string.
`RaiseBoxedStdError`'s wrapper needs only `Detail: Display`.

## When a backend is not needed

The generic providers in `cgp-error-extra` already cover two of the four roles.
`UseType<anyhow::Error>`, or since `cgp` v0.9.0 the statement
[`type Error = anyhow::Error;`](abstract-types.md#binding-a-concrete-type-with-type), sets the
error type exactly as `UseAnyhowErrorType` does, and `RaiseFrom` raises a standard error exactly
as `RaiseAnyhowError` does. A context that only raises standard errors and never wraps them needs
no backend. A context whose errors form a closed set is often better served by its own error enum
with `UseType<AppError>` and `RaiseFrom`, which keeps every variant matchable.

A backend adds what the generic providers lack. Its wrappers attach a detail to the error, where the
generic `DiscardDetail` drops it and the generic `DebugError`/`DisplayError` forward it to
`CanWrapError<String>`. Its `Debug…`/`Display…` providers build the concrete error from a string
directly, so they can serve as the context's `String` provider.

## Per-crate behavior

The crates differ in a few facts that affect wiring and output:

- **`cgp-error-anyhow`** is `no_std` and builds anyhow without its `std` feature. `{:?}` prints the
  outermost message followed by a `Caused by:` list.
- **`cgp-error-eyre`** needs `std`, because eyre does. It enables eyre's `auto-install` feature, so
  eyre's default handler is installed on the first report; install `color-eyre` or another handler
  with `eyre::set_hook` before raising anything, since `set_hook` returns an error once a handler
  exists. It also enables `track-caller`, so a report's `Location:` section names the line that
  called `raise_error`: `raise_error` is `#[track_caller]` through every impl, and wrapping keeps
  the location. The default handler appends a backtrace to `{:?}` when `RUST_BACKTRACE` or
  `RUST_LIB_BACKTRACE` is set.
- **`cgp-error-std`** is `no_std` and needs only `alloc`. Its formatting raisers produce a
  `StringError`, and every wrapper produces a `WrapError`, which returns the wrapped error from
  `source()`. `WrapError` prints only its detail with `{}`, so a reporter that walks `source()`
  prints each message once, and prints the whole chain joined by `": "` with `{:#}` or `{:?}`.

## Diagnosing backend wiring

Most backend errors come from a source routed to a provider whose bounds it does not meet. List the
source types in a `check_components!` block and run `cargo cgp check`; each mistake below then fails
at the check entry:

- **A plain message through the raise provider.** `ErrorRaiserComponent: RaiseAnyhowError` checked
  for `String` fails with `E0277`, "the trait bound `String: Error` is not satisfied". Since `cgp`
  v0.9.0, `cargo cgp check` reports it as `[CGP-E001]`, "`String` has no error kind: it does not
  implement `core::error::Error`", with root cause `[CGP-E132]`: `String` lacks a kind, since it is
  not a standard error and nothing declares it `IsUnimplemented`. Its help replaces the bare key
  with `open ErrorRaiserComponent;` and an entry that formats `String` through `Display`. Route
  `String` to `DisplayAnyhowError`.
- **A raiser without its error type.** Wiring `RaiseAnyhowError` with no `ErrorTypeProviderComponent`
  entry fails with `[CGP-E001]`, whose root cause `[CGP-E113]` names the missing
  `ErrorTypeProviderComponent`. Add `UseAnyhowErrorType`, or wire the aggregate `UseAnyhowError`.
- **Two backends on one context.** `UseBoxedStdErrorType` with `RaiseAnyhowError` fails with `E0271`
  tagged `[CGP-E005]`: the abstract `Error` is `Box<dyn std::error::Error + Send + Sync>`, but
  `cgp_error_anyhow::Error`, the crate's re-export of `anyhow::Error`, is required. Use the raiser
  from the crate that sets the type.
- **A `String` routed back to itself.** `@ErrorRaiserComponent.String: DebugError`, using the generic
  `DebugError`, fails with `E0275` tagged `[CGP-E020]`, because `DebugError` for `String` needs
  `CanRaiseError<String>` again. Route `String` to a backend's `Display…` or `Debug…` provider.
- **A borrowed detail.** A provider that uses `for<'a> CanWrapError<&'a str>` on a context wired to
  `ErrorWrapperComponent: RaiseAnyhowError` fails with a plain `E0477`, "the type `&'a str` does not
  fulfill the required lifetime". Wire the wrapper to `DisplayAnyhowError`.

When a downstream project depends on a backend from crates.io, test it against a local change
through `[patch.crates-io]`, overriding `cgp` together with the backend. Patching the backend alone
leaves two copies of the CGP crates in the graph, and the wiring fails with `E0599` and a rustc note
about multiple versions of `cgp_error`.

## Related documentation

Consult the online knowledge base for each provider's exact bounds and output, the tests that pin
them, and the per-crate open issues:

- [The error backends project](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/projects/error/README.md)
- [Choosing a backend and routing errors](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/projects/error/guides/choosing-a-backend.md)
- [Debugging backend wiring](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/projects/error/guides/debugging.md)
