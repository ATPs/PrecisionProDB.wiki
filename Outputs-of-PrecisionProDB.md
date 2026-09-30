# Outputs of PrecisionProDB

This page describes PrecisionProDB 2.5.1. Biological results depend on the input and selected options; annotation databases, run receipts, and conversion caches are described separately below.

## Ensembl, GENCODE, RefSeq, and GTF gene annotations

### Variant file in text format

Run this example from the source repository root:

```bash
python src/precisionprodb/PrecisionProDB.py \
  -m examples/gnomAD.variant.txt.gz \
  -g examples/GENCODE/GENCODE.genome.fa.gz \
  -p examples/GENCODE/GENCODE.protein.fa.gz \
  -f examples/GENCODE/GENCODE.gtf.gz -a GENCODE_GTF \
  -o wiki_outputs/text_variant -t 4
```

The main biological outputs are:

- `text_variant.pergeno.aa_mutations.csv`: tab-separated amino acid change annotations. See [PREFIX.pergeno.aa_mutations.csv](https://github.com/ATPs/PrecisionProDB/wiki/PREFIX.pergeno.aa_mutations.csv) for the columns.
- `text_variant.pergeno.protein_all.fa`: proteins after incorporating the variants, including unchanged reference proteins.
- `text_variant.pergeno.protein_changed.fa`: proteins whose sequences differ from the reference proteins.

These files are written below `wiki_outputs/`. FASTA descriptions indicate `changed` or `unchanged`, separated from the identifier or description by a tab (`\t`). The mutation table's `protein_id_fasta` values match the corresponding identifiers in the changed-protein FASTA exactly; treat identifiers as strings when loading the table.

### Variant file in VCF format: default SQLite mode

```bash
python src/precisionprodb/PrecisionProDB.py \
  -m examples/celline.vcf.gz \
  -g examples/GENCODE/GENCODE.genome.fa.gz \
  -p examples/GENCODE/GENCODE.protein.fa.gz \
  -f examples/GENCODE/GENCODE.gtf.gz -a GENCODE_GTF \
  -o wiki_outputs/vcf_variant -t 4
```

This produces the same three main biological outputs under the `vcf_variant` prefix. VCF conversion writes `vcf_variant.vcf2mutation.tsv`, which contains genomic alleles and the selected sample's two allele columns (or columns for multiple selected samples). Conversion cache files include `.tsv.done` and `.tsv.cache.json`.

SQLite output identifiers may have suffixes such as `__1` and `__2` to distinguish different mutation patterns for the same protein. These numbers are not fixed haplotype labels. When sample information is retained, the mutation table's `individual` column identifies the contributing sample/allele columns, such as `HEK293__1` and `HEK293__2`; shared patterns can list multiple contributors separated by commas. Use that column to interpret sample membership.

The first VCF sample is selected by default. Add `-s SAMPLE_NAME` to select another sample; see [PrecisionProDB parameters](https://github.com/ATPs/PrecisionProDB/wiki/PrecisionProDB-parameters) for genotype and phasing rules.

### Variant file in VCF format: legacy mode

To select the legacy workflow, add `--sqlite NONE` and use a separate prefix:

```bash
python src/precisionprodb/PrecisionProDB.py \
  -m examples/celline.vcf.gz \
  -g examples/GENCODE/GENCODE.genome.fa.gz \
  -p examples/GENCODE/GENCODE.protein.fa.gz \
  -f examples/GENCODE/GENCODE.gtf.gz -a GENCODE_GTF \
  --sqlite NONE -o wiki_outputs/vcf_legacy -t 4
```

In addition to the main biological outputs, this mode writes:

- `vcf_legacy.vcf2mutation_1.tsv`: genomic variants from the first genotype allele slot.
- `vcf_legacy.vcf2mutation_2.tsv`: genomic variants from the second genotype allele slot.

Each table has `chr`, `pos`, `ref`, and `alt` columns. Positions are 1-based, as in the VCF. In this legacy mode, altered FASTA identifiers use `__1` or `__2` for the corresponding allele slot and `__12` when the two results are combined. The mutation table also records the contributing slots in `batch`. Unphased genotypes do not establish biological phase across records.

### Valid inputs with no amino acid changes

A successful reference-only run still writes the main outputs: the mutation table has a header and no data rows, the changed-protein FASTA is empty, and the all-protein FASTA retains reference proteins. Empty changed outputs alone do not indicate a failed run. Optional peptide outputs can likewise be empty when no novel peptides are found.

## Annotation databases, receipts, and intermediates

- `<PREFIX>.sqlite` is the default annotation database when `-S` is omitted. A supplied `-S PATH` selects another database; an existing valid database is reused.
- `<PREFIX>.run.json` records run state and, after completion, the validated inputs, settings, and outputs. Keep it with the outputs if you want to reuse the same prefix. Changed or missing artifacts, incomplete runs, and incompatible old receipts require a fresh prefix or `--force`.
- `<PREFIX>_temp/` holds run intermediates and is normally removed after success. `--keep_all` retains it. Legacy VCF haplotype work is stored below `<PREFIX>_temp/haplotypes/`.
- `--keep_all --force` moves previous generated files into `<PREFIX>.archive/` before rebuilding. Existing annotation databases are preserved unless a compatible format-3 receipt proves ownership by the run, including at the default database path.

Peptide mode uses a separate canonical peptide SQLite index, described on [Novel peptide output](https://github.com/ATPs/PrecisionProDB/wiki/Novel-peptide-output). It is distinct from the annotation database and biological output files.

## UniProt models

For file-based inputs with `-D Uniprot`, Ensembl models first generate altered proteins, then reference sequences are matched to UniProt. UniProt proteins without matching reference sequences remain unchanged. The normal Ensembl outputs are retained, and these UniProt files are added:

- `PREFIX.uniprot_all.fa`: UniProt proteins after incorporating the variants, including unchanged proteins.
- `PREFIX.uniprot_changed.fa`: altered UniProt proteins.
- `PREFIX.uniprot_changed.tsv`: links between UniProt identifiers and the reference protein identifiers contributing altered sequences, with columns `uniprot_id` and `ref_id`.

When multiple reference identifiers share a matching sequence, all contributing relationships are preserved. Distinct alternative protein sequences are retained, with stable numbered suffixes when necessary; the relationship table can therefore contain several rows for one UniProt identifier. An unchanged reference sequence can also be retained alongside altered alternatives.

UniProt projection is not supported for direct variant-string input; that workflow produces the underlying reference-model outputs.

## PEFF output (`--PEFF`)

`--PEFF` adds [PEFF](https://www.psidev.info/peff) files with `\VariantSimple` annotations derived from `variant_AA` in the mutation table:

- `PREFIX.pergeno.protein_PEFF.fa`: PEFF output for the reference gene models.
- `PREFIX.uniprot_PEFF.fa`: additional UniProt PEFF output for a file-based UniProt workflow.

When several matching reference models contribute to a UniProt protein, their simple-variant annotations are combined.

## Novel peptide outputs (`--peptide`)

In SQLite annotation mode, `--peptide` adds:

- `PREFIX.pergeno.peptide_novel.tsv`: one row per mapping of a globally novel peptide to an altered protein, including mutation annotations, altered-protein coordinates, and the digestion profile.
- `PREFIX.pergeno.peptide_novel.fa`: one nonredundant FASTA entry per peptide. Its header is `PPDBpep_######|n_mappings=N`, where `N` is the number of TSV mappings for that peptide.

These files supplement the normal protein and mutation outputs. Detailed commands and the complete schema are on [Novel peptide output](https://github.com/ATPs/PrecisionProDB/wiki/Novel-peptide-output).
