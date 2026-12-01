# isocall assign-reads

The `assign-reads` command determines which reads support which transcripts. For
every read in the input BAM file, it outputs the transcript(s) that the read is
compatible with.

## Usage

```bash
isocall assign-reads --reads sample.bam --gtf transcripts.gtf --output pairs.tsv.gz
```

The GTF file is expected to be produced by the `isocall call` command. Both
plain and gzip-compressed GTFs are accepted.

## Required arguments

| Argument   | Description                                       |
|------------|---------------------------------------------------|
| `--reads`  | An aligned BAM file                               |
| `--gtf`    | GTF with transcript annotations                   |
| `--output` | Output BGZF-compressed file (must end with `.gz`) |

## Optional arguments

| Argument       | Default | Description                              |
|----------------|---------|------------------------------------------|
| `--io-threads` | 2       | BGZF/BAM IO threads for input and output |

## Read filtering

`assign-reads` uses the same read filtering rules as `isocall profile`:

- Only primary alignments are used.
- Reads must have at least 95% of their sequence aligned to the reference
  genome.

## Assignment rule

A read's exon structure is extracted from its alignment CIGAR string and
compared with the transcripts in the GTF file:

- Read and transcript must be on the same strand.
- A read's compatible transcripts are those with the identical intron chain
  (multi-exon reads) or the single-exon transcripts that fully contain it
  (single-exon reads).
- Each read is assigned to exactly one compatible transcript:
  - nested in at least one compatible transcript: the shortest of those;
  - nested in none (multi-exon reads only): the transcript the read would fit
    inside after the least trimming of its ends;
  - remaining ties are broken by transcript id.
  - Reads with no compatible transcript are not reported.

## Output format

A BGZF-compressed, tab-delimited file with one line per assigned read:

```text
transcript_id read_id
```

Lines are emitted in the order reads are encountered in the BAM, so the output
is deterministic for a given input.
