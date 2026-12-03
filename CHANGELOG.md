# Changelog

All notable released changes will be documented here.

The format is based on Keep a Changelog. Tags use semantic-versioning format from the first release; compatibility guarantees begin at `1.0`. During `0.x`, breaking changes are allowed and must include migration notes.

## Unreleased

### Added

- Initial public project documentation.
- Add the public `runtime/transaction` package and generated pgx/sqlc wiring
  for use-case-owned business transactions.
- Add the public `runtime/pagination` package: authenticated, versioned,
  query-bound cursor tokens with key rotation, and strict `limit`/`after`/
  `before` parsing. Generated applications gain the `CursorPage` OpenAPI
  contract, the `CURSOR_SIGNING_KEY`, `CURSOR_RETIRED_KEYS`, and `CURSOR_TTL`
  settings, and `invalid_pagination`/`cursor_expired` Problem types.
- Add explicit offset reporting pagination: a separate `ReportPage`
  page/size/total contract with overflow-safe parsing, a configurable offset
  ceiling, and the `report_too_deep` Problem type. It cannot be combined with
  cursor parameters.
- Add idempotency for sensitive commands: an `idempotency_keys` migration and a
  transaction-owned executor that records a response in the same transaction as
  the command, replays it byte-for-byte on retry, resolves concurrent attempts
  with an advisory lock, refuses a key reused for a different request, and
  expires records on a bounded sweep. Adds the `invalid_idempotency_key`,
  `idempotency_conflict`, and `idempotency_key_reuse` Problem types.

- Add the public `runtime/password` package: Argon2id hashing in the standard
  PHC encoding, versioned parameter sets with rehash detection and explicit
  retirement, constant-cost dummy verification for the unknown-account path,
  and a parameter benchmark. Generated applications gain an application-owned
  parameter history in `internal/platform/passwords` and a
  `<app> password benchmark` command. Adds `golang.org/x/crypto` as the first
  and only `runtime/` dependency outside the standard library.

- Add the public `runtime/session` package and the generated `auth` feature:
  opaque 32-byte session tokens stored only as SHA-256 digests, an absolute
  deadline fixed at issue, a bounded idle-window touch, revocation with a
  recorded reason, and a bounded expiry sweep. Adds the `users` and `sessions`
  migration and the first feature-colocated sqlc store.
- Add `session.CookiePolicy`. Development uses the same `__Host-`, `Secure`,
  `HttpOnly`, `SameSite=Lax` cookie as production, because `http://localhost` is
  a secure context; the single escape hatch for a non-localhost development
  origin drops the prefix and `Secure` together and cannot be used in
  production (ADR 0018).
- Add `internal/platform/httpauth`: the session cookie boundary and a resolver
  middleware that attaches a request-scoped identity without ever rejecting a
  request, clears a credential that did not resolve, and logs the refusal reason
  but never the credential. Adds the `SESSION_IDLE_TIMEOUT`,
  `SESSION_ABSOLUTE_TIMEOUT`, `SESSION_TOUCH_INTERVAL`, `SESSION_COOKIE_NAME`,
  and `SESSION_COOKIE_INSECURE` settings.
- Add the public `runtime/forwarded` package and the `TRUSTED_PROXY_COUNT` and
  `TRUSTED_PROXY_NETWORKS` settings. A declared hop count is read from the right
  of `X-Forwarded-For`, so a client-forged prefix is never read; an optional
  peer-network allowlist gates who may be a proxy; both default to trusting
  nothing, and `TRUST_PROXY_HEADERS` without a declared proxy now fails startup
  (ADR 0019).
- Add session-bound CSRF protection with Origin and Fetch Metadata checks. The
  anti-forgery token is derived from the session token itself, so it needs no
  server key, no stored column, and no lifetime of its own; it is delivered in a
  script-readable cookie beside the session and echoed in `X-CSRF-Token`.
  Unauthenticated state changes are covered by the Origin and Fetch Metadata
  layers. Adds `ALLOWED_ORIGINS` and the `cross_site_request` Problem type.
- Add the append-only audit log: an `audit_events` migration, a recorder that
  can append inside a caller's transaction so a change and its record commit
  together, a filtered newest-first query API paged on `(occurred_at, id)`, and
  a retention sweep that refuses any window shorter than 30 days. Detail keys
  the logger would redact are refused rather than redacted.
- Add `logging.IsSensitiveKey`, so a second store of structured data can refuse
  what the logger would redact using that rule rather than a copy of it.
- Add the public `runtime/authz` package: permissions, role bundles, and a
  closed catalog that refuses a role bundling an undeclared permission. There
  are no wildcards, nothing lets a check ask about a role, and an account with
  no roles holds nothing. Generated applications gain an application-owned
  permission catalog, a `user_roles` migration, and grant, revoke, resolve, and
  role-holder use cases.
- Add default-deny use-case authorization: `authorization.Require` takes a
  request context rather than a permission set, denies on every unresolved path,
  and a resolution failure produces empty authority rather than an error.
  Authority is resolved once per request by middleware that never rejects.
  Role changes, account status changes, and reading the audit log are now
  enforced in their use cases. Adds the `permission_denied` Problem type.
- Add local known-compromised password refusal: `password.Compromised` and an
  embedded list of the passwords at the top of every credential-stuffing list,
  checked offline. Nise ships no remote checker (ADR 0020).
- Add the login use case: one generic failure for every reason, an Argon2
  evaluation on every failure path including the unknown-address one, a status
  check that runs after verification so its cost cannot be timed, transparent
  rehash-on-login when a record was written under superseded parameters, and
  password change and set paths that end other sessions. Adds a length-only
  password policy with the local compromised check and an
  address-derivation refusal.
- Add invitation-controlled enrollment: an `invitations` migration storing only
  the token digest, creation validated against the role catalog and refused for
  addresses that already have an account, one outstanding invitation per
  address, acceptance in a single locked transaction so concurrent follows of
  one link create exactly one account, one indistinguishable error for every
  unusable invitation, a bounded expiry sweep that keeps accepted records, and
  an `<app> admin bootstrap` command that works only on an empty directory and
  withdraws earlier links when rerun.
- Add session rotation: a new token for the same session, ending the old one in
  the same transaction and copying the absolute deadline rather than recomputing
  it, so repeated rotation cannot become an unbounded session. A password change
  now rotates the session that made it. Adds `RevokeForAccount` for ending
  another account's sessions, which requires `sessions.revoke`.
- Add authentication throttling and audit events. Two PostgreSQL-backed buckets
  — per address and per client — are checked before any password hashing, both
  are always counted, a refused attempt still costs a slot, and subjects are
  stored as digests so the table is not a list of attempted addresses. Every
  attempt is audited, with denials as a separate action carrying the reason. The
  throttle and the audit recorder are required constructor arguments of the
  login use case rather than optional ones. Adds
  `LOGIN_ATTEMPTS_PER_ADDRESS`, `LOGIN_ATTEMPTS_PER_CLIENT`, and
  `LOGIN_THROTTLE_WINDOW`.
- Add reauthentication for sensitive actions. `runtime/session` gains
  `Freshness` and a per-session `ProvenAt`; generated applications gain
  `internal/platform/reauth`, a closed matrix declaring `roles.grant` (5
  minutes), `users.enable` (15 minutes), and `invitations.create` (15 minutes).
  A proof is required only for actions that create or widen access — withdrawal
  is never gated, because it is the response to a compromise — and changing a
  password records a proof rather than asking for one. The proof is stored on
  the session, so proving yourself in one browser leaves another machine's
  session as stale as it was; it is carried across rotation and extends no
  deadline. An action the matrix does not declare is refused rather than
  allowed. `Credentials.Reauthenticate` takes no account identifier, shares the
  sign-in throttle, and audits `session.reauthenticated` and
  `session.reauthentication_denied`.
- Add the optional `totp` compile-time module (`nise new --module totp`): the
  framework's `modules/totp` package (RFC 6238 codes verified against the
  published test vectors, and recovery codes), an `internal/features/mfa`
  feature, and the `00009_totp.sql` migration. A correct password now produces a
  single-use challenge rather than a session; the session is issued only when
  the second step completes. An accepted code's step is stored so the same
  digits cannot be used twice, a wrong code costs the challenge one of five
  attempts and is counted in its own transaction, and an exhausted challenge is
  deleted rather than left refusing. Recovery codes are single-use SHA-256
  digests replaced as a set. Removing a second factor requires a recent proof;
  adding one does not.
- Add module-conditional generation: a manifest entry may name a module, and an
  unselected module contributes no file, no import, and no dead code. Module
  migrations continue the core numbering. `internal/app/modules.gen.go` now
  holds only the selection, with each module's constructor call in an
  application-owned file beside it, which keeps the regenerated file
  independent of the application's name and module path.
- `auth.NewCredentials` now requires a `SecondFactor`; an application without
  the module passes `auth.NoSecondFactor`, an explicit declaration rather than a
  nil.
- Record the native device-token design (ADR 0024) and build none. A generated
  application ships exactly one API credential. Tests pin both the absence and
  the three properties that keep adding one additive: a prefixed token shape, an
  anti-forgery guard that follows the credential that authenticated the request
  rather than the headers it carries, and identity resolved once into one
  context value.

### Changed

- Move to Go 1.27 (`go 1.27.0` directive, Go 1.27.4 in CI and the generated
  Dockerfile) and update every Go dependency and tool. This clears the open
  advisories against kin-openapi, gRPC, chi, and OpenTelemetry.
- Generated applications now target Node 26 LTS and pnpm 12, and their
  frontend moves to SvelteKit 3, Vite 8.4, Vitest 5, TypeScript 6, and
  Paraglide 3. `svelte.config.js` is gone: its options now live in the
  `sveltekit()` call in `vite.config.ts`, and `$lib` imports become `#lib`
  subpath imports. The generated Dockerfile installs Corepack, which Node no
  longer bundles, and builds on Debian 13 images.
- Generated projects pin oapi-codegen v2.9.0, and the strict-server templates
  their config vendors are rebased onto v2.9.0's defaults.

### Fixed

- Generated applications answered a request whose HTTP method is outside chi's
  own method table — `PROPFIND`, `PURGE`, or any other unusual verb — with a
  bare `405` produced before the middleware chain ran: no security headers, no
  Content-Security-Policy, no request or correlation ID, no log line, and no
  metric. Such requests are now dispatched into the matching surface's core and
  answered with that surface's ordinary `405`. Found by the new transport fuzz
  target.

## Release policy

- Entries describe user-visible changes, not every commit.
- Security fixes are described without publishing exploitable details before users can update.
- Breaking `0.x` changes include an explicit migration section.
- Release tags and artifacts published through GitHub Releases are canonical.
