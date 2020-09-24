# Table of Contents

* [Introduction](#intro)
* [Remove Adapters and Primers](#cutadapt)

# Introduction <a name="intro"></a>

This page contains information on the QIIME command line interface (CLI) which I find useful. For the full description, you should visit the QIIME2 doc page.

# Remove Adapters and Primers <a name="cutadapt"></a>

The following command will remove the 341F (17bp) and 805R (21bp) primers. Link to the QIIME doc. Link to 

```
qiime cutadapt trim-paired \
--i-demultiplexed-sequences paired-end-demux.qza \
--o-trimmed-sequences paired-end-demux-trimmed.qza \
--p-front-f CCTACGGGNGGCWGCAG \
--p-front-r GACTACHVGGGTATCTAATCC
```