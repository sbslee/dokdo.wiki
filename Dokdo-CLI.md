# Table of Contents

* [Introduction](#Introduction)
* [Commands](#Commands)
    * [collapse](#collapse)
    * [make_manifest](#make_manifest)
    * [add_metadata](#add_metadata)
    * [merge_metadata](#merge_metadata)
    * [summarize](#summarize)










# Introduction <a name="Introduction"></a>

This page describes the Dokdo CLI. Don't forget to activate the conda environment with QIIME 2 before using the Dokdo CLI!

For getting help:

```
$ python3 /path/to/dokdo/cli.py -h
usage: cli.py [-h] command ...

positional arguments:
  command        Name of the command.
    collapse     This command creates seven collapsed ASV tables, one for each
                 taxonomic level.
    make_manifest
                 This command creates a manifest file from a directory
                 containing FASTQ files.
    add_metadata
                 This command adds new columns to an existing sample-metadata
                 file.

optional arguments:
  -h, --help     show this help message and exit
```

For getting command-specific help:

```
$ python3 cli.py collapse -h
usage: cli.py collapse [-h] table taxonomy

This command creates seven collapsed ASV tables, one for each taxonomic level.
The ouput files (level-1.csv through level-7.csv) will be created in the
current directory.

positional arguments:
  table       Path to the input table.qza file.
  taxonomy    Path to the input taxonomy.qza file.

optional arguments:
  -h, --help  show this help message and exit
```










# Commands <a name="Commands"></a>

## collapse <a name="collapse"></a>

```
$ python3 /path/to/dokdo/cli.py collapse -h
usage: cli.py collapse [-h] table taxonomy

This command creates seven collapsed ASV tables, one for each taxonomic level.
The ouput files (level-1.csv through level-7.csv) will be created in the
current directory.

positional arguments:
  table       Path to the input table.qza file.
  taxonomy    Path to the input taxonomy.qza file.

optional arguments:
  -h, --help  show this help message and exit
```










## make_manifest <a name="make_manifest"></a>

```
$ python3 /path/to/dokdo/cli.py make_manifest -h
usage: cli.py make_manifest [-h] fastq_dir output

This command creates a manifest file from a directory containing FASTQ files.
The file names must include either '_R1_001.fastq' or '_R1_002.fastq'. The
word before the first underscore will be set as the sample ID (e.g. 'EXAMPLE'
in EXAMPLE_S1_R1_001.fastq.gz).

positional arguments:
  fastq_dir   Path to the directory containing input FASTQ files (.fastq.gz).
  output      Path to the output manifest file (.tsv).

optional arguments:
  -h, --help  show this help message and exit
```










## add_metadata <a name="add_metadata"></a>

```
$ python3 /path/to/dokdo/cli.py add_metadata -h
usage: cli.py add_metadata [-h] metadata columns output

This command adds new columns to an existing sample-metadata file. The
'metadata' file and the 'columns' file must have at least one overlapping
column.

positional arguments:
  metadata    Path to the input sample-metadata.tsv file.
  columns     Path to a file containing the new columns to be added (.tsv).
              The first row should be column names.
  output      Path to the output sample-metadata.tsv file.

optional arguments:
  -h, --help  show this help message and exit
```










## merge_metadata <a name="merge_metadata"></a>

```
$ python3 /path/to/dokdo/cli.py merge_metadata -h
usage: cli.py merge_metadata [-h] metadata [metadata ...] output

This command merges two or more sample-metadata.tsv files vertically. All
files are assumed to have the same column names.

positional arguments:
  metadata    Paths to the sample-metadata.tsv files to be merged.
  output      Path to the output sample-metadata.tsv file.

optional arguments:
  -h, --help  show this help message and exit
```









## summarize <a name="summarize"></a>

```
$ python3 /path/to/dokdo/cli.py summarize -h
usage: cli.py summarize [-h] [-v] input

This command extracts summary statistics from an Artifact file with the
semantic type `FeatureTable[Frequency]`.

positional arguments:
  input          Path to the input Artifact file.

optional arguments:
  -h, --help     show this help message and exit
  -v, --verbose  Print a verbose version of the results.
```
