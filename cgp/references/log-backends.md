# Logging backends

Since `cgp` v0.9.0, three crates in the `cgp-crates` repository send a context's log calls to a
Rust logging library: `cgp-log-tracing` to `tracing`, `cgp-log-log` to the `log` crate, and
`cgp-log-slog` to `slog`. Each exports one provider that a context wires for both logging
components. Load this reference when wiring a backend, choosing between them, or reading a
backend's filtering behavior. The components and the magic macros are covered in
[logging](logging.md).

The crates are separate dependencies, not part of the `cgp` crate. Import the wiring keys and
`NoCommonLogFields` from `cgp::core::log`, and the provider from the backend crate:

```rust
use cgp::core::log::{
    CommonLogFieldsGetterComponent, LogFilterComponent, LoggerComponent, NoCommonLogFields,
};
use cgp::prelude::*;
use cgp_log_tracing::LogToTracing;
```

## The provider each backend exports

Every backend's provider implements `LogFilter` and `Logger` for both details, `LogEvent` and
`LogEventWithContext`, at every level through a public level trait of its own:

| Crate | Provider | Level trait | Filter checks | Logs to |
|---|---|---|---|---|
| `cgp-log-tracing` | `LogToTracing` | `AsTracingLevel` | `tracing`'s level filters and the callsite's cached interest, then the subscriber | the current dispatcher |
| `cgp-log-log` | `LogToLog` | `AsLogLevel` | `log`'s maximum levels, then the logger's `enabled` | the global logger |
| `cgp-log-slog` | `LogToSlog` | `AsSlogLevel` | `slog`'s compile-time maximum level | the context's `HasSlogLogger`, or `HasGlobalSlogLogger` without a receiver |

The magic macros ask the filter before they evaluate a call's fields, so a call that the filter
rejects runs none of its field expressions or format arguments. `LogToSlog`'s filter lacks a context
value and cannot reach the context's logger, so a call that the logger's drains drop has already run
its fields. Without `slog`'s level features, its compile-time maximum is DEBUG in a debug build and
INFO in a release build, so TRACE calls never reach `slog` by default.

`LogToTracing` keeps a registered `tracing` callsite per log site, level, and set of common keys, so
subscribers filter the calls by target, level, and field name, as `EnvFilter` does, and cache their
decisions there.

## Wiring a backend

A context wires the provider for both components with one array key, and wires
`CommonLogFieldsGetterComponent` to `NoCommonLogFields` when it lacks common fields:

```rust
#[derive(HasField)]
pub struct App {
    pub name: String,
}

delegate_components! {
    App {
        [LoggerComponent, LogFilterComponent]: LogToTracing,
        CommonLogFieldsGetterComponent: NoCommonLogFields,
    }
}

#[cgp_fn]
#[handle_log]
fn greet(&self, #[implicit] name: &str) {
    log_info!(user_id = 42u64; "Hello, {name}!");
}
```

`LogToTracing` needs the common-fields entry on every context, because its callsites name the
context's common keys; `LogToLog` and `LogToSlog` need it on a context that logs from a function
with a receiver.

`cgp-log-slog` takes its logger from the context. Wire `SlogLoggerGetterComponent` to the field that
holds a `slog::Logger`, with `UseField` from `cgp::core::field::impls`, and, on a context whose
functions without a receiver log, `GlobalSlogLoggerGetterComponent` to a provider of your own that
returns a `&'static slog::Logger`:

```rust
delegate_components! {
    App {
        [LoggerComponent, LogFilterComponent]: LogToSlog,
        SlogLoggerGetterComponent: UseField<Symbol!("slog_logger")>,
        GlobalSlogLoggerGetterComponent: GlobalLogger,
        CommonLogFieldsGetterComponent: NoCommonLogFields,
    }
}
```

To remove a level at compile time, open both components and wire that level to `IgnoreLog`. A key
that names only the level covers every detail type of `Logger`, so one entry serves both components:

```rust
delegate_components! {
    App {
        open { LoggerComponent, LogFilterComponent };

        @[LogFilterComponent, LoggerComponent].LevelTrace: IgnoreLog,
        @[LogFilterComponent, LoggerComponent].[LevelDebug, LevelInfo, LevelWarn, LevelError, AnyLogLevel]:
            LogToTracing,
        CommonLogFieldsGetterComponent: NoCommonLogFields,
    }
}
```

A generic detail segment before a bracket group, as in
`@LoggerComponent.<Detail> [LevelDebug, LevelInfo].Detail`, does not parse; use the one-segment key.

## `RECHECK`

Each provider takes `const RECHECK: bool = false`. By default its logger trusts the caller to have
asked the filter, as the magic macros do. Wire `LogToTracing<true>`, `LogToLog<true>`, or
`LogToSlog<true>` when the filter is wired to another provider, such as `EnableLog`, or when code
calls `CanLog::log` directly; the logger then repeats its library's own checks before recording.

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
