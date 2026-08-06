# Transcriptome profile format specification

Transcriptome profiles are tab-delimited text compressed as BGZF.

## Profiles

Profiles start with an isocall generation marker:

```text
#ISOCALL_PROFILE	<isocall-version>
```

For example, Isocall v1.1.0 built from commit `934ae01` will write:

```text
#ISOCALL_PROFILE	1.1.0-934ae01
```

The remaining header records appear in this order:

```text
#ID	<sample>
#CR	<contig>	<length>
```

- One or more `#ID` records define samples and their zero-based indices.
- One or more `#CR` records define contigs, lengths, and the coordinate order
  used by body records and subsequent merges.

### Body records

Profiles share one bundle schema:

```text
<contig>	<start>	<end>	<exons>	<reads>
```

Where `exons` are a comma-separated sequence of:

```text
<start-offset>_<end-offset>_<strand>
```

and `strand` is `+` or `-` and offsets are relative to the bundle start.
`reads` is a comma-separated sequence of:

```text
<start>_<end>_<count>_<sample-index>
```

Bundle records are written in canonical coordinate order. Sample indices refer
to the ordered `#ID` records.
