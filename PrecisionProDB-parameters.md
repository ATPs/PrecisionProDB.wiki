# PrecisionProDB command-line parameters

This page documents the main `PrecisionProDB` command in PrecisionProDB 2.5.1. It applies to a source checkout or a matching installed release.

```bash
# Installed package
PrecisionProDB --help

# Source checkout
python src/precisionprodb/PrecisionProDB.py --help
```

The general form is:

```text
PrecisionProDB -m VARIANTS -o PREFIX [options]
```

PrecisionProDB uses SQLite annotation mode by default. Unless `--sqlite NONE` is supplied, it uses `<PREFIX>.sqlite`, creates it when needed, and reuses it on later runs.

| Option | Description |
| --- | --- |
| `-h`, `--help` | Show the current command-line help and exit. |
| `-v`, `--version` | Show the installed PrecisionProDB version and exit. |

## Reference and variant inputs

| Option | Value | Default | Description |
| --- | --- | --- | --- |
| `-m`, `--mutations` | `VARIANTS` | — | Variant input. Use a `.vcf` or `.vcf.gz` file for VCF input; any other filename is read as TSV/TSV.GZ. A TSV needs `chr`, `pos`, `ref`, and `alt` columns, with 1-based positions. A variant string such as `chr1-788418-CAG-C` is also accepted. Multiple VCF paths may be comma-separated or supplied as a quoted glob. A TSV manifest whose first header column is `filepath` is supported for one-VCF-per-sample population input. |
| `-g`, `--genome` | `FASTA` | empty | Reference genome FASTA; gzip-compressed files are accepted. Required when building an annotation SQLite from local files or running legacy non-SQLite mode. |
| `-f`, `--gtf` | `GTF/GFF` | empty | Gene annotation with CDS and exon records; gzip-compressed files are accepted. Required with local reference inputs. |
| `-p`, `--protein` | `FASTA` | empty | Reference protein FASTA matching the annotation; gzip-compressed files are accepted. Required with local reference inputs. |
| `-a`, `--datatype` | `TYPE` | `gtf` | Annotation format: `GENCODE_GTF`, `GENCODE_GFF3`, `RefSeq`, `Ensembl_GTF`, or `gtf`. |
| `-k`, `--protein_keyword` | `ATTRIBUTE` | `auto` | GTF/GFF attribute used to match proteins. With `auto`, PrecisionProDB uses `transcript_id` for GENCODE GTF, `protein_id` for RefSeq, and `Parent` for `gtf` and GENCODE GFF3. |

When an existing annotation SQLite is supplied, `-g`, `-f`, and `-p` are normally unnecessary. The SQLite must have been built from the intended reference annotation and proteins.

## Variant and sample selection

| Option | Value | Default | Description |
| --- | --- | --- | --- |
| `-s`, `--sample` | `NAME[,NAME...]` | first VCF sample | VCF sample to process. For a simple TSV containing only variant rows, all rows are used. A sample-aware TSV may include additional sample columns; select their exact column names, use `ALL_SAMPLES` for all columns beyond `chr`, `pos`, `ref`, `alt`, and `pos_end`, or use `ALL_VARIANTS` to ignore sample genotypes. VCF sample names are comma-separated. Variant strings do not use this option. |
| `-F`, `--no_filter` | flag | disabled | Keep VCF records regardless of the `FILTER` column. By default, only `FILTER=PASS` records are used. |
| `-A`, `--all_chromosomes` | flag | disabled | Include scaffold and fragment contigs. By default, processing is limited to standard chromosomes. |
| `--info_field` | `KEY` | unset | VCF INFO key used for numeric filtering, for example `AF`. Use with `--info_field_thres`. |
| `--info_field_thres` | `NUMBER` | unset | Keep a record when at least one comma-separated value of `--info_field` is greater than or equal to this threshold. Use a nonzero numeric value together with `--info_field`. |

VCF sample names requested with `--sample` must exist in each input VCF; a missing name is an error. Every selected VCF genotype must have a nonempty `GT` value in `FORMAT`. A missing allele (`.`) is treated as reference, and a haploid call such as `1` is represented with a reference allele in the second slot (`1/0`). Genotypes with more than two alleles or mixed phased and unphased separators are errors. `|` keeps the two allele slots in their listed order; `/` also uses the listed order, and PrecisionProDB does not infer phase across records. `ALL_VARIANTS` ignores genotype calls.

Sample-aware TSV files can use one column per haplotype, such as `sample_A__1` and `sample_A__2`, with `0`/`1` values indicating whether each variant is absent or present in that allele. These are the columns emitted by the VCF-to-TSV converter. `--sample` selects exact TSV column names; it does not apply to a basic `chr`, `pos`, `ref`, `alt` variant list.

Multiple VCFs, quoted VCF globs, manifest input, multiple named samples, `ALL_SAMPLES`, and `ALL_VARIANTS` require SQLite mode. A manifest must have `filepath` as its first header column and at least one data row. Each `filepath` must name an existing `.vcf` or `.vcf.gz` file with at least one sample column. The optional `sample` column selects a sample in that VCF and defaults to its first sample. The optional `name_use` column sets the output sample name and defaults to the selected VCF sample name. If default or explicit output names collide, PrecisionProDB tries filenames with the `.vcf`/`.vcf.gz` suffix removed; any remaining collision is an error. The manifest may itself be gzip-compressed.

## Runtime and output

| Option | Value | Default | Description |
| --- | --- | --- | --- |
| `-o`, `--out` | `PREFIX` | `perGeno` | Prefix for output files. A directory may be included and is created if needed. |
| `-t`, `--threads` | `N` | min(20, available CPUs) | Number of worker processes. |
| `--keep_all` | flag | disabled | Keep intermediate files instead of removing the temporary working directory after a successful run. |
| `--force` | flag | disabled | Rebuild generated outputs and intermediates for this prefix after clearing or archiving them. This option is long-only; `-f` is reserved for `--gtf`. External annotation SQLite files are preserved. |
| `--PEFF` | flag | disabled | Write PEFF output with `VariantSimple` annotations. |

See [Outputs of PrecisionProDB](https://github.com/ATPs/PrecisionProDB/wiki/Outputs-of-PrecisionProDB) for the standard output files.

### Reusing an output prefix

PrecisionProDB writes a `<PREFIX>.run.json` receipt in format 3. Repeating a completed run with the same inputs and settings reuses its outputs only when the output files and retained intermediates still match the receipt. Changed inputs or settings, missing or edited outputs, changed intermediates, unverified files for the prefix, incomplete runs, and older receipt formats stop with an error; use a fresh prefix or `--force` to rebuild. A format 1 or 2 receipt cannot validate a current run.

With `--force`, PrecisionProDB removes the generated files and intermediate directory for that prefix before rebuilding. Combining `--keep_all --force` moves those prior files into a timestamped directory under `<PREFIX>.archive/` instead. An existing annotation SQLite is treated as external and preserved, including one named `<PREFIX>.sqlite`, unless a matching format-3 receipt proves that this run built and owns that database. A missing or older receipt does not prove ownership.

## SQLite annotation cache

| Option | Value | Default | Description |
| --- | --- | --- | --- |
| `-S`, `--sqlite` | `PATH` | `<PREFIX>.sqlite` | Annotation SQLite path. A missing file is built from the supplied reference inputs; an existing valid file is reused. An existing database is preserved by `--force` unless a matching format-3 receipt proves that the current prefix owns it. |

Set `--sqlite NONE` only to use the legacy non-SQLite workflow. In that mode, local `-g`, `-f`, and `-p` inputs are required. It cannot be used for peptide mode, multi-VCF inputs, manifests, or multi-sample selection.

## Download and UniProt options

| Option | Value | Default | Description |
| --- | --- | --- | --- |
| `-D`, `--download` | `GENCODE`, `RefSeq`, `Ensembl`, `Uniprot`, or `CHM13` | unset | Download reference files for the selected model when required local reference inputs are absent. `Uniprot` uses Ensembl models to generate altered proteins before matching UniProt sequences. |
| `-U`, `--uniprot` | `FASTA[,FASTA...]` | empty | UniProt protein FASTA file(s), separated by commas. Used with `-D Uniprot`; providing local reference inputs and `-U` avoids the corresponding downloads. |
| `--uniprot_min_len` | `N` | `20` | Minimum matching length when linking UniProt and reference proteins. |

If `-D` is used with local `-g`, `-f`, and `-p` files, PrecisionProDB uses those local reference files instead of downloading them. When using an existing SQLite, omit `-D` unless a download or UniProt matching workflow is intended.

## Novel peptide options

`--peptide` adds altered-protein digestion products that are absent from the canonical proteome under the same digestion profile. It requires SQLite mode and writes `PREFIX.pergeno.peptide_novel.tsv` and `PREFIX.pergeno.peptide_novel.fa` in addition to the normal outputs.

| Option | Value | Default | Description |
| --- | --- | --- | --- |
| `--peptide` | flag | disabled | Enable novel-peptide output. |
| `--peptide-sqlite` | `PATH` | profile-specific path beside the annotation SQLite | Canonical peptide SQLite index. A missing index is built automatically. This option only selects the index path; it does not enable peptide mode by itself. |
| `--peptide-enzyme` | `NAME` | `Trypsin` | Digestion enzyme. |
| `--peptide-missed-cleavages` | `N` | `2` | Maximum missed cleavages. |
| `--peptide-min-length` | `N` | `7` | Minimum peptide length. |
| `--peptide-max-length` | `N` | `35` | Maximum peptide length. |
| `--peptide-specificity` | `full`, `n-specific`, `c-specific`, or `semi` | `full` | Cleavage specificity. |
| `--peptide-initiator-methionine` | `both`, `remove`, or `retain` | `both` | N-terminal methionine handling. |
| `--peptide-isobaric` | flag | disabled | Normalize I to L before peptide comparison and output. |
| `--rebuild-peptide-sqlite` | flag | disabled | Atomically rebuild the selected peptide SQLite index before analysis. Requires `--peptide`. |

The index and analysis settings must have the same digestion profile. PrecisionProDB validates the profile and source annotation SQLite before reusing an index. Do not use `--sqlite NONE` with peptide mode. For examples, additional known FASTA files, and the output schema, see [Novel peptide output](https://github.com/ATPs/PrecisionProDB/wiki/Novel-peptide-output).

## Common combinations

```bash
# Build an annotation SQLite from local files.
PrecisionProDB -m variants.vcf.gz -g genome.fa.gz -f annotation.gtf.gz \
  -p proteins.fa.gz -a GENCODE_GTF -S GENCODE.sqlite -o sample_build

# Reuse that SQLite for a separate analysis output prefix.
PrecisionProDB -m variants.vcf.gz -a GENCODE_GTF \
  -S GENCODE.sqlite -o sample_analysis

# Enable peptide output with a distinct prefix because the run settings differ.
PrecisionProDB -m variants.vcf.gz -a GENCODE_GTF \
  -S GENCODE.sqlite -o sample_peptide --peptide
```

Use a separate output prefix when inputs or settings differ between commands. An unchanged command may safely reuse validated output for its existing prefix; changed settings need a fresh prefix or `--force`.

Use [example scripts of running PrecisionProDB in different mode](https://github.com/ATPs/PrecisionProDB/wiki/example-scripts-of-running-PrecisionProDB-in-different-mode) for complete local-file, downloaded-reference, and annotation-specific workflows.
