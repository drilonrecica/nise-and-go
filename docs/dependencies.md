# Dependency Allowlist

This page is the first dependency allowlist for Nise (see
[ADR 0008](adr/0008-toolchain-and-dependencies.md)). It governs code Nise
itself maintains: `cmd/`, `internal/`, `runtime/`, and `modules/`. It does not
govern application code an owner writes after generation — see
[repository layout](repository-layout.md) for that boundary. An application
owner may add any dependency they like; the Nise allowlist governs what Nise
itself maintains and what Nise generates by default, and nothing more.

## The rule

- Standard library first. A dependency is added only when it provides a
  specific, documented benefit the standard library cannot provide at
  reasonable effort.
- Convenience wrappers over trivial standard-library behavior are rejected,
  regardless of popularity.
- For M0, M1, and M2 the target is **zero runtime dependencies**:
  `cmd/`, `internal/`, and `runtime/` compile against the Go standard library
  only. Tool-only dependencies (linters, generators) are allowed through
  `go.mod` `tool` directives and are not runtime dependencies.
- Nise does not use a CLI framework (no cobra, urfave/cli, or kong). Command
  dispatch is hand-written over the standard library's `flag` package.

## Process

- **Adding** a framework dependency requires an entry in the table below
  (import path, layer, reason, removal condition) plus a line in the commit
  message that adds it, naming the dependency and the reason.
- **Removing** a dependency requires the same: update this page and say so in
  the commit message.
- A dependency change is a Critical review finding if this page was not
  updated in the same change.

## Currently allowed dependencies (Nise-maintained code)

The table records the dependency graph Nise itself maintains. Generated
applications have their separate allowlist below.

| Import path | Layer | Why it is allowed | What would remove it |
|---|---|---|---|
| `github.com/sqlc-dev/sqlc/cmd/sqlc` | Framework tool (`tool` directive) | Generates type-safe Go from SQL for the generated application's data layer. sqlc is the database default: queries are handwritten SQL colocated with the feature that owns them, and sqlc generates the typed Go for them, so there is no ORM, query builder, or schema DSL between the application and its SQL. Never imported by `runtime/`, `internal/`, or `cmd/` — invoked only as `go tool sqlc`. | Nise stops using sqlc as the generated-application query generator. |
| `github.com/pressly/goose/v3/cmd/goose` | Framework tool (`tool` directive) | Runs and generates handwritten SQL migrations. goose is the migration runner because migrations are primarily handwritten SQL, embedded in the application binary while staying readable SQL in the repository, and applied as an explicit deployment step rather than on startup. Never imported by `runtime/`, `internal/`, or `cmd/` — invoked only as `go tool goose`. | Nise stops using goose as the migration runner. |
| `github.com/oapi-codegen/oapi-codegen/v2/cmd/oapi-codegen` | Framework tool (`tool` directive) | Generates strict chi server bindings from the authoritative OpenAPI document. Never imported by `runtime/`, `internal/`, or `cmd/` — invoked only as `go tool oapi-codegen`. | Nise stops treating OpenAPI as authoritative for generated server code. |
| `golang.org/x/crypto/argon2` (`v0.59.0`) | Framework runtime (`runtime/password` only) | Argon2id is not in the Go standard library, and a hand-written password KDF is exactly the class of code this project must not contain. `golang.org/x/crypto` is maintained by the Go team, was already in the module graph as a transitive dependency, and is imported by exactly one package. Nothing else in `runtime/` imports it. | The standard library gains Argon2id, or Nise stops using Argon2id for password hashing. |

The remaining 101 entries in `go.mod`'s `require (... // indirect)` block
are transitive dependencies of the three tools above (for example
`github.com/jackc/pgx/v5`, `google.golang.org/grpc`, `modernc.org/sqlite`),
pulled in because `go mod tidy` records a tool's full build graph. They are
not individually vetted or imported by Nise-maintained packages; they exist
solely so `go build ./...` and `go tool <name>` can build the pinned tool
binaries reproducibly. `golangci-lint` was evaluated as a fourth `tool`
directive and rejected because of the dependency-graph weight it would add;
see [toolchain.md](toolchain.md) for the measured evidence and the version-
pin alternative used instead.

**Framework runtime layer:** `golang.org/x/crypto/argon2`, imported by
`runtime/password` and by nothing else. Zero runtime dependencies was the
explicit target for M0, M1, and M2 and was met; M5 spends it exactly once, on
the one primitive the standard library does not provide and that must not be
written by hand. Every other `runtime/` package still compiles against the
standard library alone.

**Framework tool layer:** the three `tool` directives listed above, plus
`golangci-lint` pinned by version rather than by `tool` directive.

## Generated-application allowlist

This is the dependency set Nise generates into a new project's `go.mod` and
`package.json`. It governs generated and Nise-maintained templates, not ad hoc
application choices: an application owner may add further dependencies
directly, and the Nise allowlist does not gate them. That is deliberate — a
generated application is an ordinary Go and Svelte project its owner is
expected to be able to change, extend, and eventually detach from Nise
entirely.

Versions are not recorded here where this task has not verified a released
version; those entries name the package only.

### Go (generated application)

| Import path | Why it is allowed |
|---|---|
| `github.com/go-chi/chi/v5` | The HTTP router. The V1 profile is Go + chi + PostgreSQL + SvelteKit; chi is a `net/http`-compatible router, so generated handlers stay ordinary `http.Handler`s and the middleware chain stays readable in application code. |
| `github.com/jackc/pgx/v5` (`v5.13.0`) | The PostgreSQL driver and pool underlying sqlc-generated code. It is also the documented escape hatch: exceptional bulk operations, PostgreSQL-specific behavior, and carefully optimized paths may use pgx directly, keeping the application's own transaction boundaries. The generated pool pins explicit limits rather than accepting pgx's CPU-dependent maximum. |
| `github.com/pressly/goose/v3` (`v3.30.2`, runtime plus generated-project `tool` directive) | Loads readable embedded SQL migrations through an instance-scoped provider. The generated migrator disables Goose's package-global registry, owns a dedicated pgx `database/sql` connection, and serializes explicit migration runs with PostgreSQL advisory locking. |
| `github.com/sqlc-dev/sqlc/cmd/sqlc` (`v1.31.1`, generated-project `tool` directive) | Generates each feature's typed `store/` package from its handwritten SQL and feature-local config. Generated commands pass `--no-remote`; no hosted sqlc service is required. |
| `github.com/oapi-codegen/oapi-codegen/v2/cmd/oapi-codegen` (`v2.9.0`, generated-project `tool` directive) | Generates checked-in strict chi bindings from `api/openapi.yaml`. The application-owned config enables models, chi server, and strict server only; `make api-check` proves the output byte-for-byte without mutating it. |
| `github.com/oapi-codegen/runtime` (`v1.9.1`) | The small runtime the generated bindings import to bind path and query parameters. It is not a framework choice: it is what the pinned generator's own output requires, and it enters the generated `go.mod` for the same reason that output does. It arrived with the first operation carrying a path parameter. |
| `golang.org/x/crypto` (`v0.59.0`) | Reached through `runtime/password`, which is where the generated application's Argon2id hashing lives. The application does not import it directly. |
| `github.com/riverqueue/river` (`v0.51.2`) | The background-job runner, used transactionally through pgx. Jobs are PostgreSQL-backed so a job can be enqueued in the same transaction as the business change that requires it — which is why there is no separate message broker in the denylist below. It adds no process to operate: the queue is the database the application already depends on. |
| `github.com/riverqueue/river/riverdriver` (`v0.51.2`) | River's storage-neutral driver interface. It enters the generated `go.mod` because the client's type parameter is spelled in terms of it; nothing generated imports it directly. |
| `github.com/riverqueue/river/riverdriver/riverpgxv5` (`v0.51.2`) | The pgx v5 implementation of that interface, which is what makes the job client share the application's own pool and its own transactions. Released in lockstep with River itself and only compatible in matched sets, so all three carry one pinned version. |
| `crypto/hmac`, `crypto/sha256`, `net/http` (standard library) | AWS Signature Version 4 and the S3 client, in `internal/platform/storage`. The alternative is the AWS SDK: a very large amount of generated code, a credential chain, retry middleware, and a plugin interface, for four HTTP verbs. The algorithm is specified precisely and does not change, and it is verified against a real S3-compatible service rather than only against itself. |
| `net/smtp` (standard library) | The SMTP client behind `internal/platform/mail`. It is frozen rather than actively developed, and that is acceptable here: SMTP is likewise frozen, the package covers STARTTLS, implicit TLS, and AUTH, and the alternative is a dependency for a protocol whose whole client fits in one file. What it does not do — dot stuffing aside — is handled in this repository's own code, with tests asserting the bytes on the wire. |
| sqlc-generated query code | Output of `sqlc generate`; tool-owned complete `store/` directories, checked in and never hand-edited. |
| goose migration files and runtime support | Handwritten SQL migrations run by Goose v3.30.2, embedded in the binary and applied as an explicit deployment step. |
| oapi-codegen-generated server code | Complete output of pinned oapi-codegen from the authoritative OpenAPI document; Nise/tool-owned under `openapigen/`, checked in. |

Version numbers remain omitted only for dependencies whose implementing task
has not yet pinned and verified a released tag.

### Container base images (generated application)

Pinned by digest as well as tag, because a tag moves and an image nobody can
rebuild is one nobody can audit after an advisory. Bumping one is a deliberate
edit to `internal/generator/versions.go`, with the digest resolved by
`docker buildx imagetools inspect <image>:<tag>`.

| Image | Why it is allowed |
|---|---|
| `node:26-trixie-slim` | Builds the frontend. Slim rather than full, because the build needs a package manager and nothing else. Node 26 no longer bundles Corepack, so the stage installs a pinned one (`corepack@0.36.0`) before activating pnpm. Present only in a build stage; nothing from it ships. |
| `golang:1.27.4` | Builds the binary, with `CGO_ENABLED=0` so the result is static and `GOTOOLCHAIN=local` so the build cannot fetch a different Go than the image has. Build stage only. |
| `gcr.io/distroless/static-debian13:nonroot` | The runtime. It carries no shell, no package manager, and no libc — so the attack surface of the running container is the application binary and the kernel. `nonroot` rather than the default, because an image that runs as root unless configured otherwise eventually runs as root. |

### Frontend (generated application)

Generated `package.json` pins every dependency exactly. Versions are shown
below where the implementing task has also exercised that exact pair in a
clean install; the remaining planned packages are named without one.

| Package | Why it is allowed |
|---|---|
| `@sveltejs/kit` (`3.4.1`), `svelte` (`5.60.0`) | The generated frontend framework, on Svelte 5 runes only. The authenticated application is embedded in the Go binary, so it ships as one artifact; protected routes are never prerendered and universal `load` functions run in the browser. |
| `@sveltejs/adapter-static` (`4.0.1`) | The adapter that makes the above a directory of files rather than a server. There is one server in this architecture and it is written in Go; an adapter that needed Node in production would add a second process to operate for no capability the application uses. |
| `@sveltejs/vite-plugin-svelte` (`7.3.2`), `vite` (`8.4.1`) | The compiler plugin and the bundler SvelteKit is built on. Neither is a separate choice — they are what the framework above requires — and both are pinned rather than floated so two builds of one commit produce the same bundle. |
| `tailwindcss` (`4.3.5`), `@tailwindcss/vite` (`4.3.5`) | The generated styling system and its bundler plugin. Its output is an external stylesheet, which is what lets the Content Security Policy keep `style-src` free of `'unsafe-inline'` ([ADR 0013](adr/0013-security-headers-and-csp.md)). Released in lockstep, so both carry one pin. |
| `svelte-check` (`4.7.9`) | Type-checks Svelte components, which `tsc` alone does not: the types inside a `.svelte` file are not TypeScript the compiler can see. Part of `pnpm check`, and a build tool — nothing from it ships. |
| `@biomejs/biome` (`2.6.9`) | Linting and formatting for the frontend, in one tool rather than the customary two plus a plugin to make them agree. A test and build dependency; see [linting](linting.md). |
| `@playwright/test` (`1.65.2`) | The end-to-end test runner, pinned in lockstep with the `playwright` driver below so a project cannot end up running one version against another. |
| Valibot | Frontend form validation and ergonomics, paired with the generated API client. Go remains authoritative: this is for the user's benefit in the browser, never the security boundary. |
| TanStack Table | The table primitive. It is wrapped behind Nise-owned Svelte 5 components rather than exposed directly, so a generated resource table has one shape an application can read and edit. |
| `@inlang/paraglide-js` (`3.2.2`) | Compile-time internationalization: `messages/*.json` compile to modules under `src/lib/paraglide/`, so a missing message is a build error rather than a key rendered raw, and a message nothing imports is not in the bundle. It is a build tool — nothing from it ships except the messages the application actually used. The URL strategy is deliberately off: this is one single-page application served from one path, and a locale segment would mean every route existed once per language. `disableAsyncLocalStorage` is on, because the generated server helper otherwise imports `node:async_hooks`, which a browser bundle has no use for. The message-format plugin is a pinned devDependency resolved from `node_modules`, deliberately not the CDN URL inlang's documentation uses: a build step that fetches an unpinned script from a content delivery network is a supply-chain surface, and a lockfile entry is not. |
| `@inlang/plugin-message-format` (`4.6.2`) | The inlang plugin that reads `messages/*.json`. Present so the settings file can name a local path instead of a CDN URL; see the row above. |
| openapi-typescript (`7.13.0`) | Generates checked-in frontend path/operation types from the same authoritative OpenAPI document as the Go server. Its own non-mutating `--check` gate prevents drift. The client is application-owned and adds no runtime client framework. |
| TypeScript (`6.0.3`) | Type-checks the generated frontend and client. SvelteKit 3 requires TypeScript 6. openapi-typescript 7.13.0 still declares a `^5.x` peer, so pnpm reports the pairing as a peer mismatch; the schema it generates and its `--check` gate were verified unchanged under 6.0.3. TypeScript 7 is not used: svelte-check does not support it. |
| Vitest (`5.1.2`) | Runs the initial Node-only typed-client unit contract on Node 26. Browser component coverage remains a separate M6 addition. |
| `playwright` (`1.65.2`) | The browser driver behind both the component suite's browser mode and the end-to-end suite. One pin for both, so a project cannot end up driving two different browsers. End-to-end tests are the slowest and most brittle layer, so they cover journeys, not coverage. |
| `@vitest/browser` (`5.1.2`), `@vitest/browser-playwright` (`5.1.2`), `vitest-browser-svelte` (`3.1.0`) | Vitest's browser mode and the renderer that mounts a Svelte 5 component inside it. Components are tested in a real browser because a component's contract is what a browser does with it — focus order, the top layer, the accessibility tree — and a simulated DOM answers several of those differently from every real browser. |
| `axe-core` (`4.14.1`) | The accessibility rule engine the component suite asserts against, over the WCAG 2.0/2.1/2.2 A and AA rule sets. A test dependency: nothing from it ships. |

The generated `package.json` separates the two, and the `dependencies` block —
what actually ships in the bundle — is deliberately short. A Nise test pins it
as a closed list, because "what is in the bundle" is the number that gets away
from a project one convenience at a time.

| Bundled package | Why it ships |
|---|---|
| `valibot` (`1.5.0`) | Form validation in the browser, so somebody typing an address without an "@" is told before they wait for a round trip. It is a courtesy and never a boundary: the server's strict decoding is authoritative, and `src/lib/forms.svelte.ts` says so. Chosen over Zod for size, since this one does ship to every visitor. |
| `@tanstack/table-core` (`8.21.3`) | The column model behind `DataTable.svelte`: accessors, header groups, and cells. Sorting, filtering, and paging are the server's and every `manual*` option is on, so the table renders the page it was given and never reorders a row behind the API's back. The 8.x line rather than 9.x: 9's core delegates reactivity to a per-framework adapter feature, and constructing a table without one throws — verified — so 9 is unusable from a framework-agnostic Svelte wrapper until a Svelte adapter exists. |

Everything else the file pins is a build or test tool.

### Rejected for the generated frontend

| Package | Why it is not there |
|---|---|
| `bits-ui`, `shadcn-svelte` | The curated component set is application-owned Svelte rather than a wrapper over a headless library. [ADR 0013](adr/0013-security-headers-and-csp.md)'s policy has no `style-src-attr 'unsafe-inline'`, and a floating element positioned through a `style` attribute — which is what every Floating UI integration writes — is blocked by it. Taking the dependency would mean either weakening the policy or auditing somebody else's rendering internals on every upgrade. See [ADR 0025](adr/0025-owned-ui-primitives.md). |
| An icon package | An icon is path data on a 24×24 grid; the set stays as small as the application needs. |
| A CSS-class utility (`clsx`, `tailwind-merge`) | Template literals and Svelte's `class:` directive cover what the components do. |

## Denylist

These are explicitly rejected for Nise-maintained code and for what Nise
generates by default. An application
owner remains free to add any of these to their own generated project.

- No generic cache abstraction (for example a Redis-backed cache layer as a
  framework default).
- No message broker (jobs run transactionally through PostgreSQL/River, not
  a separate broker).
- No runtime plugin system or dynamic generator/template overlay API in V1.
- No reflection-based dependency-injection container or service locator.
- No schema DSL or ORM (sqlc generates from SQL; no query-builder or
  active-record layer).
- No mandatory OpenTelemetry collector (tracing is optional, not a required
  dependency).
- No CLI framework (no cobra, urfave/cli, or kong; hand-written `flag`
  dispatch).
- No AI/BYOK/model-provider SDK anywhere in Nise.

## Verification

`go mod verify` reports `all modules verified` for every dependency
currently recorded in `go.sum` (see the report for this task for the exact
command output).
