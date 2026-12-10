# Changelog

All notable changes to ferrum-meta will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

Commits on `main` after git tag **v0.1.0** (`e34fce4`). The schema YAML that other repositories vendor is unchanged. Consumers should pin **v0.1.0**, not `main`.

### Changed

- Compared GHGA **2.3.0** (2026-11-09) with schema 0.1.0. The core still allows more than one study, does not take GHGA's open file attributes, and does not add the optional FASTQ `read_type`. The note is [docs/ghga-2.3.md](docs/ghga-2.3.md).
- CI installs LinkML **1.12.1** and linkml-runtime **1.12.1** (was 1.9.6 / 1.9.5), and mkdocs-material **9.8.2**. `actions/checkout` and `actions/setup-python` are v7. The validation suite passes on that set. The schema is still 0.1.0.
- The core comment still names GHGA **2.2.0** as the derivation. The 2.3.0 comparison is [docs/ghga-2.3.md](docs/ghga-2.3.md). Schema 0.1.0 did not take those slots.

### Changed

- **FEGA hardware line** — metadata-node example is the Ferrum field board: Raspberry Pi 5, 8 GB, 64-bit, USB SSD or NVMe.
- README: CLI `export` is `shutil.copyfile` of committed fixtures + validate — not a live DRS export.

### Added

- `migrate-assist` (experimental) — CSV/JSON field-name report against GHGA, EGA, H3Africa, pathogen, or EVA. Suggestion only: no DRS, no archive export, no replacement for a manual check.
- `scripts/ferrum_meta_cli.py` — `validate` / `export ghga|ega|h3africa` starter bundles (not archive upload).
- `scripts/export-profile.sh` — GHGA/EGA/H3Africa **starter** bundle. Live DRS ids belong in the consuming product CLI, not this schema repo.

## [0.1.0] - 2026-08-01

Git tag `v0.1.0` peels to `e34fce4920d249fa69109a6d0600123901832eba`. Schema version in YAML remains 0.1.0 (first dated 2026-06-14).

### Added

- **ferrum-core** v0.1.0 — six entity types (Study, Individual, Sample, Experiment, File, Dataset)
- First-class `ConsentType.COMMUNITY` and `StudyType.PATHOGEN_GENOMICS`
- Sequencing platforms BGI/MGI and `BiospecimenType.BUCCAL_SWAB`
- Archive profiles: GHGA, EGA, EVA, H3Africa, pathogen
- Crosswalks: GHGA ↔ EGA/SRA, H3Africa ↔ EGA Webin
- Fixtures: valid YAML/JSON per profile; invalid negative tests
- CI workflow: schema lint, JSON Schema generation, fixture validation, crosswalk checks
- Documentation: design principles, African context, FEGA compatibility, protocol references
- Validation scripts: `validate-fixture.sh`, `check-crosswalks.sh`, `run-tests.sh`

[Unreleased]: https://github.com/SynapticFour/ferrum-meta/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/SynapticFour/ferrum-meta/releases/tag/v0.1.0
