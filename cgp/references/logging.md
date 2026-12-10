# Logging

Since `cgp` v0.9.0, a context logs through two components, `CanLog` and `CanFilterLog`, which it
wires per level, so generic code logs without naming a logging library. `#[handle_log]` lets a
`#[cgp_fn]` function or a `#[cgp_impl]` provider write each log call as one *magic macro*, such as
`log_info!`, which it rewrites into a filter check and a `log` call with the bounds they need.
`cgp` v0.8.0 has neither the components nor the attribute.

Load this reference before writing a function or provider that logs, or wiring a context's logging.
The backends that record through `tracing`, `log`, or `slog` are separate crates, covered in
[logging backends](log-backends.md).

Import the names outside the prelude from `cgp::core::log`. The prelude holds `CanLog`,
`CanFilterLog`, `HasCommonLogFields`, `AnyLogLevel`, `LogEvent`, and `LogEventWithContext`.
`cgp::core::log` holds the rest: the wiring keys `LoggerComponent`, `LogFilterComponent`, and
`CommonLogFieldsGetterComponent`, the provider traits `Logger`, `LogFilter`, and
`CommonLogFieldsGetter`, the level types `LevelTrace` to `LevelError`, the providers `IgnoreLog`,
`EnableLog`, and `NoCommonLogFields`, `LogSite` and `LogFields`, and the value types `LogValue`,
`LogPrimitive`, `LogAny`, `LogDisplay`, `LogDebug`, and `LogOption`.

## The logging components

`CanLog<Level, Detail>` records a call's detail at a level, and `CanFilterLog<Level>` answers
whether a call at that level is wanted before the call builds its detail. Both methods lack a
receiver, so a function without `self` logs too:

```rust
#[cgp_component(Logger)]
pub trait CanLog<Level, Detail> {
    fn log(level: Level, detail: Detail);
}

#[cgp_component(LogFilter)]
pub trait CanFilterLog<Level> {
    fn log_enabled(level: &Level, site: &'static LogSite, keys: &[&'static str]) -> bool;
}
```

The components share these conventions:

- **Levels are types.** The five unit structs `LevelTrace`, `LevelDebug`, `LevelInfo`, `LevelWarn`,
  and `LevelError` let wiring choose a provider per level. `AnyLogLevel`, an enum of the same five
  ordered by severity with `Trace` lowest, the reverse of `log`'s and `tracing`'s order, serves a
  level chosen at runtime, and each level type converts into it with `From`.
- **The filter comes first.** A call asks `log_enabled` with its static site and its field keys,
  and builds its fields and message only on `true`. The two components' doc comments state the law
  between them: after a `false`, `log` at that level and site records nothing.
- **The details are open.** A call with a receiver passes a `LogEventWithContext<'_, Self>`, which
  holds a reference to the context, and a call without one passes a `LogEvent`. A `LogEvent` holds
  the call's `&'static LogSite`, its unformatted `fmt::Arguments` message, and its `LogFields`, whose
  keys and values have one length by construction.
- **A per-level key names the level alone.** `LogFilter` takes the level after the context, and
  `Logger` the level and then the detail, so `@LoggerComponent.LevelInfo` covers every detail type,
  and `@[LogFilterComponent, LoggerComponent].LevelInfo` wires both components at one level.

`HasCommonLogFields` gives the fields a context adds to every call made with a receiver, such as a
request ID. Its `COMMON_LOG_KEYS` constant names the keys, which a filter reads from the type alone,
and `with_common_log_values` passes the values to a continuation in the same order. A backend
records them ahead of the call's own fields. The provider trait is `CommonLogFieldsGetter`, and a
context without common fields wires `NoCommonLogFields`.

## `#[handle_log]` and its magic macros

`#[handle_log]`, written bare beneath `#[cgp_fn]` or `#[cgp_impl]`, rewrites each magic macro in the
body into a `CanFilterLog` check and a `CanLog` call, and adds one filter bound and one logger bound
per level the body uses. A magic macro only looks like a macro call: the macro does not exist, and
the attribute replaces the call before the compiler sees it. These are the forms:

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
  without fields omits the `;`. A raw identifier such as `r#type` is recorded as `type`. Each value is
  recorded by reference, so `name = self.name` borrows the field.
- **Message:** a format string and its arguments, as `format!` takes them.

The fields and the message run only after the filter answers `true`, so a level whose filter is
wired to `IgnoreLog` runs none of its calls' field expressions or format arguments. They run inside
the function's own body, so an `.await` or a `?` among them behaves as it does elsewhere in the
function.

The receiver decides the detail a call passes. A call in a function with a receiver passes a
`LogEventWithContext`, and a call in one without passes a `LogEvent`, so a provider's method without
a receiver still logs, without the context's common fields.

Given the `serve` function above, the generated impl carries these bounds, in the order of the
calls:

```rust
Self: CanFilterLog<LevelDebug>
    + for<'__log> CanLog<LevelDebug, LogEventWithContext<'__log, Self>>
    + CanFilterLog<LevelInfo>
    + for<'__log> CanLog<LevelInfo, LogEventWithContext<'__log, Self>>,
```

`#[handle_log]` composes with [`#[handle_error]`](error-handling.md#handle_error-and-its-magic-methods)
in either order. The log calls are rewritten first, so a magic method inside a field or a message,
such as `parsed = input.wrap_error("…")?`, is rewritten too.

Keep these limits in mind when writing a `#[handle_log]` body:

- **Scope:** the rewrite reaches closures, `async` blocks, another magic macro's fields or message,
  and macro calls whose body parses as comma-separated expressions, such as `vec![…]`. A nested item
  keeps its own magic macros as written.
- **Names:** every bare magic macro name in the body is rewritten, whatever macro is in scope, so a
  user's own `macro_rules! log_info` is not called there. A macro named by a path, such as
  `log::info!` or `tracing::info!`, keeps its meaning.
- **Receivers:** the context is borrowed after the fields run, so a field cannot use a `self` that
  another field moved, which fails with `E0382`. A `self: Pin<&mut Self>` receiver fails with
  `E0277`, because `Pin<&mut Self>` does not implement `Borrow<Self>`.
- **Rejections:** a bare `key` without `=`, an empty field list before its `;`, a missing or
  non-literal message, a non-literal target, a `log_any_level!` without a level or a message, a magic
  macro inside a macro call whose body does not parse as expressions, arguments on the attribute, a
  second `#[handle_log]`, and the attribute on a trait macro are rejected with a message on the
  offending token. Every such call in the function or block is reported at once.

## Wiring a context

A context wires both components for every level it logs at, and `HasCommonLogFields` when its
logger reads the common fields. `cgp-log` ships three providers for the wiring that does not need
a logging library:

- **`IgnoreLog`:** implements both `LogFilter` and `Logger`. A level whose filter is wired to it
  skips its calls entirely, which removes the level at compile time for that context.
- **`EnableLog`:** implements `LogFilter` alone and answers `true`. Wire it beside a logger that
  decides for itself, such as a provider of your own or a backend's `RECHECK` form, because a
  backend's default logger trusts its filter and skips its library's own checks.
- **`NoCommonLogFields`:** gives an empty set of common fields.

Wire one provider for every level with an array key, or open both components and wire each level:

```rust
delegate_components! {
    App {
        open { LoggerComponent, LogFilterComponent };

        @[LogFilterComponent, LoggerComponent].LevelDebug: IgnoreLog,
        @LogFilterComponent.LevelInfo: EnableLog,
        @LoggerComponent.LevelInfo: RecordLog,
        CommonLogFieldsGetterComponent: NoCommonLogFields,
    }
}
```

A function that logs at a level the context leaves unwired lacks its trait on that context, as with
any unwired component. `AnyLogLevel` is wired like the other level types, and its provider filters
each call at runtime, so wiring cannot remove such calls per level.

A provider of your own implements `Logger` for the detail it serves. A provider for
`LogEventWithContext` can read the calling context, and the compiler rejects a wiring that routes a
call without a receiver to it:

```rust
#[cgp_impl(new RecordLog)]
#[uses(HasLogLines)]
impl<'a, Level: Debug> Logger<Level, LogEventWithContext<'a, Self>> {
    fn log(level: Level, detail: LogEventWithContext<'a, Self>) {
        let event = detail.event;
        let mut line = format!("{level:?} {}: {}", event.site.target, event.message);
        for (key, value) in event.fields.keys().iter().zip(event.fields.values()) {
            line.push_str(&format!(" {key}={value}"));
        }
        detail.context.log_lines().borrow_mut().push(line);
    }
}
```

## Field values

Every field value implements `LogValue`, whose `log_value` gives a `LogPrimitive`: the numbers,
`bool`, strings, and errors as typed variants, `Display` and `Debug` text, `Any` for a type a backend
may downcast, and `Absent` for a value to leave out. `LogValue` has `Display` as its supertrait, so a
backend can always record a value as text. `cgp-log` implements it for the number types, `bool`,
`str`, `fmt::Arguments`, `dyn Error`, and references and `Wrapping` of those.

`String` and `Box<T>` values need `cgp`'s `alloc` feature, which is off by default so that a
`no_std` build needs no allocator. The [logging backends](log-backends.md) turn it on, so a project
that wires one logs them as they are. Without a backend, a field whose value is a `String` fails with
``the trait `LogValue` is not implemented for `String` `` until the project turns the feature on,
as `cgp = { version = "0.9", features = ["alloc"] }`, or the field borrows the value as a `&str`.

Wrap a value of another type to record it:

- **`LogDisplay(value)` and `LogDebug(value)`:** record a value through `Display` or `Debug`, which
  is what the `%` and `?` field forms write.
- **`LogOption(option)`:** records `None` as absent, since `Option` cannot implement `LogValue`.
- **A type of your own:** implement `LogValue` by returning `LogPrimitive::Any(self)`, for a
  `'static` type that implements `Display`.

`LogPrimitive` is `#[non_exhaustive]`, so a provider in another crate that matches it needs a `_`
arm, which records the value through its `Display`.

## Related constructs

Logging combines [components](components.md), [wiring](wiring.md), and the `open` statement's
per-level entries. [Logging backends](log-backends.md) covers the `tracing`, `log`, and `slog`
providers.

Consult the online knowledge base for the definitions, the full expansion, and the known issues:

- [`#[handle_log]`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/attributes/handle_log.md)
- [`CanLog` and `CanFilterLog`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/components/can_log.md)
- [`HasCommonLogFields`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/components/has_common_log_fields.md)
- [`LogEvent`, `LogEventWithContext`, `LogSite`, and `LogFields`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/types/log_event.md)
- [The log levels](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/types/log_levels.md)
- [`LogValue`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/traits/log_value.md)
- [Log providers](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/log_providers.md)
