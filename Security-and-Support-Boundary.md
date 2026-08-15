# Security and support boundary

> **TL;DR:** Skynet-EDR `v0.6.0` is passive detection and read-only local visibility. It is a pre-1.0 stable SemVer evaluation release, not a production-support, prevention, containment, enrollment, or supply-chain assurance claim.

## Security boundary

Skynet-EDR accepts bounded local security telemetry, applies redaction and narrow correlation, stores durable local evidence in SQLite, and exposes loopback read-only visibility. It does not block, pause, approve, quarantine, contain, kill, or otherwise change an agent action. Operators remain responsible for validation and response.

Redaction is deterministic and pattern-bounded, not a universal proof that sensitive material can never appear. Producer identity, timestamps, joins, and runtime role assertions have documented trust limits. A negative detection result is not a safety verdict.

## Availability and durability

SQLite is the local durable evidence authority. stdout/journald alert notices are compact, redacted, and best-effort after commit; they are not a durable delivery queue. Bounded queues, malformed input, unavailable local services, or failed ingestion can reduce visibility.

## Supported evaluation cell

The strongest exercised package/runtime cell is Ubuntu 24.04 amd64/x86_64 with DEB and systemd. Published RPM, Arch, and tarball assets do not create a native runtime-support promise for other distributions. Windows, macOS, arm64/aarch64, musl/Alpine, non-systemd systems, multi-host orchestration, and production fleet support remain unsupported or unproven.

## Hermes distinction

Hermes is the only shipped live producer path. The exact-artifact Hermes `0.20.0` gate proves package-owned plugin activation and browser compatibility. It does not prove the required Hermes `0.19.0` clean-host qualification target or autonomous enrollment lifecycle. Autonomous enrollment remains unsupported and unqualified. Until the disposable clean-host enrollment/canary/restart/rollback/unenrollment path passes, the verdict remains `S3_ADAPTER_BLOCK` and no deployment may claim autonomous `ENROLLED`.

## Supply-chain statement

Published SHA-256 checksums allow integrity comparison of downloaded artifacts. They are not artifact signatures, a signed checksum manifest, an SBOM, provenance, or an attestation. `v0.6.0` claims none of those controls.

## Detection evidence

The versioned protection matrix uses explicit statuses: `DETECTED_AND_TESTED`, `PARTIAL`, `NOT_TESTED`, and `NOT_COVERED`. A passing fixture proves only the declared synthetic expectation for that scenario and producer shape. It is not universal attack coverage or a guarantee that an action was safe.

See the [public support contract](https://github.com/masterlf/Skynet-EDR/blob/v0.6.0/docs/MVP_SUPPORT_MATRIX.md) and [v0.6.0 protection matrix](https://github.com/masterlf/Skynet-EDR/blob/v0.6.0/docs/PROTECTION_MATRIX_v0.6.0.md) for the canonical detail.
