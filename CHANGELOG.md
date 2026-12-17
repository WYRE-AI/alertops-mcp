# Changelog

All notable changes to this project will be documented in this file. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/).

Per-version release notes for tagged releases are published on the [GitHub Releases page](https://github.com/WYRE-AI/alertops-mcp/releases) - `semantic-release` generates them from commit history at release time.

## [Unreleased]

### Changed

- **Docker image now runs on Node.js 26 (`node:26-alpine`); Node.js 22 is the minimum.** Node.js 20 reached end of life on 2026-04-30. This releases the Node 26 base image bump merged in #5.
- Release images are now signed with cosign keyless signing (Sigstore, GitHub OIDC), by digest. The release workflow pin moves to `WYRE-AI/reusable-workflows@4c8ca03`, and the caller grants `actions: read` where it was missing. See "Verifying the image" in the README.

### Fixed

- **The HTTP transport no longer exits on a malformed request (WYREAI-741).** The request
  target was parsed against the client-supplied `Host` header, and a value that does not parse
  (or a target such as `//`) threw inside the request listener before authentication. The
  target is now parsed against a fixed base, so `Host` is no longer consulted, and a target
  that still cannot be parsed gets a `400` JSON response while the server keeps running.

### Security


- Bump vite to 7.3.8 (via vitest ^3.2.4) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).
- HTTP startup refuses an empty or known-placeholder `CONDUIT_S2S_SECRET`. `/mcp` requires `X-Gateway-S2S`, and gateway mode requires `X-AlertOps-Api-Key` on each request. `MCP_ALLOW_INSECURE_DEV=1` is the only empty-secret bypass and binds `127.0.0.1` only.

### Added

- Initial v1 release: 11 read-only tools covering alerts (list, and AlertID lookup by inbound message ID/unique inbound ID), users (list, and contact methods), groups, message topics, configured inbound integrations, and on-call schedules (who's on-call now, and per-user/per-group schedule for a date range). Static account-level API key authentication, sent as the `APIKey` query parameter (AlertOps' documented auth shape, verified live against `api.alertops.com`). See README's Scope section for the full list of deliberately excluded alert-mutating, paging, and provisioning endpoints.
