# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- **The build uses Go 1.27.5**, which fixes GO-2026-7038, 7049, 7051 and 7052 in the standard
  library.

### Added

- `Transport`, the caller-supplied round tripper and dialer every outbound call uses; a nil field or
  the standard library's default transport is refused with `ErrInvalidTransport`.
- `EgressPolicy` and `NewHTTPClient`: HTTPS only, requests limited to an adapter's declared API
  hosts, redirects refused unless their target is listed, at most three hops.
- `Secret`, which redacts itself in fmt, `log/slog`, JSON and text encoding.
- The error set (`ErrDenied`, `ErrNotFound`, `ErrConflict`, `ErrRateLimited`, `ErrEgressDenied`,
  `ErrUnsupported`, `ErrInvalidTransport`), `EgressError`, `Redact` and `RedactBody`.
- Policy tests: forbidden network, TLS, SSH, global-state and logging symbols; CI and release
  workflow triggers; action pinning.
- CI on pull requests, by dispatch and weekly; a release workflow that runs on a pushed `vX.Y.Z`
  tag, or on request for a tag already pushed (`gh workflow run release.yml --repo simtabi/cloudkit
  -f tag=vX.Y.Z`). It replaced the dispatch gated on `confirm=release-go` before any release used it.
- A weekly and on-demand CI leg on macOS and Windows; pull requests still test on Linux only.
- `Options`, `CredentialSource` and `Registry` (`NewRegistry`, `Open`, `Descriptors`): the caller
  builds the registry from one `Factory` per provider; it refuses invalid options, incomplete
  descriptors, empty or non-slug provider IDs and duplicate IDs, and keeps no package-level state.
- `Provider`, `Descriptor`, `TokenModel`, `Module`, `Resource`, `Filter` and `Account`: each `Open`
  gives an adapter a fresh client that is limited to its declared hosts, fetches the account's token
  per request, sends it only to API hosts and never on a redirect, and retries.
- `Capability`, `Access` (`Allowed`, `Denied`, `Unknown`) and `CapSet`, with the capability catalogue;
  an unknown capability counts as a write.
- `Plan`, `Change`, `Money`, `NewPlan` and a SHA-256 digest over the provider, account, changes, what a
  destroy loses and the live state; plans expire after `PlanTTL`.
- `Registry.Apply` with the `Applier` interface: refuses an altered or expired plan and a plan whose
  live state moved (`ErrConflict`, `PlanError`), and a destroy whose resource names were not typed back
  (`ErrConfirmationRequired`, `Confirmation`), before anything is sent.
- `RetryPolicy` and `RateLimitError`: jittered backoff, `Retry-After` honoured up to `MaxDelay`, and no
  retry of a non-idempotent request after an ambiguous failure.
- `UnsupportedError`, matching `ErrUnsupported`.
- Policy tests: context first on every interface and registry method (C10), no package-level client
  or registry (C9), and no shipped exported name removed.
- `RedactError`, which redacts an error's message and keeps its chain, so an adapter can return a
  transport or provider error without leaking a credential and its caller still matches
  `ErrEgressDenied` or `ErrDenied`.
- Package `cloudkittest`, the contract kit. `Run` and `Check` run nine contract cases against any
  `Provider` (transport only, nil transport, egress, read-only token, plan drift, destroy, redaction,
  cloud-init and SSH), each over its own registry, a token generated for the run and no network;
  `Report` gives each case's result.
- `cloudkittest.Recorder`, an `http.RoundTripper` that replays one cassette, answers each interaction
  once and in order, refuses any request the cassette does not hold (`ErrUnexpectedRequest`), and
  reports interactions nothing used.
- `cloudkittest.ParseRecordings` and `LoadRecordings`: every recorded and synthetic response is
  checked against the provider's OpenAPI document, and a recording carrying an `Authorization`
  header, a cookie, an API-key header or a value `Redact` would change is refused
  (`ErrCredentialInRecording`).
- `cloudkittest.ParseSpec`, `LoadSpec`, `Spec.ValidateResponse` and `Spec.Synthesize`: an OpenAPI 3
  validator over a stated JSON Schema subset (`type`, `nullable`, `required`, `properties`,
  `additionalProperties`, `items`, `enum`, local `$ref`) that refuses any other keyword
  (`ErrUnsupportedKeyword`), and synthetic responses generated from the document's examples, marked
  `Synthetic`.
- Policy tests read `cloudkittest` too: no default HTTP client or transport, context first on its
  hook signatures, and its shipped names preserved.
- `transport.Hardened`, the module's one ready-made `Transport`: no proxy unless `Options.Proxy`
  names one (the environment's proxy settings are never read), TLS 1.2 or newer verified against the
  system's roots plus `Options.ExtraRoots`, dial and TLS handshake timeouts of 10 s, a response
  header timeout of 30 s and an idle timeout of 90 s, and SSH dials limited to `Options.AllowHosts`
  when it is set.

### Changed

- `Redact` also removes a credential written as a bare `name=value` outside a query string, such
  as `vault said: token=… expired` or `config: api_key=…`. It used to need a `?`, `&` or `;`
  before the name. A name that only ends in a credential word (`monkey=`, `passkeys=`) is still
  left alone.
- The architecture guide states the scope split: cloudkit finds and connects to managed databases
  but never administers them, and REST descriptors (planned) support writes behind signing or
  explicit enablement, plans and the contract suite.
- The architecture guide explains the plan digest and the client's layering, and the getting-started
  guide covers the registry, plans, `Apply` and retries.
