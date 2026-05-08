# extract-invariant-vcf

Python CLI tool that merges invariant and polymorphic sites from an ipyrad `.loci` alignment file into a single VCF. Required for running [pixy](https://pixy.readthedocs.io/) (population genetics statistics that need all-sites VCFs, not just variant sites).

## Requirements

Python 3.9+ (standard library only — no extra packages needed).

## Usage

```
extract_invariant_vcf.py INPUT_LOCI -o OUTPUT_VCF --template-vcf TEMPLATE_VCF [--samples-file SAMPLES]
```

| Argument | Required | Description |
|---|---|---|
| `INPUT_LOCI` | yes | ipyrad `.loci` file |
| `-o / --output` | no | Output VCF path (default: `sites.vcf`) |
| `--template-vcf` | yes | ipyrad variant VCF (`.vcf` or `.vcf.gz`). REF/ALT/GT for polymorphic sites are taken from here. The set of `(CHROM, POS)` must exactly match variable columns in the `.loci` file. |
| `--samples-file` | no | One sample name per line. Restricts output columns to these samples (classification uses all samples in the locus). |

### Example

```bash
python extract_invariant_vcf.py assembly.loci \
    -o all_sites.vcf \
    --template-vcf assembly.vcf.gz \
    --samples-file samples_to_keep.txt
```

## Output

VCF 4.2 with:
- `INFO/INVARIANT` flag for conserved sites
- `INFO/POLYMORPHIC` flag for variant sites (REF/ALT/GT from template VCF)
- `INFO/NS` = number of samples with a valid A/C/G/T call at the site
- `FORMAT/GT` genotypes

Rows are in `.loci` order (locus by locus, column by column), not sorted by chromosome/position. Pass through `vcf-sort | bgzip` before indexing if downstream tools require sorted input.

## How it works

Two-pass streaming over the `.loci` file to keep memory usage low:

1. **Pass 1** — identify all variable `(CHROM, POS)` and verify they match the template VCF exactly
2. **Pass 2** — write the VCF, emitting `INVARIANT` rows from the alignment and `POLYMORPHIC` rows from the template

A site is **invariant** when all A/C/G/T calls in the column are the same base and no sample has an IUPAC ambiguity code (R/Y/S/W/K/M). Otherwise the site is **variable**.

Supports both reference-mapped (`.loci` trailer `|N:CHROM:START-END|`) and de novo (`|locus_number|`) ipyrad assemblies.
