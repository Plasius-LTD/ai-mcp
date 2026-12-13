# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.18] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.17] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.16] - 2026-11-29

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-11-29).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.15] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.14] - 2026-10-25

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-25).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.13] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.12] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.11] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.10] - 2026-09-27

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-27).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.9] - 2026-09-20

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-20).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.8] - 2026-09-13

### Changed
- Refresh compatible npm dependencies from the registry for the weekly dependency maintenance wave.


- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - Restored exact branch and main validation on explicit GitHub-hosted runners with package-manager caching disabled and public-package integrity enforced.
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.7] - 2026-08-30

- **Added**
  - (placeholder)

- **Changed**
  - Restored exact-main npm publication on a GitHub-hosted runner through
    short-lived OIDC, with an enforced Node/npm runtime and no long-lived
    write-token fallback.
  - Moved public package CI to GitHub-hosted capacity so internal and external
    branches cannot queue on or execute against company-managed runners.
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - Pinned patched transitive npm dependencies to clear the current audit baseline.
  - (placeholder)

## [0.1.6] - 2026-06-27

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed direct dev dependency baselines for `@types/node`, `@typescript-eslint/*`, `@vitest/coverage-v8`, `eslint`, `globals`, and `vitest`.
  - Regenerated `package-lock.json` from a clean Node 24 install while preserving the existing package API surface.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.5] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.4] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.3] - 2026-05-20

- **Added**
  - Added MCP tool risk classes, actor-role-based allowlist resolution, and audit metadata.
  - Added deterministic tool-allowlist result contracts with blocked/allowed reason codes.

- **Changed**
  - Updated the MCP feature flag to align with family orchestration gating.

- **Fixed**
  - Release automation now prepares version/changelog updates on a release PR before publishing from protected `main`.
  - (placeholder)

- **Security**
  - Added restricted tool blocking and unsafe-role risk gating for safer MCP defaults.
  - Sensitive tools are now denied for player roles unless an operator/admin context authorizes them.

## [0.1.2] - 2026-05-13

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed dependencies to the latest stable published versions.
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.1] - 2026-05-13

- Added initial public package scaffold with governance, legal, docs, build, test, and pack-check baselines.


[0.1.2]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.2
[0.1.1]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.1
[0.1.3]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.3
[0.1.4]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.4
[0.1.5]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.5
[0.1.6]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.6
[0.1.7]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.7
[0.1.8]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.8
[0.1.9]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.9
[0.1.10]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.10
[0.1.11]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.11
[0.1.12]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.12
[0.1.13]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.13
[0.1.14]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.14
[0.1.15]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.15
[0.1.16]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.16
[0.1.17]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.17
[0.1.18]: https://github.com/Plasius-LTD/ai-mcp/releases/tag/v0.1.18
