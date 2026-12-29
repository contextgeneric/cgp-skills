# Logging backends

Since `cgp` v0.9.0, three crates in the `cgp-crates` repository send a context's log calls to a
Rust logging library: `cgp-log-tracing` to `tracing`, `cgp-log-log` to the `log` crate, and
`cgp-log-slog` to `slog`. Each exports one provider that a context wires as its log filter and both
of its loggers, and an aggregate provider that wires it and the common fields at `@cgp.core.log` in
one entry. Load this reference when wiring a backend, choosing between them, or reading a
backend's filtering behavior. The components and the magic macros are covered in
[logging](logging.md).

The crates are separate dependencies, not part of the `cgp` crate. Import the providers from the
backend crate. When a form names a wiring key or `NoCommonLogFields`, import it from
`cgp::core::log`:

```rust
use cgp::core::log::{
    CommonLogFieldsGetterComponent, LogFilterComponent, LoggerComponent, LoggerWithContextComponent,
    NoCommonLogFields,
};
use cgp::prelude::*;
use cgp_log_tracing::{LogToTracing, LogToTracingComponents};
```

## The provider each backend exports

Every backend's provider implements `LogFilter`, and `Logger` and `LoggerWithContext` for
`LogEvent`, at every level through a public level trait of its own:

| Crate | Provider | Aggregate provider | Level trait | Filter checks | Logs to |
|---|---|---|---|---|---|
| `cgp-log-tracing` | `LogToTracing` | `LogToTracingComponents` | `AsTracingLevel` | `tracing`'s level filters and the callsite's cached interest, then the subscriber | the current dispatcher |
| `cgp-log-log` | `LogToLog` | `LogToLogComponents` | `AsLogLevel` | `log`'s maximum levels, then the logger's `enabled` | the global logger |
| `cgp-log-slog` | `LogToSlog` | `LogToSlogComponents` | `AsSlogLevel` | `slog`'s compile-time maximum level | the context's `HasSlogLogger`, or `HasGlobalSlogLogger` without a receiver |

The magic macros ask the filter before they evaluate a call's fields, so a call that the filter
rejects runs none of its field expressions or format arguments. `LogToSlog`'s filter lacks a context
value and cannot reach the context's logger, so a call that the logger's drains drop has already run
its fields. Without `slog`'s level features, its compile-time maximum is DEBUG in a debug build and
INFO in a release build, so TRACE calls never reach `slog` by default.

`LogToTracing` keeps a registered `tracing` callsite per log site, level, and set of common keys, so
subscribers filter the calls by target, level, and field name, as `EnvFilter` does, and cache their
decisions there.

## Wiring a backend

A context that joins `DefaultNamespace` wires a backend in one entry, through its aggregate provider
at `@cgp.core.log`. The aggregate provider adds no common field by default, and takes a provider of
the context's own common fields as its parameter, as in `LogToTracingComponents<RequestIdFields>`:

```rust
#[derive(HasField)]
pub struct App {
    pub name: String,
}

delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log: LogToTracingComponents,
    }
}

#[cgp_fn]
#[handle_log]
fn greet(&self, #[implicit] name: &str) {
    log_info!(user_id = 42u64; "Hello, {name}!");
}
```

Do not wire the backend's own provider at `@cgp.core.log`, as `@cgp.core.log: LogToTracing`: the
path also holds the common fields, which that provider does not supply. The aggregate provider
wires the backend with its default `RECHECK` and covers the whole path, so a context that needs
`RECHECK` wires the backend by its paths instead:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log.[logger, filter]: LogToTracing<true>,
        @cgp.core.log.fields: NoCommonLogFields,
    }
}
```

A context that removes a level wires by path too, but with the filter per level, as the wiring for
removing a level below shows.

A context outside the namespace wires the bare keys, the filter and both loggers in one array key:

```rust
delegate_components! {
    App {
        [LoggerComponent, LoggerWithContextComponent, LogFilterComponent]: LogToTracing,
        CommonLogFieldsGetterComponent: NoCommonLogFields,
    }
}
```

`LogToTracing` needs the common fields on every context, because its callsites name the context's
common keys. `LogToLog` and `LogToSlog` need them only on a context that logs from a function with a
receiver.

`cgp-log-slog` takes its logger from the context, through two getters at `@cgp.log.slog` that its
aggregate provider leaves out. Wire `SlogLoggerGetterComponent` to the field that holds a
`slog::Logger`, with `UseField` from `cgp::core::field::impls`, and, on a context whose functions
without a receiver log, `GlobalSlogLoggerGetterComponent` to a provider of your own that returns a
`&'static slog::Logger`:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log: LogToSlogComponents,
        @cgp.log.slog.SlogLoggerGetterComponent: UseField<Symbol!("slog_logger")>,
        @cgp.log.slog.GlobalSlogLoggerGetterComponent: GlobalLogger,
    }
}
```

To remove a level, wire that level's filter to `IgnoreLog` and keep one logger entry for every
level. The calls at that level then never run, and an optimized build leaves their code out, while
an unoptimized one keeps it. Only the filter decides whether a call reaches the logger, and a
function that logs at the level still requires a logger for it. In the namespace, forward the
logger's whole path and wire the filter per level under `@cgp.core.log.filter.LogFilterComponent`:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log.logger: LogToTracing,
        @cgp.core.log.filter.LogFilterComponent.LevelTrace: IgnoreLog,
        @cgp.core.log.filter.LogFilterComponent.[LevelDebug, LevelInfo, LevelWarn, LevelError, AnyLogLevel]:
            LogToTracing,
        @cgp.core.log.fields: NoCommonLogFields,
    }
}
```

Outside the namespace, `open LogFilterComponent;` dispatches the filter the same way, as
`@LogFilterComponent.LevelTrace: IgnoreLog`, beside the array key for both loggers. These wirings
fail with `E0119`: a bare logging key in a context that joins the namespace, and `@cgp.core.log` or
`@cgp.core.log.filter`, the aggregate provider included, beside an entry under it.

A generic detail segment before a bracket group, as in
`@LoggerComponent.<Detail> [LevelDebug, LevelInfo].Detail`, does not parse; use the one-segment key.

## `RECHECK`

Each provider takes `const RECHECK: bool = false`. By default its logger trusts the caller to have
asked the filter, as the magic macros do. Wire `LogToTracing<true>`, `LogToLog<true>`, or
`LogToSlog<true>` by path when the filter is wired to another provider, such as `EnableLog`, or when
code calls `CanLog::log` or `CanLogWithContext::log_with_context` directly. The logger then repeats
its library's own checks before recording.

## Testing the log under `tracing`

Put a test that captures what `LogToTracing` records into a file of its own under `tests/`, as the
only test there. `tracing` keeps its decision on each call for the whole process. With a single
subscriber in the process, it takes that decision from the thread that logs the call first, so a
test beside it that logs without a subscriber can turn the call off, and the capturing test then
fails now and then. `tracing::info!` has the same limit. Where the library does not matter, wire a
logger that writes into a field of the context instead, as `RecordLog` in
[logging](logging.md#wiring-a-context) does.

## How values are recorded

Numbers, booleans, strings, and errors reach each library's typed path, a `Debug` value its `Debug`
text, and a `Display` value or a type behind `LogPrimitive::Any` its `Display` text. A
`LogOption(None)` records nothing: `tracing` leaves the callsite's field without a value, and `log`
and `slog` leave the key out. The context's common fields come first in every record logged with a
receiver.

Each backend turns on `cgp`'s `alloc` feature, so a project that wires one logs `String` and `Box`
values without turning the feature on itself, as [logging](logging.md#field-values) describes.

## Related documentation

Consult the online knowledge base for each provider's exact behavior, the tests that pin it, and the
per-crate open issues:

- [The logging backends project](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/projects/log/README.md)
- [Choosing a backend and wiring it](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/projects/log/guides/choosing-a-backend.md)
