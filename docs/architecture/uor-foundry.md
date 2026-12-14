# UOR Foundry architecture

Observed source boundaries at `05f2aeef1b013f14c5736ad606ab02923ac25f3d`.

| Boundary | Canonical sources |
| --- | --- |
| Normative contract | [SPEC.md](../../SPEC.md), [src/Foundry.lex.tex](../../src/Foundry.lex.tex), [src/Foundry](../../src/Foundry) |
| Implementation and evidence | [IMPLEMENTATION.md](../../IMPLEMENTATION.md), [APPLICATION-VERIFICATION.md](../../APPLICATION-VERIFICATION.md), [VERIFICATION-INTEGRITY.md](../../VERIFICATION-INTEGRITY.md) |
| Authority and service models | [model/authority.toml](../../model/authority.toml), [model/services.toml](../../model/services.toml), [model/organization_lifecycle.toml](../../model/organization_lifecycle.toml) |
| SDK and producer release | [model/sdk_boundary.toml](../../model/sdk_boundary.toml), [model/producer_release.toml](../../model/producer_release.toml), [prismpm.lock](../../prismpm.lock) |
| Conformance | [crates/conformance](../../crates/conformance), [tests](../../tests), [features](../../features) |
| Native acceptance | [Justfile](../../Justfile), [bootstrap](../../.github/workflows/bootstrap.yml), [VERIFICATION.md](../../VERIFICATION.md) |

Functional core and platform acceptance remain unestablished. Preserve separation of producer and foundry-web publisher. Dependency PR [#106](https://github.com/UOR-Foundation/uor-foundry/pull/106) merged at `d2be1b75` after both native full acceptance legs and independent offline closure evidence passed. This is dependency-boundary evidence, not functional core or platform acceptance. Accountable owner remains NOT_ESTABLISHED. This map grants no release, publication or policy exception.
