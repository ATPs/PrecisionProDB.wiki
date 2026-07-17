# PrecisionProDB command-line parameters

This page documents the main `PrecisionProDB` command in PrecisionProDB 2.4.2. It applies to a source checkout or a matching installed release.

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
| `-m`, `--mutations` | `VARIANTS` | — | Variant input. Use a `.vcf` or `.vcf.gz` file for VCF input; any other filename is read as TSV/TSV.GZ. A TSV needs `chr`, `pos`, `ref`, and `alt` columns, with 1-based positions. A variant string such as `chr1-788418-CAG-C` is also accepted. Multiple VCF paths may be comma-separated or supplied as a quoted glob. |
| `-g`, `--genome` | `FASTA` | empty | Reference genome FASTA; gzip-compressed files are accepted. Required when building an annotation SQLite from local files or running legacy non-SQLite mode. |
| `-f`, `--gtf` | `GTF/GFF` | empty | Gene annotation with CDS and exon records; gzip-compressed files are accepted. Required with local reference inputs. |
| `-p`, `--protein` | `FASTA` | empty | Reference protein FASTA matching the annotation; gzip-compressed files are accepted. Required with local reference inputs. |
| `-a`, `--datatype` | `TYPE` | `gtf` | Annotation format: `GENCODE_GTF`, `GENCODE_GFF3`, `RefSeq`, `Ensembl_GTF`, or `gtf`. |
| `-k`, `--protein_keyword` | `ATTRIBUTE` | `auto` | GTF/GFF attribute used to match proteins. With `auto`, PrecisionProDB uses `transcript_id` for GENCODE GTF, `protein_id` for RefSeq, and `Parent` for `gtf` and GENCODE GFF3. |

When an existing annotation SQLite is supplied, `-g`, `-f`, and `-p` are normally unnecessary. The SQLite must have been built from the intended reference annotation and proteins.

## Variant and sample selection

| Option | Value | Default | Description |
| --- | --- | --- | --- |
| `-s`, `--sample` | `NAME[,NAME...]` | first VCF sample | VCF sample to process. For TSV input, all rows are used. Use `ALL_SAMPLES` for every VCF sample or `ALL_VARIANTS` to ignore sample genotypes. Multiple sample names are comma-separated. Variant strings do not use this option. |
| `-F`, `--no_filter` | flag | disabled | Keep VCF records regardless of the `FILTER` column. By default, only `FILTER=PASS` records are used. |
| `-A`, `--all_chromosomes` | flag | disabled | Include scaffold and fragment contigs. By default, processing is limited to standard chromosomes. |
| `--info_field` | `KEY` | unset | VCF INFO key used for numeric filtering, for example `AF`. Use with `--info_field_thres`. |
| `--info_field_thres` | `NUMBER` | unset | Keep a record when at least one comma-separated value of `--info_field` is greater than or equal to this threshold. Use a nonzero numeric value together with `--info_field`. |

Multiple VCFs, quoted VCF globs, manifest input, multiple named samples, `ALL_SAMPLES`, and `ALL_VARIANTS` require SQLite mode. A VCF manifest is a TSV whose first header column is `filepath`; optional columns are `sample` and `name_use`.

## Runtime and output

| Option | Value | Default | Description |
| --- | --- | --- | --- |
| `-o`, `--out` | `PREFIX` | `perGeno` | Prefix for output files. A directory may be included and is created if needed. |
| `-t`, `--threads` | `N` | min(20, available CPUs) | Number of worker processes. |
| `--keep_all` | flag | disabled | Keep intermediate files instead of removing the temporary working directory after a successful run. |
| `--PEFF` | flag | disabled | Write PEFF output with `VariantSimple` annotations. |

See [Outputs of PrecisionProDB](https://github.com/ATPs/PrecisionProDB/wiki/Outputs-of-PrecisionProDB) for the standard output files.

## SQLite annotation cache

| Option | Value | Default | Description |
| --- | --- | --- | --- |
| `-S`, `--sqlite` | `PATH` | `<PREFIX>.sqlite` | Annotation SQLite path. A missing file is built from the supplied reference inputs; an existing valid file is reused. |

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
# Build or reuse an annotation SQLite from local files.
PrecisionProDB -m variants.vcf.gz -g genome.fa.gz -f annotation.gtf.gz \
  -p proteins.fa.gz -a GENCODE_GTF -S GENCODE.sqlite -o sample

# Reuse an existing annotation SQLite for another sample.
PrecisionProDB -m variants.vcf.gz -a GENCODE_GTF \
  -S GENCODE.sqlite -o sample

# Add globally novel altered-protein peptides.
PrecisionProDB -m variants.vcf.gz -a GENCODE_GTF \
  -S GENCODE.sqlite -o sample --peptide
```

Use [example scripts of running PrecisionProDB in different mode](https://github.com/ATPs/PrecisionProDB/wiki/example-scripts-of-running-PrecisionProDB-in-different-mode) for complete local-file, downloaded-reference, and annotation-specific workflows.
