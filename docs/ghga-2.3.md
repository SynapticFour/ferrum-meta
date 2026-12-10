# GHGA 2.3.0 beside schema 0.1.0

Checked on 2026-12-10 against `ghga-de/ghga-metadata-schema` tags `2.2.0` and `2.3.0` (`src/schema/submission.yaml`). ferrum-core stays version 0.1.0. No slot was added or removed.

GHGA 2.3.0, published 2026-11-09, changes three facts that touch this schema. The rest of that diff is wording, ontology prefix URLs, and generated documentation.

## One study per GHGA submission

`Submission.studies` is now minimum 1 and maximum 1. ferrum-core already requires at least one study and still allows more than one. EGA and the other profiles are not limited to a single study, so the core does not copy GHGA's maximum.

## Attributes on a GHGA file

The GHGA `File` class mixes in `AttributeMixin`, an open list of key/value attributes. ferrum-core `File` stays a fixed list of slots: format, checksums, size, encryption, and an optional DRS URI.

## Read label on a research FASTQ

`ResearchDataFile.read_type` is new. It is optional and recommended. The description is the role of a FASTQ file in a run, for example R1. ferrum-core has one `File` class for FASTQ, VCF, and the other formats, and it does not split research files from processed files. The slot was not added. A later profile can carry it when a FASTQ submission needs the label.

The core comment still names GHGA 2.2.0 as the derivation. That sentence stays true: 2.3.0 was compared, and the 0.1.0 slots did not move.
