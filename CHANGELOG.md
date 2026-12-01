# Changelog

## 1.4.0 (2026-11-24)

- Added an RT-switching filter (on by default) that removes novel isoforms with
  a junction that looks like a reverse-transcriptase template-switching
  artifact. Only junctions with both splice sites unannotated are tested (see
  "RT-switching filter" in [`docs/call.md`](docs/call.md)).
- Added a contained caller (off by default) that reports truncated versions of
  called isoforms (incomplete splice matches) as isoforms (see "Contained
  caller" in [`docs/call.md`](docs/call.md)).
- Changed read counting so that each read counts toward at most one
  transcript, the shortest compatible one it fits inside. This changes
  `count_matrix.txt`, and `assign-reads` now writes one line per read (see
  [`docs/assign-reads.md`](docs/assign-reads.md)).
- Changed `extend_known_ends` to report each read-supported intron chain once.
- Restricted internal-priming rescue to the annotated TTS of known isoforms
  that the reads identified, on the same gene and strand.
- Changed the `yolo` preset to also turn off the RT-switching filter, turn on
  the contained caller, and set `sampling.min_read_fraction = 1.0`.

## 1.3.0 (2026-08-06)

- Improved speed and memory use of `profile`, `merge` and especially `call`.
- Added a version header to profile files, and validate them more strictly.
- Made the choice among equally scored annotations deterministic.

## 1.2.0 (2026-07-28)

- Added configuration presets. Parameters of `call` can now be set only in the
  configuration file.
- Added support for known-isoform GTFs with genes that have multiple gene
  symbols.
- Added contig order validation to `merge`.

## 1.1.0 (2026-07-13)

- Added the `assign-reads` subcommand, which assigns reads to transcripts (see
  [`docs/assign-reads.md`](docs/assign-reads.md)).
- Fixed bugs in single-exon isoform calling.

## 1.0.0 (2026-07-02)

- Added novel gene calling: groups of reads that don't overlap an annotated
  gene are reported as novel genes.
- Changed naming of novel transcripts to `<gene_id>|T1`, `<gene_id>|T2`, …
  Novel genes are named `GENE|<seqid>:<start>-<end>|<f/r>` (1-based,
  inclusive).
- Added `terminal_trim_fraction` (default 0.10), which ignores the most extreme
  read ends when setting multi-exon isoform boundaries. `extend_known_ends`
  now uses it and never shrinks known ends.
- Replaced the mono-exonic caller with gap-based clustering. `bin_width`,
  `window_bp`, `min_count` and `z_min` are replaced by `max_3p_gap` (default
  20), `min_support` (default 10) and `five_prime_trim_fraction` (default
  0.05).
- All contigs are now processed. Removed `--use-all-chroms` and `--skip-mito`
  from `profile` and `call`.

## 0.17.0 (2026-05-01)

- Changed the count matrix to count full splice matches only for multi-exon
  isoforms, and fully contained single-exon reads for single-exon isoforms.

## 0.16.1 (2026-04-28)

- Added the `closest_known.txt` output, which reports the closest known isoform
  for each novel isoform.
- Updated the default filtering parameters and improved the filtering logic.
- Added `--io-threads` to `profile` and `merge`.
- Made `prep-isoforms` fully deterministic.
- Added `isocall_comparator`, a utility for comparing two isocall versions.

## 0.15.0 (2026-02-23)

- Added a more efficient isoform calling algorithm.
- Set `max_bundles_per_gene` to 100.
- Stopped reporting novel transcripts on chrM. All known chrM isoforms are
  reported instead, even without read support.

## 0.14.0 (2026-02-02)

- Made `call` configurable (see [`docs/call.md`](docs/call.md)).
- Added `extend_known_ends` in `[multi_exonic_caller]`, which adjusts the ends
  of known isoforms based on reads.

## 0.13.0 (2026-01-22)

- Added basic calling of mono-exonic isoforms.
- Added an internal priming filter.
- Changed read-to-isoform assignment to ignore UTR lengths.
- Added a CLI option to disable the chromosome name filter.
- Added support for minimap2 BAMs.

## 0.10.0 (2025-11-25)

- Added isoform filtering.
- Improved runtime with various optimizations and heuristics.
- Made gene names optional in the known-isoform GTF.

## 0.7.0 (2025-09-03)

- Added the read count matrix.
- Stored sample names in the joint profile.
- Fixed multiple bugs.

## 0.5.0 (2025-07-08)

- Refactored the `profile` and `merge` commands.
- Renamed some CLI arguments.
- Made `call` group isoforms less aggressively.

## 0.4.2 (2025-05-06)

- Kept the IDs of known isoforms.
- Fixed a bug in bundle filtering.

## 0.4.1 (2025-05-03)

- Fixed `merge` skipping the last batch of reads.

## 0.4.0 (2025-05-02)

- Added basic isoform calling.
- Removed CIGARs from bundles.
- Fixed various bugs.

## 0.3.0 (2025-04-18)

- First release.
