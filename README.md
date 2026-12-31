# HelpmApp public documentation and data

Canonical public repository for documentation, provenance and source-data artefacts used by the HelpmApp intelligence platform.

## Repository boundary

- This repository is public and contains source documentation and selected source datasets.
- The HelpmApp application repository remains private.
- No credentials, private records, user data or production exports belong here.

## Source-data status

Four original ODS workbooks have been copied byte-for-byte from the source artefacts already stored in the private HelpmApp repository. Their pinned SHA-256 values are recorded in [checksums/SHA256SUMS](checksums/SHA256SUMS).

The fifth source, English Indices of Deprivation 2025 File 1 (IMD25), is registered but not yet published. Its original workbook must be re-supplied or retrieved and verified before it is added.

See [manifest/sources.json](manifest/sources.json) and [docs/SOURCE-PROVENANCE.md](docs/SOURCE-PROVENANCE.md).

## Reproducibility and integrity

The private ingestion pipeline must verify the exact SHA-256 digest before parsing. Prefer immutable release tags or commit-pinned URLs over mutable branch URLs. Never silently replace a published source file; a corrected source release must receive a new release identity and checksum.

## Licensing and reuse

No blanket licence is applied to third-party source workbooks. Each source retains the terms and attribution requirements set by its publisher. Consult the linked publisher page and its current reuse terms before redistribution or reuse. HelpmApp-authored documentation is provided without a blanket licence declaration in this initial publication; source-specific terms will be recorded as verified.
