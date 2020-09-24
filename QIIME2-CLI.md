# Table of Contents

* [Introduction](#intro)
* [Remove Adapters and Primers](#cutadapt)

# Introduction <a name="intro"></a>

This page documents select information and resources pertaining the QIIME command line interface (CLI) that are useful to me. That said, things written on this page may not be always applicable or even appropriate for your specific case. For full description, you should visit the QIIME2 docs [page](https://docs.qiime2.org/2020.8/).

# Remove Adapters and Primers <a name="cutadapt"></a>

Removal of adapters and primers from raw sequence data is important for downstream analyses, such as amplicon sequence variation (ASV) identification and taxonomy classification. We can easily achieve this with the `qiime cutadapt` [command](https://docs.qiime2.org/2020.8/plugins/available/cutadapt/). 

However, I almost never use it for two reasons. First, I usually don't have to deal with adapters at all because the raw data in my case are FASTQ files that have been already demultiplexed with adapters removed in the process. Second, since the primers we use isn’t of variable length, using the `--p-trim-left-f` and `--p-trim-left-r` options when running DADA2 is much easier and also helps avoid sequencing error slipping through ([ref](https://forum.qiime2.org/t/cutadapt-trim-paired-vs-dada2-option-p-trim-left-help-with-interpretation-of-cutadapt-output/10101/2)).

In case I ever need to use the `qiime cutadapt` command, here is how I would do: The following command will remove the 341F (17bp) and 805R (21bp) primers.

```
qiime cutadapt trim-paired \
--i-demultiplexed-sequences paired-end-demux.qza \
--o-trimmed-sequences paired-end-demux-trimmed.qza \
--p-front-f CCTACGGGNGGCWGCAG \
--p-front-r GACTACHVGGGTATCTAATCC \
--verbose
```

# ASV Identification

```
qiime dada2 denoise-paired \
--i-demultiplexed-seqs paired-end-demux.qza \
--p-trunc-len-f 245 \
--p-trunc-len-r 240 \
--p-trim-left-f 17 \
--p-trim-left-r 21 \
--o-table table.qza \
--o-representative-sequences rep-seqs.qza \
--o-denoising-stats denoising-stats.qza
```