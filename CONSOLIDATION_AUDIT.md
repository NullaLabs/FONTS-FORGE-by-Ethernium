# Consolidation Audit Log

Append-only operational record for this repository. Entries are added in chronological order; this file is not a release/version history.

## 2027-01-01 — Initial public-repository consolidation

### Baseline and recovery
- Repository: `NullaLabs/FONTS-FORGE-by-Ethernium`
- Default branch before changes: `main`
- Pre-change commit: `396fd58d545a5fbc0848bf2973ed33aa0240b48e`
- Verified recovery branch: `backup/pre-consolidation-2027-01-01/main`
- Recovery branch points to the exact pre-change commit SHA above.

### Findings
- The root contained two historical backup trees:
  - `BACKUP ETHERNIUM SYM II - FINAL COMPLETO`: 160 files, 31,975,362 bytes; subtree SHA `c3ebc2f4ca50f94f6d2214e8bc5f4875e11dbb96`.
  - `BACKUP ETHERNIUM SYM INTOCABLE`: 68 files, 15,841,852 bytes; subtree SHA `60c00a2af4600816cd161adeeadd52284a590b8c`.
- Many backup files had identical Git blob SHAs to canonical files; they are historical copies, not active source roots.
- `_clean_deploy` was a Git submodule pointer (mode `160000`) with no `.gitmodules` file. Its object pointer is preserved in the pre-change recovery branch.
- `pytest.ini` sets `testpaths = tests`; moving historical backup trees out of `main` does not alter pytest discovery.
- The README used an MIT badge and claimed an “MIT Sovereign License”, while `LICENSE.txt` and `pyproject.toml` define a custom `LicenseRef-Ethernium-Sym` license with standalone resale/redistribution restrictions.

### Applied changes
- Removed both historical backup trees from the active `main` tree. Their complete pre-change contents remain reachable from the verified recovery branch and the earlier Git history.
- Removed the orphan `_clean_deploy` gitlink from the active tree. It remains present in the recovery branch.
- Corrected the README license badge and wording to identify the custom Ethernium Sym Font License and explicitly state that it is not MIT.
- No source-code, font binary, configuration, test, or build-script files were modified in this operation.

### Validation and limits
- Pre-change GitHub Actions quality run `41180004841` passed on the exact pre-change commit.
- This consolidation commit is expected to trigger the repository's existing `quality.yml` workflow on `main`; that result must be checked after the commit.
- No local test suite was executed in this environment because a complete repository checkout could not be obtained; the GitHub connector exposes file/tree reads but not binary archive downloads here.
- No releases or deployments are configured by the inspected `quality.yml` workflow.


## 2027-01-01 — Canonical root cleanup and legacy preservation

### Baseline
- Consolidation started from commit `470c5f26d42a031e16e8de120a20b762c8b5de8b`.
- Verified recovery branch `backup/pre-consolidation-2027-01-01/main` remains anchored to pre-consolidation commit `396fd58d545a5fbc0848bf2973ed33aa0240b48e`.
- The two legacy directories still contained substantial code/assets. Direct relative-path blob comparisons showed that 70 creator files and 8 distribution files were identical to canonical root files; these were already retained in their canonical paths.
- Divergent and unique creator files were identified and preserved: 12 differing files plus unique `README_CREATOR.md`.
- Divergent and unique distribution files were identified and preserved: 5 differing files plus unique `glyph_atlas.png`.

### Applied changes
- Copied the 19 divergent/unique legacy files into `archive/legacy-font-creator/` and `archive/legacy-font-distribution/` using their existing Git blob SHAs; no binary content was regenerated.
- Removed the two legacy directories from the active root. Byte-identical files remain at their canonical root paths; all former files remain recoverable through the exact recovery branch/history.
- Updated the README repository structure to document canonical paths and archive boundaries.
- Clarified that the custom Ethernium Sym terms do not constitute an OSI-approved Open Source license.
- Added `ASSET_CATALOG.md` to document current code, distributables, docs and preserved archive content.

### Validation
- Before updating `main`, all 19 archive target files were resolved to exact pre-change blob SHAs.
- No source implementation, canonical font file, configuration used by the active package, or test file was changed.
- The existing pytest collection is restricted to `tests/`; legacy directories were outside test discovery.
- The CI workflow must be inspected after the commit before this step is marked CI-validated.

### Remaining work
- Continue reviewing root-level generated/UI assets and scripts for stable references before any further relocation.
- Validate package build and font artifact reproducibility on a clean checkout.


## 2027-01-01 — PowerShell backup export correction

- The user ran the committed full-backup exporter on Windows. KAPTURA mirror cloning and exact `main` tree export completed, but `Compress-Archive` rejected the temporary destination because its filename ended in `.partial` rather than `.zip`.
- The run stopped at the first repository (KAPTURA); the other three exports were not started. No ZIP or SHA-256 sidecar was produced by this attempt.
- Corrected the shared exporter to use `.partial.zip` for the temporary archive while retaining collision refusal, post-compression file-existence checking, final rename, and cleanup limited to the temporary artifact.
- The correction is source-committed but still requires a fresh execution on the user's Windows workstation. No ZIP is claimed as generated or verified.

## 2027-01-01 — Full ZIP backup generated

- The user executed the corrected exporter on Windows. The console reported `Verified ZIP` and a SHA-256 sidecar for this repository.
- Filename: `FONTS-FORGE-by-Ethernium_PUBLIC_FULL_BACKUP_20270101T133132Z.zip`.
- Captured `main` commit: `d27de7a83c7cd6db9d4c6215596312e55514d3cf`.
- Recovery branch `backup/pre-consolidation-2027-01-01/main` passed the exporter's expected-SHA check at `396fd58d545a5fbc0848bf2973ed33aa0240b48e`.
- Reported SHA-256: `0e10de7c3bbc8e39492894ca74a067b0d52c73bfb94bf38ebf2e0be3bb225239`.
- Local creation is recorded from the user's PowerShell transcript. Independent archive opening, sidecar comparison and mirror/tree inspection remain pending.

## 2027-01-01 — Independent ZIP verification utility added

- A read-only verifier for the four full ZIP packages was added to `NullaLabs/NullaLabs` as `BACKUP_VERIFY.ps1`.
- It checks expected SHA-256 values against sidecars and recomputed hashes, validates package manifests and archive entries, checks captured `main` and recovery refs, runs `git fsck --full`, and compares extracted source snapshot files with the Git blob SHAs from the captured main tree.
- Verifier source is pinned to commit `6ecd0faec2a4cbddb0130bbe55c3b00744a4a873`; usage instructions are recorded in `NullaLabs/NullaLabs/BACKUP_EXPORT.md`.
- The verifier is specific to the `20270101T133132Z` package set and has not yet been executed. Independent ZIP validation remains pending.

## 2027-01-01 — Verification script compatibility correction

- A source review found that an intermediate edit to `BACKUP_VERIFY.ps1` had left duplicated/incomplete text. That intermediate script was not executed.
- Replaced the verifier in full with a clean Windows PowerShell 5.1-compatible implementation, pinned to immutable source commit `e3606a3882039a705700d58d69cbda14ce8bb120` in `NullaLabs/NullaLabs`.
- The final verifier checks archive SHA-256, package structure and manifest, mirror refs, `git fsck`, and each source file's Git blob SHA against the captured `main` tree.
- The final verifier has not yet been executed; independent validation of the four ZIPs remains pending.

## 2027-01-01 — Verifier replaced after Windows PowerShell parse failure

- The user reported that the preceding verifier failed Windows PowerShell parsing before any ZIP verification began. No ZIP or sidecar was modified by that failed invocation.
- Replaced the verifier with a fully ASCII Windows PowerShell 5.1 implementation in `NullaLabs/NullaLabs`.
- Final verifier commit: `7851661e54f2fd307333d0db7fd61d57b23ef131`; file blob: `5dbf021faa5c1c3a78693884f107ac43eddcb329`.
- Updated central `BACKUP_EXPORT.md` with the immutable URL and a parser preflight command.
- The replacement verifier has not yet been executed. Independent ZIP validation remains pending.