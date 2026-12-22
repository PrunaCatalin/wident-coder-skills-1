---
name: laravel-rust
description: Write idiomatic Laravel for Rust application code — models, migrations, handlers, validation, queues, tests, and frontend — avoiding the framework traps that cost compile cycles, and keeping dependencies audit-clean.
---

# Laravel for Rust

Write application code for a Laravel for Rust monolith: Rust handlers with an
Inertia + React + TypeScript frontend, models and migrations, queued jobs and
durable workflows, and feature tests. The framework is `laravel-rust`; its
conventions resemble Laravel PHP's, but the Rust API differs enough that guessing
from Laravel PHP or another Rust framework produces code that does not compile.

This skill collects the traps that cost real compile cycles in practice and the
conventions that keep a codebase consistent. It does not replace the framework's
own documentation — read that first for any API this skill does not mention.

## Before you write code

1. **Read the installed framework docs, not your memory.** The `laravel-rust`
   crate bundles the complete Markdown guides for the exact version in
   `Cargo.lock`. Locate them (an app ships
   `.agents/skills/writing-laravel-rust-apps/scripts/docs-path.mjs`) and open the
   guide for the feature you are touching. Never guess a Laravel for Rust API from
   Laravel PHP, Axum, Actix, or Rails.
2. **Check sibling files.** Match the naming, structure, and idioms already in the
   repository. A second way to do the same job is worse than either way alone.
3. **Read the project rules.** Many repositories carry committed, area-grouped
   rules under `.ai/rules/` with an `index.md` mapping file globs to rule files.
   Open the index, read every rule whose globs cover the paths in scope, and
   `grep -rin '<keyword>' .ai/rules` for what a glob match misses. Those rules
   hold the project's settled decisions and its own traps.

## Modules must be declared

Laravel discovers `#[job]`, `#[workflow]`, `#[listener]`, `#[command]`, and
`#[schedule::tasks]` only in modules Rust compiles. A file with no `mod` line is
skipped silently — no warning, no error, the job simply never runs. Declare every
new module in `src/lib.rs` or its parent `mod.rs`.

## Input structs

- `#[laravel::input]` comes **before** `#[validate(..)]`. In the other order the
  validation attribute resolves against the wrong macro and the build fails.
- `#[laravel::input(fills = Model)]` does not compile when the model carries
  `BelongsTo` relations. Use plain `#[laravel::input]` and assign fields
  explicitly.
- Query-string input uses `#[laravel::query]` with `Query<T>`, never
  `#[laravel::input]` with `Valid<T>`. Query structs take no form authorization
  attribute.
- Query structs are **lenient**: a value that fails validation falls back to the
  field's default rather than returning 422. Validate the value in the service or
  handler where a meaningful failure (404, 422) belongs.
- `Valid<T>` consumes the request body, so it goes last in the parameter list. Use
  `ValidRequest<T>` when the handler also needs `Request`.

## Models, columns, and relations

- `#[model]` already derives `Clone`, `Debug`, and `Serialize`. Deriving them
  again is a compile error.
- An enum column derives `Clone, Copy, Debug, PartialEq, Serialize, Deserialize,
  Enum`, with `#[serde(rename_all = "snake_case")]`. Import `Enum` from
  `laravel::prelude` and the two serde traits from `serde`.
- A nullable foreign key is `BelongsTo<Option<User>>`, not `BelongsTo<User>`.
- Relationships are never lazy-loaded. Eager load with `.with(...)`; nested loads
  chain — `Partner::contracts.with(Contract::plan)`. The tuple form
  `(A::rel, B::rel)` takes only relations of the same model.
- Do not import from `crate::models` the type you are defining in that same file.
- Money is `laravel::numeric::Decimal`, built with `Decimal::from(1500)`.
- Read the clock through `laravel::now()` and `laravel::time::today()`, never
  `SystemTime::now()`, so tests can travel time. `Date::plus` lives on the `Dates`
  trait; spans come from `ToSpan` (`365.days()`).

## Schema and migrations

- `schema().alter("table", ..)` modifies a table; there is no `schema().table(..)`.
- Column length is a method, not an argument: `table.string("code").length(2)`.
- On MySQL and MariaDB, DDL commits implicitly — keep one table change per
  migration file.
- Migrations are forward-only. Before deploy you may edit an unshipped migration
  and rebuild with `laravel migrate:fresh`.
- Framework-managed tables come from macros (`laravel::queue::tables!()`,
  `laravel::session::table!()`, `laravel::cache::tables!()`) rather than
  hand-written schema.

## Handlers and responses

- `Section<T>` — a configuration section — is injected as a plain parameter:
  `fn show(anaf: Section<Anaf>)`. It is not a tuple-destructured extractor.
- `laravel::abort(404)` returns an `Error`. In a `Result` arm write
  `Err(laravel::abort(404))`; `.into()` is a useless conversion clippy rejects.
- `Json` always takes its payload type: `Json<AnafCompany>`.
- Authorize explicitly. Authentication is not authorization, and validation is not
  authorization. Prefer 404 over 403 where revealing a record's existence would
  leak information across tenants.

## Queues and HTTP

- Jobs store owned values or ids, never borrowed references.
- In tests, jobs run on the `sync` connection unless you `queue::fake()`. A
  dispatch test needs the fake to observe the push.
- `client::fake()` takes no closure. Build responses with
  `.with("host/*", body)` and bind the returned fake to a named binding — dropping
  it restores real network requests, and clippy flags the unused handle.
- `#[serde(default)]` on a struct requires `derive(Default)`.
- Third-party JSON in camelCase maps to Rust `snake_case` fields with
  `#[serde(rename = "codPostal")]`; without it you collect a wall of
  `non_snake_case` warnings.

## Tests

Feature tests drive the real route, middleware, and policy stack:

```rust
#[laravel::test]
async fn a_partner_cannot_open_admin_pages(app: Application) -> laravel::Result<()> {
    let partner = app::models::User::factory().create().await?;

    app.get("/clients").acting_as(&partner).await.assert_not_found();

    Ok(())
}
```

- `acting_as` needs the user created, so the test returns `laravel::Result<()>`.
- A factory `#[belongs_to]` parent is overridden inside `create!`, not through
  `.state(..)`: `create!(Rule::factory() { partner: &partner, .. })`. A `state`
  closure that captures must be `move`.
- Cover the changed behaviour and its important failure modes — the authorization
  boundary, the fallback path, one happy path. Do not test framework behaviour
  itself, and do not write throwaway verification scripts when a test proves it.

## Dependencies

Do not add or change a dependency without approval. When one is added, both
audits must come back clean before the change is finished:

```sh
npm audit      # JavaScript — must report 0 vulnerabilities
cargo audit    # Rust — must report 0 known advisories
```

If an advisory has no fix, do not ship the dependency — write the code locally.
Prefer fewer established packages over several narrow ones, and enable only the
Cargo features the application uses.

## Frontend (Inertia + React)

- Compose the project's UI components rather than hand-rolling elements, and take
  colours from the theme rather than inline hex values, so the theme stays in one
  place.
- One `useForm` per form; submit through `post(url, { onSuccess })` and clear with
  `reset()`. `setData` takes an object, not an updater callback.
- Pre-populate a form from a lookup only into fields the user left empty, so a
  manual entry is never overwritten.
- A change the user cannot see may need `npm run build` or `npm run dev`. Say so
  rather than assuming the change failed.

## Finishing a change

Run the checks that cover it: `cargo fmt`, `cargo clippy --all-targets`,
`cargo test`, `npm run types:check`, and — when dependencies changed — both
audits. Pure copy, styling, and layout changes still need `npm run types:check`.
Report what you ran and what it said.