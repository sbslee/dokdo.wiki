# Table of Contents

* [Introduction](#Introduction)
* [Commands](#Commands)
    * [collapse](#collapse)
    * [tax2seq](#tax2seq)
    * [make_manifest](#make_manifest)
    * [add_metadata](#add_metadata)
    * [merge_metadata](#merge_metadata)










# Introduction <a name="Introduction"></a>

Before using the Dokdo command line interface (CLI), you need to activate the conda environment with QIIME2:

```
$ conda activate <environment_name>
```

For getting help:

```
$ python3 /path/to/dokdo/cli.py -h
usage: cli.py [-h] command ...

positional arguments:
  command        Name of the command.
    collapse     This command creates seven collapsed ASV tables, one for each
                 taxonomic level.
    tax2seq      This command returns the mapping between observed ASVs and
                 taxonomic classifications.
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










## tax2seq <a name="tax2seq"></a>

```
$ python3 /path/to/dokdo/cli.py tax2seq -h
usage: cli.py tax2seq [-h] taxonomy rep_seqs output

This command returns the mapping between observed ASVs and taxonomic
classifications.

positional arguments:
  taxonomy    Path to the input taxonomy.qza file.
  rep_seqs    Path to the input rep-seqs.qza file.
  output      Path to the output mapping file (.csv).

optional arguments:
  -h, --help  show this help message and exit
```

Below shows a simple example run.

```
$ python3 /Users/seungbeenlee/Desktop/dokdo/cli.py tax2seq \
/Users/seungbeenlee/Desktop/dokdo.wiki/examples/moving-pictures-tutorial/taxonomy.qza \
/Users/seungbeenlee/Desktop/dokdo.wiki/examples/moving-pictures-tutorial/rep-seqs-dada2.qza \
/Users/seungbeenlee/Desktop/dokdo.wiki/examples/outputs/tax2seq.csv
```

To return:

```
$ head /Users/seungbeenlee/Desktop/dokdo.wiki/examples/outputs/tax2seq.csv
Feature ID,Taxon,Confidence,Sequence
4b5eeb300368260019c1fbc7a3c718fc,k__Bacteria; p__Bacteroidetes; c__Bacteroidia; o__Bacteroidales; f__Bacteroidaceae; g__Bacteroides; s__,0.9916072061317569,TACGGAGGATCCGAGCGTTATCCGGATTTATTGGGTTTAAAGGGAGCGTAGATGGATGTTTAAGTCAGTTGTGAAAGTTTGCGGCTCAACCGTAAAATTGCAGTTGATACTGGATATCTT
fe30ff0f71a38a39cf1717ec2be3a2fc,k__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Neisseriales; f__Neisseriaceae; g__Neisseria,0.9828628450807841,TACGTAGGGTGCGAGCGTTAATCGGAATTACTGGGCGTAAAGCGAGCGCAGACGGTTACTTAAGCAGGATGTGAAATCCCCGGGCTCAACCTGGGAACTGCGTTCTGAACTGGGTGACTA
d29fe3c70564fc0f69f2c03e0d1e5561,k__Bacteria; p__Firmicutes; c__Bacilli; o__Lactobacillales; f__Streptococcaceae; g__Streptococcus,0.9999999997604924,TACGTAGGTCCCGAGCGTTGTCCGGATTTATTGGGCGTAAAGCGAGCGCAGGCGGTTAGATAAGTCTGAAGTTAAAGGCTGTGGCTTAACCATAGTACGCTTTGGAAACTGTTTAACTTG
868528ca947bc57b69ffdf83e6b73bae,k__Bacteria; p__Bacteroidetes; c__Bacteroidia; o__Bacteroidales; f__Bacteroidaceae; g__Bacteroides; s__,0.9858975018911791,TACGGAGGATCCGAGCGTTATCCGGATTTATTGGGTTTAAAGGGAGCGTAGATGGATGTTTAAGTCAGTTGTGAAAGTTTGCGGCTCAACCGTAAAATTGCAGTTGATACTGGATGTCTT
154709e160e8cada6bfb21115acc80f5,k__Bacteria; p__Bacteroidetes; c__Bacteroidia; o__Bacteroidales; f__Bacteroidaceae; g__Bacteroides,0.9999998925520823,TACGGAGGATCCGAGCGTTATCCGGATTTATTGGGTTTAAAGGGAGCGTAGGTGGATTGTTAAGTCAGTTGTGAAAGTTTGCGGCTCAACCGTAAAATTGCAGTTGAAACTGGCAGTCTT
1d2e5f3444ca750c85302ceee2473331,k__Bacteria; p__Proteobacteria; c__Gammaproteobacteria; o__Pasteurellales; f__Pasteurellaceae; g__Haemophilus; s__parainfluenzae,0.8948132716830166,TACGGAGGGTGCGAGCGTTAATCGGAATAACTGGGCGTAAAGGGCACGCAGGCGGTGACTTAAGTGAGGTGTGAAAGCCCCGGGCTTAACCTGGGAATTGCATTTCATACTGGGTCGCTA
0305a4993ecf2d8ef4149fdfc7592603,k__Bacteria; p__Bacteroidetes; c__Bacteroidia; o__Bacteroidales; f__Bacteroidaceae; g__Bacteroides; s__uniformis,0.9803921602736219,TACGGAGGATCCGAGCGTTATCCGGATTTATTGGGTTTAAAGGGAGCGTAGGCGGACGCTTAAGTCAGTTGTGAAAGTTTGCGGCTCAACCGTAAAATTGCAGTTGATACTGGGTGTCTT
cb2fe0146e2fbcb101050edb996a0ee2,k__Bacteria; p__Firmicutes; c__Bacilli,0.9999998798055704,TACGTAGGTGGCAAGCGTTATCCGGAATTATTGGGCGTAAAGCGCGCGTAGGCGGTTTTTTAAGTCTGATGTGAAAGCCCACGGCTCAACCGTGGAGGGTCATTGGAAACTGGAAAACTT
997056ba80681bbbdd5d09aa591eadc0,k__Bacteria; p__Fusobacteria; c__Fusobacteriia; o__Fusobacteriales; f__Fusobacteriaceae; g__Fusobacterium; s__,0.9999995195078828,TACGTATGTCACAAGCGTTATCCGGATTTATTGGGCGTAAAGCGCGTCTAGGTGGTTATGTAAGTCTGATGTGAAAATGCAGGGCTCAACTCTGTATTGCGTTGGAAACTGCATGACTAG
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









