# isocall profile

The `profile` command generates a transcription profile from an
FLNC BAM aligned to the reference genome. A profile consists of exon structures
extracted from read alignments. FLNC BAMs, containing full-length non-concatemer
reads, are produced by `isoseq refine`, then aligned to the reference genome
with `pbmm2`.

## Basic usage

```bash
isocall profile --reads sample.bam --output sample.gz
```

## Required arguments

| Argument   | Description                                     |
|------------|-------------------------------------------------|
| `--reads`  | Path to a reference-genome-aligned FLNC BAM     |
| `--output` | Output file path (must end with `.gz`; written as BGZF) |

## Optional arguments

| Argument           | Default          | Description                       |
|--------------------|------------------|-----------------------------------|
| `--sample`         | extract from BAM | Sample identifier for the profile |
| `--io-threads`     | 2                | BGZF/BAM IO threads for input and output |

Passing `--sample` is recommended when you want deterministic sample naming.
The `--io-threads` default of `2` is intentionally conservative: `1` disables the
HTSlib thread pool entirely, while `2` enables parallel BAM/BGZF IO without
grabbing many CPUs by default.

## Filtering steps

The profile command applies several filters to ensure only desired alignments
are processed.

- Only primary alignments are used. The following alignment types are skipped:
  - Unmapped reads
  - Supplementary alignments
  - Secondary alignments
- Reads must have at least 95% of their sequence aligned to the reference
  genome. Reads with lower alignment coverage are skipped.

## Sample name resolution

The sample identifier is determined in the following order:

1. Use the value provided via `--sample` if specified
2. Extract from the `@RG` header's `SM` field if a unique sample name is present
3. Use BAM filename if neither of the above is available

## Output format

The command writes a transcriptome profile as a BGZF-compressed,
gzip-compatible file, see the
[transcriptome profile specification](profile-format.md) for details.

These single-sample transcriptome profiles are designed to be combined into a
merged profile with `isocall merge`.
