# Versions: matching this skill to the project's CGP

Compare the project's versions with this table before you write, change, or debug CGP code in it,
and whenever the user asks. The skill is installed from the `main` branch of
[cgp-skills](https://github.com/contextgeneric/cgp-skills), which is updated between CGP releases
and supports every `cgp` release from the oldest one below:

| Item | Version |
| --- | --- |
| Oldest supported `cgp` | v0.8.0 |
| Newest `cgp` release described | v0.8.0 |
| Newest `cargo-cgp` release described | v0.1.0 |

Follow the section below that matches the project's versions, and tell the user what you found and
the command that would act on it. Run no update of the project, the tool, or this skill without the
user's approval. Read the project's `cgp` version from its `Cargo.lock` entry, or from the
requirement in `Cargo.toml` when there is no lock file, and the tool's from `cargo cgp --version`.

## Older than v0.8.0

This skill does not support it. Older releases accept different syntax, so treat the skill's
examples as unverified for that project. Where the code needs it, read the CGP source at the
project's version, the `cgp` crate's documentation on docs.rs for that version, or the
[CGP knowledge base](https://github.com/contextgeneric/cgp-knowledge-base), and trust the source
where it disagrees with this skill.

## A dropped line

A breaking change can end this skill's support for an older line. Each such line gets a row here,
naming the tag of `cgp-skills` that last supported it. Tell the user to install the skill from that
tag for this project, replacing the current install, with their route's form of the tag:

- **Claude Code:** `/plugin marketplace add contextgeneric/cgp-skills#<tag>`, after removing the
  plugin and the marketplace.
- **Codex:** `codex plugin marketplace add contextgeneric/cgp-skills --ref <tag>`, after removing
  them.
- **Pi:** `pi install git:github.com/contextgeneric/cgp-skills@<tag>`.
- **`npx skills` and `gh skill`:** `npx skills add contextgeneric/cgp-skills#<tag> --skill cgp`, or
  `gh skill install contextgeneric/cgp-skills cgp --pin <tag>`.
- **A copy, or Gemini CLI, which cannot pin a tag:** copy `cgp/` from
  `git clone --depth 1 --branch <tag> https://github.com/contextgeneric/cgp-skills.git`.

| `cgp` line | Install the skill from tag |
| --- | --- |
| none | none |

## Older than the newest release

A newer `cgp` exists. Tell the user once in the session, at the start of your answer and naming the
release, and not again once the user chooses to stay.

Give the user the command that matches the release. A patch release within the same minor line
updates with `cargo update -p cgp`. A newer minor release, such as v0.9.0 for a project on v0.8.x,
needs the requirement in `Cargo.toml` changed, for example with `cargo add cgp@0.9`, and may need
code changes, which the changes listed below describe.

Write code for the project's version, not the newest. Use no form that a change below marks as
added after the project's version, and use the older form it replaces.

## Newer than the newest release

The installed skill may be behind `main`. This case starts from the table in this file, the
installed copy, not from `main`'s: the project has outgrown this copy, whatever `main` says. This
also covers an unreleased `cgp`, such as a Git dependency. Fetch this file from `main`:

```text
https://raw.githubusercontent.com/contextgeneric/cgp-skills/main/cgp/references/versions.md
```

- **`main` describes the project's version:** the installed copy is behind `main`. Tell the user
  that a newer skill exists, and give the update command for the route that installed it, from
  [Updating the skill](#updating-the-skill). Never report the skill as current because `main`
  matches the project.
- **`main` does not describe it either:** say that the skill has not caught up with this `cgp` yet.
  Trust the code, and read the CGP source and the knowledge base where a construct behaves
  differently from what the skill says.
- **The fetch fails:** say that the check could not run, and give the user the URL above to check.

## `cargo-cgp`

Compare `cargo cgp --version` with the newest `cargo-cgp` release in the table in the same way. When
the tool is older, `cargo cgp update` upgrades a cargo install, and a Nix install updates by naming
the new release's tag in the flake reference: in the input's URL for a project whose flake has the
tool as an input, and in a new `nix profile install` for a profile. `nix flake update` alone fetches
the pinned tag again. When the tool is newer, fetch this file from `main` as above.

## Updating the skill

Give the update command for the route that installed the skill. Identify the route from where its
`SKILL.md` sits, then from the tools' own lists, and ask the user when neither settles it:

- **Claude Code plugin:** the skill sits under `plugins/cache/cgp-skills/` in Claude Code's
  configuration folder, `~/.claude` by default. Run
  `claude plugin marketplace update cgp-skills`, then `claude plugin update cgp@cgp-skills`, and
  start a new session.
- **Codex plugin:** the skill sits under `plugins/cache/cgp-skills/` in Codex's home, `~/.codex` by
  default. Run
  `codex plugin marketplace upgrade cgp-skills`, then `codex plugin add cgp@cgp-skills`.
- **`gh skill`:** `SKILL.md`'s frontmatter carries the metadata `gh skill` adds, and
  `gh skill list` shows it. Run `gh skill update cgp`.
- **`npx skills`:** `npx skills list`, or `npx skills list -g` for a global install, shows it. Run
  `npx skills update cgp`, adding `-g` for a global install.
- **Pi package:** `pi list` shows `cgp-skills`. Run `pi update --extensions`.
- **Gemini CLI:** `gemini skills list` shows it. It has no update command, so run
  `gemini skills uninstall cgp`, then install it again with `gemini skills install`.
- **A copy:** none of the above. Replace the skill's directory with a fresh copy of `cgp/` from
  `main`, removing the old directory first.

## Changes since v0.8.0

Guidance that differs between supported releases is marked where it appears with the release that
introduced it, as in "Since `cgp` v0.9.0:", beside the older form. Each such change is listed here,
newest first.

- **`cgp` v0.9.0:** a wiring table binds an abstract type with `type Error = AppError;`, by a
  short name of the key, from a module that `#[cgp_type]` writes beside the trait, as
  `cgp::core::error::error_type_provider`. On v0.8.0, write
  `ErrorTypeProviderComponent: UseType<AppError>`, which works in both. Since v0.9.0, these do not
  compile: a module, a type, or an import beside the trait that is called like the module; two
  traits beside each other with one name in snake case, as `HasHTTPType` and `HasHttpType`; a glob
  import of an outer module that has a `#[cgp_type]` trait of the same name, as `use super::*;`;
  and a provider trait whose name gives a keyword in snake case, as `Move` or `Gen`. See [abstract
  types](abstract-types.md#binding-a-concrete-type-with-type).
- **`cgp` v0.9.0:** `#[cgp_getter]` removes `Has` only as a word, so `trait Hashes` has to name
  its provider, as `#[cgp_getter(HashGetter)]`. On v0.8.0, its provider trait is `hesGetter` by
  default, which `#[cgp_getter(hesGetter)]` keeps in both. See [functions and
  getters](functions-and-getters.md#cgp_getter-and-usefield).
- **`cgp` v0.9.0:** under `#[cgp_auto_dispatch]`, the future of an async method that returns a
  borrow of its payload is not provably `Send`, so spawning it fails with "not general enough". On
  v0.8.0, it is `Send`. Return an owned value, which works in both. See
  [handlers](handlers.md#dispatching-over-extensible-data).
- **`cgp` v0.9.0:** `self` in a `#[cgp_impl]` method always means the context. On v0.8.0, a local
  variable `_ctx` takes its place without an error where the context is called `_Ctx`, so give one
  of the two another name. See [components](components.md).
- **`cgp` v0.9.0:** `#[derive(HasFields)]` accepts a type whose parameter has an `Into` bound, as
  `struct User<Name: Into<String>> { name: Name }`. On v0.8.0, the derive fails there with an
  `E0308`: put the bound on the functions that need it. See [extensible data](extensible-data.md).
- **`cgp` v0.9.0:** the runners and the runtime have paths in `DefaultNamespace`, under
  `@cgp.extra.run` and `@cgp.extra.runtime`. In a context that joins it, a bare key of theirs and an
  impl of `CanSendRun` on the context fail with `E0119`. On v0.8.0, they have no path. See
  [handlers](handlers.md#task-runners).
- **`cgp` v0.9.0:** `MonadLayer` replaces `ContainsValue` and `LiftValue`, and the associated types
  of `MonadicBind` and `MonadicTrans` are `Bound` and `Stacked`. On v0.8.0, they are `Provider` and
  `M`. Only a program with a monad of its own names them. See
  [handlers](handlers.md#composing-through-a-monad).
- **`cgp` v0.9.0:** the input of `CanComputeRef`, `CanTryComputeRef`, `CanComputeAsyncRef`, and
  `CanHandleRef` may be `str` or a slice, `PromoteRef` hands a `String` to a provider that borrows
  a `str`, and a nested `UseDelegate` table takes `str` as a key. On v0.8.0, each fails to compile:
  use the owned member with `&str` as its input, and `open` in place of the nested table. See
  [handlers](handlers.md).
- **`cgp` v0.9.0:** an `#[implicit]` argument or a getter's return type reads the same field when
  it stands in parentheses, comes from a `$t:ty` fragment of a `macro_rules!` macro, or names
  `Option` or `MRef` by a path. On v0.8.0, write a borrow in the plain form. One with a written
  lifetime, such as `&'static str`, is read by value there in these spellings, and since v0.9.0 it
  needs a type alias, as `type Label = &'static str;`. See [functions and
  getters](functions-and-getters.md).
- **`cgp` v0.9.0:** the error of `finalize_optional` is a `MissingField` for the first unset field.
  On v0.8.0, it is the name of the last unset field, a `&'static str`. A sentence written around
  the error, as `format!("missing field: {error}")`, takes `error.name` since v0.9.0, or says the
  words twice. The type is `#[non_exhaustive]`, so code outside `cgp` builds one
  with `MissingField::new("port")`. See [extensible data](extensible-data.md).
- **`cgp` v0.9.0:** `AppendProduct`, `ConcatProduct`, `MapField`, and `IsOwned` are gone, and
  `FieldsExtractor` is private. For the first two and for `IsOwned`, write the trait or the marker
  in the program. For `MapField`, call `<UseField<Tag>>::map_field(context, PhantomData::<()>, …)`
  from `FieldMapper`. Both work on v0.8.0 too.
- **`cgp` v0.9.0:** a struct with one unnamed field has a list as its `HasFields` shape, and
  `Struct!(T)` is that list. It works in `build_from`, `optional_builder`, and
  `finalize_with_default`. On v0.8.0, the shape and `Struct!(T)` are the bare `T`, and those three
  reject the struct: give it a named field. A bound `HasFields<Fields = Struct!(T)>` holds in both.
  See [type-level primitives](type-level-primitives.md#struct-and-enum).
- **`cgp` v0.9.0:** `#[derive(CgpData)]` and `#[derive(ExtractField)]` work on an enum in a module
  with its own `Result`, such as `use std::io::Result;`. On v0.8.0, the derive fails there with
  "type alias takes 1 generic argument but 2 generic arguments were supplied": move the enum to a
  module without that import. See [extensible data](extensible-data.md).
- **`cgp` v0.9.0:** a lending read serves a field that itself holds a borrow, such as `&'a str`: an
  `#[implicit]` `&str`, `Option<&str>`, or slice, a slice getter, and `UseFieldRef`. On v0.8.0, the
  borrow must be `'static`, and a shorter one fails at the caller with `E0597` or `E0521`. In
  exchange, a function that is generic over a tag and calls a slice getter through `UseField<Tag>`,
  or `UseFieldRef<Tag, _>`, declares `Tag: 'static`, or fails with `E0310`. See
  [functions and getters](functions-and-getters.md).
- **`cgp` v0.9.0:** the bound of a `#[cgp_type]` type may name `Self`, a supertrait's type, and a
  type that `#[use_type]` imports, and the type may be named like the trait in its bound. On v0.8.0,
  each fails with errors on the generated impls. For the first three, declare the trait with
  `#[cgp_component]` there and write its provider by hand. For the last, write the trait by its
  path. See [abstract types](abstract-types.md). The associated type of a `#[cgp_getter]` or a
  `#[cgp_auto_getter]` trait takes the same bounds. On v0.8.0, `#[cgp_getter]` refuses all of
  them, and `#[cgp_auto_getter]` refuses only the shared name. See
  [functions and getters](functions-and-getters.md#cgp_auto_getter). An associated type of a
  `#[blanket_trait]` trait may be named like the trait in its bound since v0.9.0 as well.
- **`cgp` v0.9.0:** an attribute works on a path of a type that `#[use_type]` imports, as on the
  array element `#[cfg(feature = "strict")] Quantity::ZERO`. On v0.8.0, the macro drops the
  attribute without an error, so the element stays. Put the attribute on a `let` or a block around
  the expression there. See [abstract types](abstract-types.md).
- **`cgp` v0.9.0:** `#[use_provider]` takes a comma-separated list, and a bound that binds an
  associated type or has a `for<'a>`. On v0.8.0, write one attribute for each provider, and put
  such a bound into the `where` clause. See [higher-order providers](higher-order-providers.md).
- **`cgp` v0.9.0:** a `new` table of `delegate_components!` takes a doc comment for its struct. On
  v0.8.0, the comment is rejected. See [wiring](wiring.md).
- **`cgp` v0.9.0:** a `for` loop in a wiring table wraps each value as it is written, as
  `@app.T: Wrapper<Provider>`, and takes a fixed provider. On v0.8.0, the wrapped form copies only
  the entries that have the wrapper already, and a fixed provider fails with `E0207`. See
  [namespaces](namespaces.md).
- **`cgp` v0.9.0:** in a `#[cgp_impl]` for a tuple, an array, or a reference, `Self::f()` calls the
  context's function. On v0.8.0, it calls the provider's own without an error, so write
  `<(u8, u8)>::f()`. See [components](components.md).
- **`cgp` v0.9.0:** a macro that names an item after a raw identifier drops the `r#`, so `#[cgp_fn]`
  on `fn r#type` gives `Type`. On v0.8.0, it panics unless the attribute names the trait. See
  [macro grammar](macro-grammar.md#function-getter-and-handler-macros).
- **`cgp` v0.9.0:** `#[prefix]` rejects a path that ends in the component's own marker, such as
  `@app.GreeterComponent`, since the macro adds the marker. On v0.8.0, the route holds it twice, so
  entries with a type argument are not found: write `#[prefix(@app in Ns)]`. See
  [namespaces](namespaces.md#attaching-components-and-joining-namespaces).
- **`cgp` v0.9.0:** a component's method may share its name with a method of another trait, such as
  `into` or a supertrait's method, and may have a type or const parameter that no argument mentions.
  On v0.8.0, the first fails with `E0034` and the second with `E0282` or `E0284`. See
  [components](components.md#how-the-two-traits-connect).
- **`cgp` v0.9.0:** `#[implicit(in foo)]` reads a field from the earlier argument `foo` instead of
  from the context, and `#[implicit(CloneField in foo)]` does so through a getter. The argument can
  be implicit itself, so reads form a chain. A function whose implicit arguments all name such a
  source may leave `self` out, and a mutable implicit argument may stand beside them. On v0.8.0,
  declare a getter trait on the argument's type, and give every function with implicit arguments a
  `self`. See [functions and getters](functions-and-getters.md#reading-from-another-argument).
- **`cgp` v0.9.0:** the variant derives reject a variant with named or several fields with a
  message that names the variant and the fix, as `Rect(Rect)`. On v0.8.0, the message reads
  “Expected variant to contain exactly one unnamed field, or no fields”. See
  [macro grammar](macro-grammar.md).
- **`cgp` v0.9.0:** `#[cgp_auto_dispatch]` generates its dispatch through `#[derive_dispatch]`'s
  walk, without the `Compute{Method}` computers. It accepts a method's type and const parameters
  and associated types on which every payload agrees, and lets two dispatch traits in one module
  share a method name. It rejects, with a message, `Self` outside the receiver and the trait's own
  associated types, and a trait without methods. On v0.8.0, a marker trait holds for an enum whose
  payloads do not implement it. A hidden lifetime fails only in a return type. The macro comes
  from `cgp_core`'s prelude and `cgp::prelude`, and no longer from `cgp_extra`'s. On v0.8.0, the
  macro generates a `Compute{Method}` computer per method and rejects method type and const
  parameters and associated types. See [handlers](handlers.md#dispatching-over-extensible-data).
- **`cgp` v0.9.0:** `#[async_trait]` allows the lint `async_fn_in_trait` and leaves each `async fn`
  as it is. On v0.8.0, it rewrites the method to return `impl Future`, and a default body then drops
  an argument written as `_` or as a pattern before it runs, so give such an argument a name.
- **`cgp` v0.9.0:** a `#[cgp_producer]` function that returns `Result<T, E>` fails with its `Err`
  from `try_compute` and `handle`. On v0.8.0, those members give the `Err` as a success,
  `Ok(Err(…))`.
  See [handlers](handlers.md#defining-handlers-from-functions).
- **`cgp` v0.9.0:** each entry of a promotion bundle, such as `PromoteComputer<P>`, starts from the
  member that the bundle is for, so a hand-written provider needs no wiring of its own. On v0.8.0,
  chain the single-step adapters. A `TryComputer` or `Handler` impl that `P` has beside that member
  no longer serves other entries, which changes a result without an error, so name the step, as
  `PromoteAsync<P>`. See [handlers](handlers.md#composing-and-promoting-with-handler-combinators).
- **`cgp` v0.9.0:** the `Result` monads are renamed after `Result`'s combinators, without aliases:
  `ErrMonadic`, `ErrMonadicTrans`, and `BindErr` become `AndThenMonadic`, `AndThenMonadicTrans`, and
  `AndThen`, and `OkMonadic`, `OkMonadicTrans`, and `BindOk` become `OrElseMonadic`,
  `OrElseMonadicTrans`, and `OrElse`, in the modules `monadic::and_then` and `monadic::or_else`.
  Each pipeline keeps its behavior. On v0.8.0, write the old names, from `monadic::err` and
  `monadic::ok`. See [handlers](handlers.md#composing-through-a-monad).
- **`cgp` v0.9.0:** `#[derive_dispatch]` on a component, with `#[dispatch]` on one argument or the
  receiver of each method, implements the provider trait for `UseDispatch<Inner>`, from
  `cgp::core::component`, which sends an extensible enum to the provider of its variant's payload.
  The handler traits with an input carry it. On v0.8.0, use a hand-written provider that matches
  the variants, a value matcher for `Computer` and `AsyncComputer`, or `#[cgp_auto_dispatch]` on a
  plain trait. See [wiring](wiring.md#dispatching-an-enum-on-its-variants).
- **`cgp` v0.9.0:** `#[derive_dyn_dispatch]` on a component, with `#[dispatch]` on one borrowed
  argument of each method, generates `DynDispatch{Provider}<Context>` and implements the provider
  trait for `UseDynDispatch`, from `cgp::core::component`. A context then wires a pointer such as
  `Box<dyn DynDispatchEncoder<App>>` like any other value type. `CanComputeRef` and
  `CanTryComputeRef` carry it. On v0.8.0, write a dyn-compatible trait by hand, and a provider for
  its `Box` that calls it. See [wiring](wiring.md#trait-objects-as-values).
- **`cgp` v0.9.0:** builder functions build a context field by field. `#[builder(field => method)]`
  on a `#[cgp_fn]` or a `pub` `#[cgp_module]` function generates a step that inserts the function's
  value into a partial record. `#[cgp_builder]` with `#[use_builder]` and `#[finalize]` chains steps
  into one. Each step's trait takes the marker `IsFieldBuilderStep<Tag>` or
  `IsRecordBuilderStep<Record>`, and each composite's `IsCompositeBuilderStep`, which hold for every
  type. The partial types of `CgpData`, `CgpRecord`, and `CgpVariant` forward every
  component to the type. A `#[cgp_fn]` argument may be any pattern, such as `mut steps: u32`. On
  v0.8.0, build a record with `build_field` calls or `BuildAndMergeOutputs`, and write a plain
  identifier for each argument. See [extensible data](extensible-data.md#builder-functions).
- **`cgp` v0.9.0:** a bare owned `#[implicit]` argument copies its field through `CopyField` and
  requires the context's concrete field type to be `Copy`. `#[implicit(CloneField)]` opts into a
  clone. `#[implicit(GetterType)]` names a getter over `ValueGetter` for owned values or
  `FieldGetter` for a `&T`, with no conversion. Getter traits' owned returns copy through
  `copy_value` and require `Copy`. On v0.8.0, owned implicit arguments and getter returns cloned.
  Replace a non-`Copy` owned implicit read with `#[implicit(CloneField)]`, a borrow such as `&str` or
  `&[T]`, or a `&T` argument. Replace a non-`Copy` getter return with `&T`. See [functions and
  getters](functions-and-getters.md#implicit-arguments).
- **`cgp` v0.9.0:** `#[derive_dyn]` on a component generates a dyn-compatible trait,
  `Dyn{Provider}<Context>`, its impl for `AsDyn<P>`, the value form of every provider, and a
  `UseDyn<Tag>` provider that calls the value stored in a context field, so a context chooses the
  provider at runtime. Both types come from `cgp::core::component`. On v0.8.0, a hand-written
  provider matches on an enum or calls a `dyn Trait` field. See
  [wiring](wiring.md#choosing-a-provider-at-runtime).
- **`cgp` v0.9.0:** `#[cgp_module]` turns an inline module into one blanket trait, whose methods are
  the module's public functions and whose associated types are its public structs, enums, and type
  aliases, emitted over the context's abstract types. `#[generics]` gives the traits parameters, and
  `#[bounds]` declares a type's associated-type bounds; every type of a generic module takes the
  context and every module generic. `#[use_type(Trait.{open Name})]` imports such a type pinned to
  the module's alias, with the trait's and the type's own arguments, so the item builds and reads
  the struct. On v0.8.0, write a `#[cgp_fn]` per function. See [functions and
  getters](functions-and-getters.md#cgp_module) and [abstract
  types](abstract-types.md#importing-a-module-type).
- **`cgp` v0.9.0:** `CanLog`, `CanLogWithContext`, and `CanFilterLog` log through a context's
  wiring per level, at paths under `@cgp.core.log` in `DefaultNamespace`, and `#[handle_log]`'s
  magic macros, `log_trace!` to `log_error!` and `log_any_level!`, write their calls in
  `#[cgp_fn]`, `#[cgp_impl]`, and `#[cgp_module]`. The `tracing`, `log`, and `slog` backends are
  separate crates, each with an aggregate provider. On v0.8.0, CGP lacks logging components. See
  [logging](logging.md).
- **`cgp` v0.9.0:** each error backend's `UseAnyhowError`, `UseEyreError`, or `UseBoxedStdError`
  is an aggregate provider for every error component under `@cgp.core.error`, and the type
  providers those names denoted are `UseAnyhowErrorType`, `UseEyreErrorType`, and
  `UseBoxedStdErrorType`. On v0.8.0, the names are the type providers. See
  [error backends](error-backends.md#wiring-a-backend).
- **`cgp` v0.9.0:** `CanRaiseErrorWithContext` and `CanWrapErrorWithContext` raise and wrap for a
  call made with a receiver, and `RaiseErrorWithoutContext`, `WrapErrorWithoutContext`, and each
  raiser and wrapper that CGP and its backends provide forward them to the plain components. On
  v0.8.0, only `CanRaiseError` and `CanWrapError` exist. See [error
  handling](error-handling.md#canraiseerror-and-canwraperror).
- **`cgp` v0.9.0:** in `DefaultNamespace`, the components that raise errors stand at
  `@cgp.core.error.raiser` and those that wrap at `@cgp.core.error.wrapper`. On v0.8.0, they stand
  at `@cgp.core.error`, as `@cgp.core.error.ErrorRaiserComponent.String`. An old path compiles on
  v0.9.0 and is never read, so whatever raises or wraps through it fails instead. See [error
  backends](error-backends.md#wiring-a-backend).
- **`cgp` v0.9.0:** `#[handle_error]` and its magic methods raise and wrap errors in `#[cgp_fn]`,
  `#[cgp_impl]`, and `#[cgp_module]`, through the components with a context in a function with a
  receiver, and a formatted message is a `FormattedArguments`, in the prelude. The backends'
  standard-error providers and `DisplayError` serve the message through the kind traits
  `ErrorImplKind` and `DisplayImplKind`. On v0.8.0, use `.map_err(Self::raise_error)` with
  `#[uses(CanRaiseError<…>)]`. See [error
  handling](error-handling.md#handle_error-and-its-magic-methods).
