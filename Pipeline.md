# DADA2
## fq2asv

```
Rscript fq2asv.R fastq_dir output_dir tirmF trimR
```

## asv2tax

```
Rscript asv2tax.R asv_file taxa_file species_file output_file
```

# QIIME2
## Make a Manifest File
```
python3 wando.py --command MakeManifest \
--input-path [FASTQ directory] \
--output-path [manifest file]
```

## Import and Visualize FASTQ files
```
qiime tools import \
--type 'SampleData[PairedEndSequencesWithQuality]' \
--input-path manifest_file.tsv \
--output-path paired-end-demux.qza \
--input-format PairedEndFastqManifestPhred33V2

qiime demux summarize \
--i-data paired-end-demux.qza \
--o-visualization demux.qzv
```