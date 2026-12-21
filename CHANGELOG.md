# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.8](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.7.7...v0.7.8) - 2026-12-21

### Other

- *(deps)* Update pre-1.0 Rust updates
- *(deps)* Update Rust crate serde_json to ^1.0.157
- *(deps)* Update Rust crate serde_json to ^1.0.156
- *(deps)* Update Rust crate jiff to ^1.0.3
- *(deps)* Update Rust crate jiff to ^1.0.2

## [0.7.7](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.7.6...v0.7.7) - 2026-11-19

### Other

- *(deps)* langfuse-ergonomic 0.17 (dev-dependency)

## [0.7.6](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.7.5...v0.7.6) - 2026-11-18

### Other

- let the shared CI workflow report a red main as an issue

## [0.7.5](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.7.4...v0.7.5) - 2026-11-18

### Other

- let the release workflow request an OIDC token
- jiff instead of chrono, langfuse-ergonomic 0.16
- release with the shared release-plz workflow

## [0.7.4](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.7.3...v0.7.4) - 2026-11-17

### Other

- query Langfuse through langfuse-ergonomic's observations API
- *(deps)* Update Rust crate langfuse-ergonomic to ^0.15.1
- correct the test commands in CONTRIBUTING
- run the external consumer on the MSRV from Cargo.toml (Renovate had moved it to 1.99.1)
- allow auto-merge (as in the other genai-rs repos)
- turn the README into a landing page and move the details to docs/
- use live badges and stop pinning versions in prose docs
- use the reusable workflows from genai-rs/.github@main
- gate heavy jobs on local-ci attestation

## [0.7.3](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.7.2...v0.7.3) - 2026-11-07

### Other

- *(deps)* bump langfuse-ergonomic dev-dependency to 0.10
- *(deps)* bump langfuse-ergonomic dev-dependency to 0.9

## [0.7.2](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.7.1...v0.7.2) - 2026-10-28

### Other

- *(deps)* bump langfuse-ergonomic dev-dependency to 0.8.1
- adopt common lint baseline
- grant actions read to the shared security workflow
- switch to shared genai-rs workflows
- bump langfuse-ergonomic dev-dependency to 0.8
- *(renovate)* move security-update settings into vulnerabilityAlerts
- fail on rustdoc warnings, add docs.rs metadata and Renovate lockfile maintenance

## [0.7.1](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.7.0...v0.7.1) - 2026-10-26

### Added

- make tokio runtime support an optional rt-tokio feature

### Fixed

- normalize exporter header names on insertion

### Other

- add cargo-semver-checks job
- remove no-op CI step and stray analysis file
- gate live Langfuse integration tests behind --ignored
- *(deps)* Update dependency rust to v1.99.1
- *(deps)* Update Rust crate tokio to ^1.53.3
- cover missing exporter authorization
- compile documented OpenTelemetry consumer at MSRV
- *(deps)* Update rust patch updates
- *(deps)* Update github-actions

## [0.7.0](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.6.1...v0.7.0) - 2026-10-05

### Added

- [**breaking**] upgrade Langfuse and OpenTelemetry dependencies

### Fixed

- preserve default OTLP HTTP request timeout
- restore release workflow GitHub App authentication

### Other

- verify exported spans through Langfuse observations v2
- rename deprecated app-id to client-id in create-github-app-token
- automerge core dependency updates
- bump MSRV to 1.88
- *(deps)* Update rust patch updates
- *(deps)* Update rust patch updates

## [0.6.1](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.6.0...v0.6.1) - 2025-12-23

### Other

- *(deps)* Update rust patch updates
- install latest cargo-deny
- *(deps)* Update rust patch updates
- *(deps)* Update actions/checkout action to v6
- raise msrv to 1.83
- *(deps)* Update rust patch updates
- fix Renovate strategy (genai-rs-15)
- *(deps)* Update Rust crate langfuse-ergonomic to 0.6
- *(deps)* Update github/codeql-action action to v4

## [0.6.0](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.5.0...v0.6.0) - 2025-10-09

### Added

- add task-local span storage for interceptor pattern
- add Langfuse context helpers for Python SDK-like API
- update examples and tests to use strongly-typed langfuse-ergonomic responses

### Fixed

- apply cargo fmt formatting
- correct Langfuse attribute names and add error status support

### Other

- remove redundant LangfuseContextBuilder
- remove interceptor-specific language from README
- clean up README and optimize dependencies
- remove span_storage module
- remove GLOBAL_CONTEXT in favor of instance-based context
- add Context Helpers and Span Storage sections to README
- Use explicit BatchSpanProcessor pattern to avoid runtime panic
- Revert "Fix: Use explicit BatchSpanProcessor pattern to avoid runtime panic"
- Use explicit BatchSpanProcessor pattern to avoid runtime panic
- update README with correct OpenTelemetry version and simplified API example
- Fix formatting issues
- Remove emojis and improve trace validation in examples
- Fix compatibility with langfuse-ergonomic 0.4
- *(deps)* Update Rust crate langfuse-ergonomic to 0.4
- ensure release-plz triggers downstream CI
- *(deps)* migrate config renovate.json5

## [0.5.0](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.4.0...v0.5.0) - 2025-10-02

### Changed

- *(deps)* Update opentelemetry from 0.30 to 0.31

### Fixed

- *(deps)* use permissive version ranges for library compatibility
- *(renovate)* remove prPriority from vulnerabilityAlerts config
- *(renovate)* remove @ symbol from assignees field
- increase integration test wait time and remove unused dotenvy dependency
- *(renovate)* correct package name from opentelemetry-sdk to opentelemetry_sdk

### Other

- *(deps)* Update Rust crate thiserror to v2
- *(deps)* Update rust minor updates
- *(deps)* Update rust patch updates
- *(deps)* Update github-actions to v5
- apply cargo fmt formatting
- extend timeout to 2 minutes and add platform isolation
- implement retry polling for Langfuse trace verification
- add codecov badge to README
- updated documentation

## [0.4.0](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.3.1...v0.4.0) - 2025-10-01

### Added

- working integration test with SimpleSpanProcessor
- add working integration test with SimpleSpanProcessor
- add experimental_trace_batch_span_processor_with_async_runtime feature
- add integration tests for Langfuse exporter
- add default HTTP client and comprehensive examples

### Fixed

- use real Langfuse secrets in coverage workflow
- add Langfuse env vars to no-default-features test step
- use LANGFUSE_HOST from secrets instead of hardcoding
- use async runtime BatchSpanProcessor in tests
- avoid global tracer provider in tests to prevent hanging

### Other

- ensure coverage never blocks pipeline
- consolidate coverage into main CI workflow
- apply cargo fmt formatting
- simplify README to focus on recommended production approach
- [**breaking**] make ExporterBuilder::from_env() a static constructor
- prominently feature async runtime BatchSpanProcessor
- document that BatchSpanProcessor fails in both sync and async test contexts
- fmt
- document BatchSpanProcessor runtime limitation in tests
- add rt-tokio feature to enable async batch processor
- explicitly set LANGFUSE_HOST in test environment
- added rust code sample
- cleanup unused items
- remove items from readme
- remove outdated dual configuration feature from README
- remove unused tracing-subscriber dev-dependency
- remove support for standard OpenTelemetry environment variables
- remove CONTRIBUTING.md and ***REMOVED***
- remove unused code and improve documentation accuracy
- revert CHANGELOG.md changes (managed by release-plz)
- add E2E verification to async runtime examples
- convert***REMOVED*** references to ***REMOVED***

## [0.3.1](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.3.0...v0.3.1) - 2025-08-31

### Fixed

- correct println output in examples and add whitespace trimming
- add /v1/traces to endpoint URL (fixes #11)

## [0.3.0](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.2.0...v0.3.0) - 2025-08-31

### Fixed

- add HTTP client configuration to fix NoHttpClient error
- remove invalid previous_version variable from git_release_body template

## [0.2.0](https://github.com/genai-rs/opentelemetry-langfuse/compare/v0.1.0...v0.2.0) - 2025-08-31

### Added

- add comprehensive OTEL environment variable support
- major improvements to OpenTelemetry-Langfuse integration
- implement suggested improvements
- add trace verification using langfuse-ergonomic
- Add OpenTelemetry tracer configuration for Langfuse

### Fixed

- address final review feedback
- auth_header should take precedence over headers from with_header
- address review feedback on endpoint examples and Authorization header handling
- ensure OTEL_EXPORTER_OTLP_TIMEOUT and COMPRESSION are considered in all env functions
- prioritize Langfuse env vars over OTEL vars
- address PR review feedback
- Add missing crate-level documentation

### Other

- Fix compression documentation consistency
- Fix rustdoc bare URLs warning
- Fix clippy linting issues
- Document that OTEL_EXPORTER_OTLP_COMPRESSION is not supported
- apply cargo fmt and update ***REMOVED*** guide with CI check instructions
- remove test_endpoint_construction.rs example
- clarify error variant usage
- add references to Langfuse OpenTelemetry documentation
- replace abandoned dotenv with dotenvy
- [**breaking**] provide only Langfuse exporter, not full tracer
- add constants for environment variables
- Add ***REMOVED*** guide with development instructions
