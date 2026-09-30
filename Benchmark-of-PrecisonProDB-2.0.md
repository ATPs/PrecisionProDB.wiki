# Benchmark

These are historical PrecisionProDB 2.0 measurements from 2024. The timings and resource plots below are retained as originally reported. In current releases, SQLite mode is the default; use `--sqlite NONE` to select the legacy non-SQLite workflow represented by the “without sqlite” results.

Tested with a computing node with AMD EPYC 9754 128-Core Processor and 1TB memory, data were stored on a 4TB NVME SSD (reading speed 7400 MB/sec and writing speed of 6500/sec) with [GENCODE gene models v47](https://www.gencodegenes.org/human/stats_47.html) and [a variant file in text format from gnomAD 3.1](https://github.com/ATPs/PrecisionProDB_references/blob/main/gnomAD3.1/adj.csv.gz) as input.

* Depending on the available resources, a `thread` of 8 to 12 is recommendded.
  * If the variant file is in text format, typical running time will be 8 to 9 minutes
    * If running with the sqlite option enabled, and pre-build the sqlite file before running, the running time will reduce to 4 to 6 minutes.
  * If the variant file is in VCF format, typical running time will be 15 to 20 minutes.
    * If running with the sqlite option enabled, the running time will reduce to 8 to 12 minutes.

# CPU/memory usage 8 threads

## without sqlite

### run without sqlite


<img src="https://github.com/ATPs/PrecisionProDB/blob/master/media/20241115CPU_MEM_vs_time_PrecisonProDB_tsv_no_sqlite.svg" width="900">

## with sqlite

### build sqlite

<img src="https://github.com/ATPs/PrecisionProDB/blob/master/media/20241115CPU_MEM_vs_time_build_sqlite.svg" width="900">

### run with sqlite

<img src="https://github.com/ATPs/PrecisionProDB/blob/master/media/20241115CPU_MEM_vs_time_PrecisonProDB_tsv_with_sqlite.svg" width="900">




## Running time and required memory with different threads

<img src="https://github.com/ATPs/PrecisionProDB/blob/master/media/20241115CPU_MEM_vs_threads_PrecisonProDB_tsv_with_sqlite.svg" width="900">
