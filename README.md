# AEGIS-PQ Marketplace Action — Integration Demo

This public demo exercises the released GitHub Action **[AEGIS-PQ Rust PQC Inventory](https://github.com/marketplace/actions/aegis-pq-rust-pqc-inventory)** from a repository separate from the Action source.

It includes three intentionally small Rust manifest scenarios:

- `examples/pqc-only`: ML-KEM and ML-DSA declarations.
- `examples/classical-only`: RSA and Ed25519 declarations.
- `examples/mixed`: ML-KEM plus RSA and X25519 declarations.

The manifests are inventory fixtures, not applications intended to compile. The Action reads Cargo.lock when present, otherwise Cargo.toml declarations. This demo deliberately uses the manifest fallback to keep the scenarios minimal and reproducible.

## Run

The workflow at `.github/workflows/pqc-inventory.yml` invokes the published immutable version reference `Subh10/Subh10-aegis-pq@v0.1.0`. It checks the reported counts and confirms that the optional classical-dependency policy gate fails for classical and mixed scenarios.

## Scope and limitations

This is a package-name inventory, not a cryptographic audit. It does not inspect runtime use, transitive resolution, protocol configuration, key sizes, or implementation correctness. A finding does not prove a dependency is used; no finding does not prove the project is quantum-safe. It is not a NIST validation, certification, or security assessment.

See the [Action source](https://github.com/Subh10/Subh10-aegis-pq) and [Marketplace listing](https://github.com/marketplace/actions/aegis-pq-rust-pqc-inventory).
