# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.3] - 2026-12-26

### Changed

- Every schema is built with pi-schema instead of TypeBox. pi-durable 1.5.0 dropped TypeBox for its own library, and 1.12.0's tool and published-hook contracts are typed through `JsonSchema` and validated with pi-schema's `compile`, so the host no longer carries a compatible TypeBox copy. No behaviour change: objects stay open, and the emitted JSON Schema keeps the same shape apart from pi-schema's own rendering of a literal union (`{ enum }` where TypeBox wrote an `anyOf` of consts). `typebox` is no longer a dependency.

## [0.2.2] - 2026-12-26

### Changed

- pi-durable 1.12.0, pi-ai 1.12.0 and chord 1.12.0, with the declared peers moved to `~1.12.0` and the dev pins to `1.12.0` — the shape a 1.12.0 host requires, since its loader quarantines an extension whose declared peer excludes the running host and treats pi-durable as an EXACT host module.
- The dev toolchain moves with the family: TypeScript 7.1.2 and vitest 5.1.2.

## [0.2.1] - 2026-11-24

### Fixed
- The fake host gains `users` and `notices`, which the host contract
  carries; the tag's typecheck step otherwise failed after every test had
  passed. Also the first release to carry the pi-durable 1.6.0 peers, since
  0.2.0 never reached the registry.


## [0.2.0] - 2026-11-24

### Changed

- pi-durable 1.6.0 (and the chord 1.6.0 it pulls in). chord moved `Context`,
  `Draft`, `JsonValue` and `copyJson` off its root into
  `@earendil-works/chord/context`, `/delta` and `/json`, so imports point
  there; a tool's `execute()` may now return a `ToolPark` instead of a
  result, so callers that annotate or read a result handle the union.
  The declared `@earendil-works/*` peers are raised to `~1.6.0`, which is
  what makes this release installable under a 1.6.0 host.

## [0.1.4] - 2026-11-08
- CI: grant actions: read to the release workflow (the release-test skip lookup). No code change.

## [0.1.3] - 2026-11-07

## [Unreleased]

### Changed

- peer pi-durable/pi-ai/chord ~1.5.0 (requires sigrun 0.11.0).

## [0.1.1] - 2026-10-27
### Fixed
- The e2e harness now drives the real `@sigrun/ext-mcp` per-user catalog
  contract: catalog servers are declared `credentials: "shared"` and the
  MCP extension receives a host that names the acting user, matching how
  the extension is wired in production. Test-only — `test/` is not
  published, so the package contents are unchanged from 0.1.0.

### Changed

- Re-released through CI trusted publishing; this version carries SLSA
  provenance.

## [Unreleased]
### Changed

- Forward-compatible with pi-durable 1.4.0 (widened peer range). No behaviour change.

## [0.1.0] - 2026-10-13
### Added
- Renamed to `@sigrun/ext-tool-search` for the 0.1.0 release (repo
  stays `sigrun-ai/sigrun-ext-tool-search`): published package metadata
  (`publishConfig` access/provenance), host modules moved to
  `peerDependencies` mirrored in `devDependencies` at exact `1.3.0`, the
  test-only `@sigrun/ext-mcp` devDependency re-keyed to its published
  name (`file:` dev shape until Task 8), CHANGELOG.md joined the files
  whitelist, and a manifest hygiene check wired into `npm test`.
- sigrun loader-contract wrapper over pi-durable's `createToolSearchExtension`
  (BM25 tool_search over `agent.deferred`), plus the installed-not-offered
  notice section and the end-to-end deferred-tools suite.
