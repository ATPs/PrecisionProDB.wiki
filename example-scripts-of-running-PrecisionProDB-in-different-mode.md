# Running PrecisionProDB with the bundled examples

These examples target PrecisionProDB 2.5.1. Run them from the source repository root (`PATH_OF_PRECISIONPRODB`), using Python 3. After installing the package, `PrecisionProDB` and `buildSqlite` can replace `python src/precisionprodb/PrecisionProDB.py` and `python src/precisionprodb/buildSqlite.py`.

SQLite annotation mode is the default. Omitting `-S/--sqlite` creates or reuses `<PREFIX>.sqlite`; use `--sqlite NONE` explicitly for the legacy workflow.

## Choose the reference model

Start with a fresh output directory. Set `work` to a different directory if the example outputs already exist:

```bash
work=wiki_examples
mkdir -p "$work"
```

Run **one** of the following setup blocks before the workflow commands below. The arrays keep the reference and UniProt options together; the commands work in Bash and Zsh.

### GENCODE

```bash
model=GENCODE
reference_args=(
  -g examples/GENCODE/GENCODE.genome.fa.gz
  -f examples/GENCODE/GENCODE.gtf.gz
  -p examples/GENCODE/GENCODE.protein.fa.gz
  -a GENCODE_GTF
)
projection_args=()
```

### Ensembl

```bash
model=Ensembl
reference_args=(
  -g examples/Ensembl/Ensembl.genome.fa.gz
  -f examples/Ensembl/Ensembl.gtf.gz
  -p examples/Ensembl/Ensembl.protein.fa.gz
  -a Ensembl_GTF
)
projection_args=()
```

### RefSeq

```bash
model=RefSeq
reference_args=(
  -g examples/RefSeq/RefSeq.genome.fa.gz
  -f examples/RefSeq/RefSeq.gtf.gz
  -p examples/RefSeq/RefSeq.protein.fa.gz
  -a RefSeq
)
projection_args=()
```

### TransDecoder

```bash
model=TransDecoder
reference_args=(
  -g examples/TransDecoder/TransDecoder.genome.fa.gz
  -f examples/TransDecoder/TransDecoder.transcripts.fa.transdecoder.genome.gff3.gz
  -p examples/TransDecoder/TransDecoder.transcripts.fa.transdecoder.pep.gz
  -a gtf
)
projection_args=()
```

See [An Example of Running TransDecoder](https://github.com/ATPs/PrecisionProDB/wiki/An-Example-of-Running-TransDecoder) for preparing your own TransDecoder proteins and annotations.

### UniProt

UniProt matching uses Ensembl gene models first. All reference files are supplied locally here, so `-D Uniprot` enables matching without downloading them.

```bash
model=UniProt
reference_args=(
  -g examples/Ensembl/Ensembl.genome.fa.gz
  -f examples/Ensembl/Ensembl.gtf.gz
  -p examples/Ensembl/Ensembl.protein.fa.gz
  -a Ensembl_GTF
)
projection_args=(-D Uniprot -U examples/UniProt/UniProt.protein.fa.gz)
```

## Build an annotation SQLite during analysis

These commands use default SQLite mode. TSV and VCF runs have separate output prefixes and therefore separate default annotation databases.

```bash
python src/precisionprodb/PrecisionProDB.py \
  -m examples/gnomAD.variant.txt.gz "${reference_args[@]}" "${projection_args[@]}" \
  -o "$work/$model.tsv.default" --PEFF -t 4

python src/precisionprodb/PrecisionProDB.py \
  -m examples/celline.vcf.gz "${reference_args[@]}" "${projection_args[@]}" \
  -o "$work/$model.vcf.default" --PEFF -t 4
```

To select the database path yourself, add `-S "$work/$model.one-step.sqlite"` to one of these commands when that database does not yet exist. Later analyses can reuse that path.

## Build once, then reuse the annotation SQLite

Run the build command once. If the database already exists, skip the build and run the analyses directly. `buildSqlite` refuses to replace an existing database unless `--force` is supplied; a forced replacement is built before it is installed.

```bash
python src/precisionprodb/buildSqlite.py \
  "${reference_args[@]}" -S "$work/$model.prebuilt.sqlite" \
  -o "$work/$model.prebuilt.build" -t 4

python src/precisionprodb/PrecisionProDB.py \
  -m examples/gnomAD.variant.txt.gz "${reference_args[@]}" "${projection_args[@]}" \
  -S "$work/$model.prebuilt.sqlite" -o "$work/$model.tsv.reuse" --PEFF -t 4

python src/precisionprodb/PrecisionProDB.py \
  -m examples/celline.vcf.gz "${reference_args[@]}" "${projection_args[@]}" \
  -S "$work/$model.prebuilt.sqlite" -o "$work/$model.vcf.reuse" --PEFF -t 4
```

Local reference arguments are retained here so the same commands also supply the FASTA files used for PEFF and UniProt matching. For ordinary analysis with an existing database, `-g`, `-f`, and `-p` are normally unnecessary; keep the corresponding `-a` setting.

## Legacy analysis without SQLite

The legacy workflow accepts a TSV or a single VCF with a single selected sample. These examples explicitly disable SQLite:

```bash
python src/precisionprodb/PrecisionProDB.py \
  -m examples/gnomAD.variant.txt.gz "${reference_args[@]}" "${projection_args[@]}" \
  --sqlite NONE -o "$work/$model.tsv.legacy" --PEFF -t 4

python src/precisionprodb/PrecisionProDB.py \
  -m examples/celline.vcf.gz "${reference_args[@]}" "${projection_args[@]}" \
  --sqlite NONE -o "$work/$model.vcf.legacy" --PEFF -t 4
```

Do not use this mode for variant strings, multi-VCF inputs, VCF manifests, multi-sample selection, or peptide output.

## Direct variant strings with SQLite

The same annotation models support direct variant strings, either building a database during analysis or reusing the prebuilt one:

```bash
python src/precisionprodb/PrecisionProDB.py \
  -m 'chr1-942451-T-C,1-6253878-C-T,1-2194700-C-G,1-1719406-G-A' \
  "${reference_args[@]}" -o "$work/$model.str.default" --PEFF -t 4

python src/precisionprodb/PrecisionProDB.py \
  -m 'chr1-942451-T-C,1-6253878-C-T,1-2194700-C-G,1-1719406-G-A' \
  "${reference_args[@]}" -S "$work/$model.prebuilt.sqlite" \
  -o "$work/$model.str.reuse" --PEFF -t 4
```

Variant strings do not use `--sample`. UniProt projection is not supported for this input type: with the UniProt setup above, these commands report changes in the Ensembl reference proteins and produce Ensembl PEFF output.

## Samples, peptides, and downloaded references

For a named VCF sample, add `-s SAMPLE_NAME`; the name must occur in the VCF header. SQLite mode also accepts comma-separated names, `ALL_SAMPLES`, and `ALL_VARIANTS`. See [PrecisionProDB parameters](https://github.com/ATPs/PrecisionProDB/wiki/PrecisionProDB-parameters) for genotype handling and plain or gzip-compressed VCF manifests.

With the GENCODE setup and prebuilt database, peptide output can be added under a separate prefix:

```bash
python src/precisionprodb/PrecisionProDB.py \
  -m examples/celline.vcf.gz "${reference_args[@]}" \
  -S "$work/$model.prebuilt.sqlite" -o "$work/$model.vcf.peptide" \
  --peptide -t 4
```

See [Novel peptide output](https://github.com/ATPs/PrecisionProDB/wiki/Novel-peptide-output) for digestion profiles and canonical peptide indexes.

For full human references downloaded automatically, use a separate prefix and omit the local reference arguments:

```bash
python src/precisionprodb/PrecisionProDB.py \
  -m variants.vcf.gz -D GENCODE -o downloaded_sample -t 4
```

`-D` also accepts `RefSeq`, `Ensembl`, `Uniprot`, and `CHM13`; choose a reference assembly compatible with the variant coordinates.

## Rerunning commands and checking the complete example matrix

An unchanged completed command reuses validated outputs. Changed inputs, settings, outputs, or retained intermediates require a fresh prefix or `--force`. For example, append `--force --keep_all` to an analysis command to archive previous generated files under `<PREFIX>.archive/` before rebuilding. An existing SQLite database is preserved unless a matching format-3 run receipt records ownership by that run. `--force` has no short form: `-f` selects the annotation file.

The standalone converter also validates its cache receipt before reusing `.done` files; use `vcf2mutation --force` to rebuild a stale conversion.

The maintained test driver covers the annotation/input/mode combinations above. Use a fresh output directory; it exits nonzero if a command or output validation fails:

```bash
python src/precisionprodb/PrecisionProDB_test.py \
  -s "$PWD" -o wiki_example_matrix
```

[Existing test outputs](https://github.com/ATPs/PrecisionProDB/tree/master/test_output) include the running summary and example products. See [Outputs of PrecisionProDB](https://github.com/ATPs/PrecisionProDB/wiki/Outputs-of-PrecisionProDB) for their interpretation.
