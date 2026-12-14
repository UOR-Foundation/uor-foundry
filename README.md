<picture>
  <source srcset="assets/readme-banner.webp" type="image/webp">
  <img src="assets/readme-banner.png" alt="UOR Foundry: Modeled organizations, with the UOR Foundation prism emblem and spectrum.">
</picture>

# UOR Foundry

Organizations need a reliable way to manage people, permissions, shared work,
and records without relying on a privileged pre-seeded account. UOR Foundry
models that platform with verifiable application rules. The model and
requirements exist, but the functional platform is not accepted as complete.
Start with the evaluator path below; this is not a ready-to-install service.

[Evaluate the project](#evaluate-the-project) · [Current status](#status) · [Product contract](SPEC.md) · [Implementation gaps](IMPLEMENTATION.md) · [Application evidence](APPLICATION-VERIFICATION.md) · [Portal publisher](https://github.com/UOR-Foundation/foundry-web) · [Repository policy](AGENTS.md)

[![Product status: not yet accepted](https://img.shields.io/badge/product-not%20yet%20accepted-718096)](#status) [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-718096)](LICENSE-MIT)

Foundry is a generic organization-management platform modeled with PrismPM.
Organizations and their physical sites are created through normal workflows;
no account, organization or administrator mailbox is pre-seeded. UOR Foundation
is one such organization, with its Citizen Gardens operating model and Foundry
sites, not a privileged platform identity.

This repository owns the platform's services, organization lifecycle, workflows,
scoped authority and portal Views. PrismPM and prism-stdlib generate and validate
its artifacts against adopted standards. The required contract is [SPEC.md](SPEC.md).

[foundry-web](https://github.com/UOR-Foundation/foundry-web) publishes the exact
verified and authorized portal release, then verifies its live deployment.
It does not maintain another implementation of the platform or its services.
Generic SDK capabilities belong upstream.

## Evaluate the project

No installation or account is required for this reading path.

1. Open [SPEC.md](SPEC.md#initial-functional-release) and identify the five
   required first-release capabilities.
2. Compare them with [IMPLEMENTATION.md](IMPLEMENTATION.md#required-corrections).
   It records which modeled or simulated behavior has not established real
   multi-user service acceptance.
3. Consult [APPLICATION-VERIFICATION.md](APPLICATION-VERIFICATION.md) for
   historical evidence. Confirm the snapshot before using any reported result.

A successful first evaluation distinguishes the intended functional release
from the current bounded prototype and identifies the next acceptance work.
Do not treat the prototype or historical test receipts as an accepted service.
For developers with the exact locked SDK, `just vv` is the repository-wide
verification gate, not a production installation or functional release receipt.

## Status

Neither the functional core nor the full platform is accepted. The current
`src/Foundry.lex.tex` entry points echo their inputs; imported model declarations
and prototype tests do not implement the required application journeys.
[IMPLEMENTATION.md](IMPLEMENTATION.md) records the audited corrections.

The authorized first release requires real identity, roles, shared workspaces,
persistence and messaging, including verified email enrollment/recovery and
ordinary organization creation. Every other service and control in
[SPEC.md](SPEC.md) remains required. Publication must wait for complete generated
artifacts, independent acceptance evidence and authorized producer handoff.

PrismPM is consumed as an SDK, following
[Calculator](https://github.com/UOR-Foundation/calculator-example).

The SDK/template binding selects an authenticated development candidate.
Reviewed development infrastructure belongs on `main` after the complete
repository gate passes. Main-branch integration does not qualify the SDK or
portal for production release; publication retains its separate acceptance
requirements. Source checkouts and host tools are not substitutes for the
locked SDK.

This branch preserves the application work and complete acceptance gates of
[PR #3](https://github.com/UOR-Foundation/uor-foundry/pull/3), without narrowing
the product requirements in [SPEC.md](SPEC.md). Passing development
infrastructure checks is not application or production acceptance.

Repository policy is in [AGENTS.md](AGENTS.md) and
[TEMPLATE-CONTRACT.md](TEMPLATE-CONTRACT.md).
