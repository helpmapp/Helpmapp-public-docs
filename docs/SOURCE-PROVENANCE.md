# Source provenance and reuse notes

This document describes the source artefacts registered in this repository. It is not a licence grant and does not override the terms of the publishers.

## Published source files

### MHCLG annual rough sleeping snapshot — Autumn 2025
- Publisher release: https://www.gov.uk/government/statistics/rough-sleeping-snapshot-in-england-autumn-2025
- Repository file: `workbooks/rough-sleeping-annual.ods`
- Original uploaded size: 364,483 bytes
- SHA-256: `7b7ed536d0d51f837552be0207f76d0f62838ce4e72409370f6482543c710c89`
- Publication date recorded in source workbook: 26 February 2026.
- Important interpretation: the 2025 figure is the annual autumn single-night snapshot, not a monthly count or a census of hidden homelessness. Preserve [n] and other source markers as documented by the publisher.

### MHCLG Rough Sleeping Data Framework — July to September 2026
- Publisher release: https://www.gov.uk/government/publications/rough-sleeping-data-framework-july-to-september-2026
- Repository file: `workbooks/rough-sleeping-framework.ods`
- Original uploaded size: 1,580,408 bytes
- SHA-256: `705ef24145edbef0f36a751f57d8283c6249592ce93ee196cb5894fadac89c2a`
- The source labels figures as estimates based on unverified management information. Preserve source-specific definitions and caveats; do not combine categories unless the source defines them as disjoint.

### MHCLG statutory homelessness — April to June 2026
- Publisher release: https://www.gov.uk/government/statistics/statutory-homelessness-in-england-april-to-june-2026
- Repository file: `workbooks/statutory-homelessness.ods`
- Original uploaded size: 1,419,928 bytes
- SHA-256: `fa9157c89bbcc91785ee7187af5ad3fbff56ba9bf6e9ea5cf5b5e1dbdb79a22d`
- Publication date: 26 November 2026; release marked provisional.
- Temporary-accommodation stock is a point-in-time measure and must remain distinct from prevention/relief duty flows. Preserve [c], [x] and [z] markers; none is numeric zero.

### London CHAIN quarterly tables — 2026/27 Q2
- Publisher dataset: https://data.london.gov.uk/dataset/rough-sleeping-in-london-chain-reports-2n88x
- Repository file: `workbooks/chain-quarterly.ods`
- Original uploaded size: 249,903 bytes
- SHA-256: `06a53cd2b3d2a82d84217b0f00697c862f65ca8eb8e61447b2459d45fccef14e`
- Dataset updated 30 October 2026.
- CHAIN represents London outreach/encounter coverage, not a national census. CHAIN-derived framework management information overlaps and must not be added to it.

## Registered but not yet published

### English Indices of Deprivation 2025 — File 1 (IMD25)
- Publisher release: https://www.gov.uk/government/statistics/english-indices-of-deprivation-2025
- Official download: https://assets.publishing.service.gov.uk/media/691dece32c6b98ecdbc500d5/File_1_IoD2025_Index_of_Multiple_Deprivation.xlsx
- Expected original size: 1,469,027 bytes
- Pinned SHA-256: `e2b10ed1b4d00c02cba12770a0d854b53f7ba7a103df8125744bedad4779866b`
- Status: registered; binary not currently available in the active upload set, so it has not been published.
- This is the IMD rank/decile file only, not the full seven-domain suite or higher-area summary files. IMD deciles are non-additive.

## Reuse and attribution

No blanket licence is applied to third-party workbooks. Users must consult each publisher's current terms, attribution guidance and any dataset-specific conditions. A source's availability on a government website does not, by itself, establish that every associated file can be redistributed under identical terms.

## Integrity and versioning

- Verify each downloaded file against the SHA-256 in `manifest/sources.json` before parsing.
- Do not overwrite a published binary silently. A corrected source release must use a new release ID and checksum.
- The source inventory records original upload fingerprints. Parser validation and dashboard publication are separate steps; presence in this repository does not mean data has been ingested, reviewed or published to users.
