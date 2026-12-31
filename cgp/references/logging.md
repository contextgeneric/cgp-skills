# Logging

Since `cgp` v0.9.0, a context logs through three components, which it wires per level, so generic
code logs without naming a logging library: `CanFilterLog` answers whether a call is wanted, and
`CanLog` and `CanLogWithContext` record it, for a call without and with a receiver. `#[handle_log]`
lets a `#[cgp_fn]` function, a `#[cgp_impl]` provider, or a `#[cgp_module]`'s functions write each
log call as one *magic macro*, such as `log_info!`, which it rewrites into a filter check and a
logger call with the bounds they need. `cgp` v0.8.0 has neither the components nor the attribute.

Load this reference before writing a function or provider that logs, or wiring a context's logging.
The backends that record through `tracing`, `log`, or `slog` are separate crates, covered in
[logging backends](log-backends.md).

Import the names outside the prelude from `cgp::core::log`. The prelude holds `CanLog`,
`CanLogWithContext`, `CanFilterLog`, `HasCommonLogFields`, `AnyLogLevel`, and `LogEvent`, and
`cgp::core::log` re-exports the two crates that hold the rest:

- **The `cgp-log` crate:** the loggers' wiring keys `LoggerComponent` and
  `LoggerWithContextComponent`, their provider traits `Logger` and `LoggerWithContext`, the level
  types `LevelTrace` to `LevelError`, and the providers `IgnoreLog` and `LogWithoutContext`.
- **The `cgp-log-extra` crate:** the wiring keys `LogFilterComponent` and
  `CommonLogFieldsGetterComponent`, their provider traits `LogFilter` and `CommonLogFieldsGetter`,
  the providers `EnableLog` and `NoCommonLogFields`, `LogSite` and `LogFields`, and the value types
  `LogValue`, `LogPrimitive`, `LogAny`, `LogDisplay`, `LogDebug`, and `LogOption`.

## The logging components

`CanLog<Level, Detail>` and `CanLogWithContext<Level, Detail>` record a call's detail at a level,
and `CanFilterLog<Level>` answers whether a call at that level is wanted before the call builds its
detail. `log` and `log_enabled` lack a receiver, so a function without `self` logs too, and
`log_with_context` takes the calling context as `self`:

```rust
#[cgp_component(Logger)]
#[prefix(@cgp.core.log.logger in DefaultNamespace)]
pub trait CanLog<Level, Detail> {
    fn log(level: Level, detail: Detail);
}

#[cgp_component(LoggerWithContext)]
#[prefix(@cgp.core.log.logger in DefaultNamespace)]
pub trait CanLogWithContext<Level, Detail> {
    fn log_with_context(&self, level: Level, detail: Detail);
}

#[cgp_component(LogFilter)]
#[prefix(@cgp.core.log.filter in DefaultNamespace)]
pub trait CanFilterLog<Level> {
    fn log_enabled(level: &Level, site: &'static LogSite, keys: &[&'static str]) -> bool;
}
```

The components share these conventions:

- **Levels are types.** The five unit structs `LevelTrace`, `LevelDebug`, `LevelInfo`, `LevelWarn`,
  and `LevelError` let wiring choose a provider per level. `AnyLogLevel`, an enum of the same five,
  serves a level chosen at runtime, and each level type converts into it with `From`. Its order puts
  `Trace` lowest, the reverse of `log`'s and `tracing`'s order.
- **The filter comes first.** A call asks `log_enabled` with its static site and its field keys,
  and builds its fields and message only on `true`. The components' doc comments state the law
  between the filter and the loggers: after a `false`, `log` or `log_with_context` at that level and
  site records nothing.
- **The details are open.** Both logger traits keep `Detail` generic, and the magic macros pass a
  `LogEvent`, which holds the call's `&'static LogSite`, its unformatted `fmt::Arguments` message,
  and its `LogFields`, whose keys and values have one length by construction.
- **Each component has a path.** In `DefaultNamespace`, both loggers sit at `@cgp.core.log.logger`,
  the filter at `@cgp.core.log.filter`, and `HasCommonLogFields` at `@cgp.core.log.fields`, so a
  context that joins the namespace wires them by path.
- **A per-level key names the level alone.** `@LoggerComponent.LevelInfo` covers every detail type,
  since each logger takes the level and then the detail, and
  `@[LogFilterComponent, LoggerComponent, LoggerWithContextComponent].LevelInfo` wires all three
  components at one level.

`HasCommonLogFields` gives the fields a context adds to every call made with a receiver, such as a
request ID. Its `COMMON_LOG_KEYS` constant names the keys, which a filter reads from the type alone,
and `with_common_log_values` passes the values to a continuation in the same order. A backend
records them ahead of the call's own fields. The provider trait is `CommonLogFieldsGetter`, and a
context without common fields wires `NoCommonLogFields`.

## `#[handle_log]` and its magic macros

`#[handle_log]`, written bare beneath `#[cgp_fn]`, `#[cgp_impl]`, or `#[cgp_module]`, rewrites each
magic macro in the body into a `CanFilterLog` check and a logger call, and adds one filter bound and
one logger bound per level the body uses. A magic macro only looks like a macro call: the macro does
not exist, and the attribute replaces the call before the compiler sees it. These are the forms:

- **`log_trace!(…)` to `log_error!(…)`:** log at `LevelTrace` to `LevelError`.
- **`log_any_level!(level, …)`:** logs at a level chosen at runtime, which must be an `AnyLogLevel`.

```rust
#[cgp_fn]
#[handle_log]
pub fn serve(&self, #[implicit] name: &str, port: u16) {
    log_debug!(summary = expensive_summary(); "starting {name}");
    log_info!(target: "app::server", port = port, %name; "listening on {port}");
}
```

Each call takes these parts, in this order:

- **Target:** an optional `target: "…",`, which must be a string literal. It defaults to the module
  path.
- **Level:** `log_any_level!` takes its level next, followed by a `,`. The macro binds it once as an
  `AnyLogLevel`.
- **Fields:** `key = value`, `key = %value` through `Display`, or `key = ?value` through `Debug`, or
  `%key` and `?key` for the variable named `key`, separated by commas and ended by a `;`. A call
  without fields omits the `;`. A raw identifier such as `r#type` is recorded as `type`. Each value
  is recorded by reference, so `name = self.name` borrows the field. An error goes through a cast,
  as [Field values](#field-values) shows.
- **Message:** a format string and its arguments, as `format!` takes them. The format string is a
  string literal. A `macro_rules!` macro passes it, or a target, on as `$message:tt`, since a
  `$message:literal` is refused.

The fields and the message run only after the filter answers `true`, so a level whose filter is
wired to `IgnoreLog` runs none of its calls' field expressions or format arguments. They run inside
the function's own body, so an `.await` or a `?` among them behaves as it does elsewhere in the
function.

The receiver decides the logger a call reaches. A call in a function with a receiver calls
`CanLogWithContext::log_with_context` on the borrowed context, and a call in one without calls
`CanLog::log`, both with the same `LogEvent`, so a provider's method without a receiver still logs,
without the context's common fields.

Given the `serve` function above, the generated impl carries these bounds, in the order of the
calls:

```rust
Self: CanFilterLog<LevelDebug>
    + for<'__log> CanLogWithContext<LevelDebug, LogEvent<'__log>>
    + CanFilterLog<LevelInfo>
    + for<'__log> CanLogWithContext<LevelInfo, LogEvent<'__log>>,
```

`#[handle_log]` composes with [`#[handle_error]`](error-handling.md#handle_error-and-its-magic-methods)
in either order. The log calls are rewritten first, so a magic method inside a field or a message,
such as `parsed = input.wrap_error("…")?`, is rewritten too.

Keep these limits in mind when writing a `#[handle_log]` body:

- **Scope:** the rewrite reaches closures, `async` blocks, another magic macro's fields or message,
  and macro calls whose body parses as comma-separated expressions, such as `vec![…]`. A nested item
  keeps its own magic macros as written.
- **Attributes:** the bounds of a call stay when a `#[cfg]` removes the call, so the context still
  has to wire the level's filter and logger. To leave out a whole level, wire its filter to
  `IgnoreLog`. Otherwise, an attribute has the same effect on a magic macro as on any other call.
- **Names:** every bare magic macro name in the body is rewritten, whatever macro is in scope, so a
  user's own `macro_rules! log_info` is not called there. A macro named by a path, such as
  `log::info!` or `tracing::info!`, keeps its meaning.
- **Receivers:** the context is borrowed after the fields run, so a field cannot use a `self` that
  another field moved, which fails with `E0382`. A `self: Pin<&mut Self>` or `self: &Arc<Self>`
  receiver fails with `E0277`; move the log call into a function with `&self` that this one calls.
  The message's arguments run after the context is borrowed, so in a `&mut self` method a message
  argument that needs `&mut self` fails with `E0502`; pass the value as a field instead. A log
  call in a `$body:expr` of a `macro_rules!` macro fails with `E0424` on `self`, for the reason
  that [magic methods](error-handling.md) do.
- **Rejections:** a bare `key` without `=`, a field that repeats an earlier field's key, an empty
  field list before its `;`, a missing or non-literal message, a non-literal target, a
  `log_any_level!` without a level or a message, a magic macro inside a macro call whose body does
  not parse as expressions, arguments on the attribute, a second `#[handle_log]`, and the attribute
  on a trait macro are rejected with a message on the offending token. Every such call in the
  function or `#[cgp_impl]` block is reported at once, and a `#[cgp_module]` reports those of one
  function at a time.

## Wiring a context

A context wires the filter and the logger its calls reach for every level it logs at, and
`HasCommonLogFields` when its logger reads the common fields. Four providers serve the wiring that
does not need a logging library:

- **`IgnoreLog`:** implements `LogFilter`, `Logger`, and `LoggerWithContext`. A level whose filter
  is wired to it never runs a call, and an optimized build leaves the calls' code out. As a logger
  alone it does not remove a level: the filter still admits the call, whose fields run. A function
  that logs at the level still requires a logger for it, so wire one logger for every level, or
  `IgnoreLog` as that level's logger too.
- **`EnableLog`:** implements `LogFilter` alone and answers `true`. Wire it beside a logger that
  decides for itself, such as a provider of your own or a backend's `RECHECK` form, because a
  backend's default logger trusts its filter and skips its library's own checks.
- **`NoCommonLogFields`:** gives an empty set of common fields.
- **`LogWithoutContext`:** implements `LoggerWithContext` alone, by calling the context's own
  `CanLog` with the same level and detail. A call with a receiver then reaches a logger that
  implements only `Logger`, without the context's common fields.

Only the filter decides whether a call reaches the logger, so a context wires the logger once for
every level and the filter per level where levels differ. A context that joins `DefaultNamespace`
wires them by path, the filter under `@cgp.core.log.filter.LogFilterComponent`, whose last segment
names the level:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log.logger: RecordLog,
        @cgp.core.log.filter.LogFilterComponent.LevelDebug: IgnoreLog,
        @cgp.core.log.filter.LogFilterComponent.LevelInfo: EnableLog,
        @cgp.core.log.fields: NoCommonLogFields,
    }
}
```

A context outside the namespace wires the bare keys, with an array key for both loggers and `open`
for the filter's levels:

```rust
delegate_components! {
    App {
        open LogFilterComponent;

        [LoggerComponent, LoggerWithContextComponent]: RecordLog,
        @LogFilterComponent.LevelDebug: IgnoreLog,
        @LogFilterComponent.LevelInfo: EnableLog,
        CommonLogFieldsGetterComponent: NoCommonLogFields,
    }
}
```

These wirings conflict with `E0119`: a bare logging key in a context that joins the namespace, which
the namespace already routes, and a whole path, such as `@cgp.core.log.filter`, beside an entry
under it.

A function that logs at a level the context leaves unwired lacks its trait on that context, as with
any unwired component. `AnyLogLevel` is wired like the other level types, and its provider filters
each call at runtime, so wiring cannot remove such calls per level.

`cargo cgp check` reports an unwired level as missing wiring for the filter's or a logger's key, or
for its path in the namespace, such as `@cgp.core.log.filter.LogFilterComponent.LevelInfo`. Its help
names no provider, so wire `EnableLog`, `IgnoreLog`, or `LogWithoutContext` at that key, as the list
above describes. A context that wires `@cgp.core.log` paths without joining `DefaultNamespace` gets
the same report. The tool's help then says to add `namespace DefaultNamespace;`, or to make the
namespace that the context joins inherit it.

A provider of your own implements `Logger`, `LoggerWithContext`, or both. A `LoggerWithContext`
provider reads the calling context as `self`. A provider that does not also implement `Logger`
leaves a function without a receiver lacking its trait on a context whose loggers are wired to it:

```rust
#[cgp_impl(new RecordLog)]
#[uses(HasLogLines)]
impl<'a, Level: Debug> LoggerWithContext<Level, LogEvent<'a>> {
    fn log_with_context(&self, level: Level, event: LogEvent<'a>) {
        let mut line = format!("{level:?} {}: {}", event.site.target, event.message);
        for (key, value) in event.fields.keys().iter().zip(event.fields.values()) {
            line.push_str(&format!(" {key}={value}"));
        }
        self.log_lines().borrow_mut().push(line);
    }
}
```

A provider that implements only `Logger`, such as a `PrintLog` of your own, serves the calls with a
receiver through `LogWithoutContext`. Several contexts can share that entry in a namespace of your
own that inherits `DefaultNamespace`, and a context that joins it cannot wire another logger with a
context or a backend's aggregate provider (`E0119`). In the namespace, wire `LogWithoutContext` at
`@cgp.core.log.logger.LoggerWithContextComponent`, beside the logger at
`@cgp.core.log.logger.LoggerComponent`. Beside a logger wired at the whole `@cgp.core.log.logger`
path, the wiring fails with `E0119`:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log.logger.LoggerComponent: PrintLog,
        @cgp.core.log.logger.LoggerWithContextComponent: LogWithoutContext,
        @cgp.core.log.filter: EnableLog,
    }
}
```

## Field values

Every field value implements `LogValue`, whose `log_value` gives a `LogPrimitive`: the numbers,
`bool`, strings, and errors as typed variants, `Display` and `Debug` text, `Any` for a type a backend
may downcast, and `Absent` for a value to leave out. `LogValue` has `Display` as its supertrait, so a
backend can always record a value as text. `cgp-log-extra` implements it for the number types,
`bool`, `str`, `fmt::Arguments`, `dyn Error`, and references and `Wrapping` of those.

`String` and `Box<T>` values need `cgp`'s `alloc` feature, which is off by default so that a
`no_std` build needs no allocator. The [logging backends](log-backends.md) turn it on, so a project
that wires one can log such values directly. Without a backend, a field whose value is a `String`
fails with ``the trait `LogValue` is not implemented for `String` `` until the project turns the
feature on, as `cgp = { version = "0.9", features = ["alloc"] }`, or the field borrows the value as
a `&str`.

An error is recorded with its sources when the field holds a `dyn Error + 'static`. A concrete error
type such as `io::Error` has no impl, so cast a reference to it, as
`log_warn!(error = &error as &(dyn std::error::Error + 'static); "cannot read the file")`. The form
`%error` records its text alone. `char`, `Cow<str>`, and `Arc<str>` have no impl either, and go
through `%`.

Wrap a value of another type to record it:

- **`LogDisplay(value)` and `LogDebug(value)`:** record a value through `Display` or `Debug`, which
  is what the `%` and `?` field forms write.
- **`LogOption(option)`:** records `None` as absent, since `Option` cannot implement `LogValue`.
- **A type of your own:** implement `LogValue` by returning `LogPrimitive::Any(self)`, for a
  `'static` type that implements `Display`.

`cargo cgp check` reports a field whose type is not a `LogValue` as `[CGP-E083]`. Its help names the
`?` or `%` form that the type's `Debug` or `Display` allows, or for an abstract or generic type a
`LogValue` or `core::fmt::Debug` bound. For an error, the cast above keeps the sources, which both
forms lose.

`LogPrimitive` is `#[non_exhaustive]`, so a provider in another crate that matches it needs a `_`
arm, which records the value through its `Display`.

## Related constructs

Logging combines [components](components.md), [wiring](wiring.md), the `open` statement's per-level
entries, and the [namespace](namespaces.md) paths of `DefaultNamespace`. [Logging
backends](log-backends.md) covers the `tracing`, `log`, and `slog` providers.

Consult the online knowledge base for the definitions, the full expansion, and the known issues:

- [`#[handle_log]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/handle_log.md)
- [`CanLog`, `CanLogWithContext`, and `CanFilterLog`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/components/can_log.md)
- [`HasCommonLogFields`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/components/has_common_log_fields.md)
- [`LogEvent`, `LogSite`, and `LogFields`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/types/log_event.md)
- [The log levels](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/types/log_levels.md)
- [`LogValue`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/traits/log_value.md)
- [Log providers](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/log_providers.md)
