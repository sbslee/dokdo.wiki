```
python3 dokdo/wando.py --command pipeline-init \
--i-fastq TEXT [FASTQ directory, required]

qsub [options] qsubme-pipeline-init.sh
```

```
python3 dokdo/wando.py --command pipeline-fastq2asv \
--p-trunc-len-f INTEGER [DADA2 parameter, default: 0] \
--p-trunc-len-r INTEGER [DADA2 parameter, default: 0] \
--p-trim-left-f INTEGER [DADA2 parameter, default: 0] \
--p-trim-left-r INTEGER [DADA2 parameter, default: 0] \
--p-n-threads INTEGER [DADA2 parameter, default: 1]

qsub [options] qsubme-pipeline-fastq2asv.sh
```

You can find the detailed explanation of the above arguments in the documentation for ```qiime dada2 denoise-paired``` (click [here](https://docs.qiime2.org/2019.10/plugins/available/dada2/denoise-paired/)).

The following command will run all of the core analyses. Note that ```--p-classifier``` is required (e.g. ```silva-138-99-nb-classifier.qza```). I will update to include an option to build a new classifier using the input dataset.
```
python3 dokdo/wando.py \
--command pipeline-analyze \
--p-classifier [pre-trained classifier]
```

The output of the command is a bash script, which then can be used for qsub as shown below.

```
qsub [options] qsubme-analyze.sh
```

You probably want to include some of the common qusb options such as ```-V``` and ```-q```.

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
--i-path [FASTQ directory] \
--o-path [manifest file]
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

## Run DADA2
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

## (Optional) Merge Data from Multiple Runs
```
qiime feature-table merge \
  --i-tables table-1.qza \
  --i-tables table-2.qza \
  --o-merged-table table.qza

qiime feature-table merge-seqs \
  --i-data rep-seqs-1.qza \
  --i-data rep-seqs-2.qza \
  --o-merged-data rep-seqs.qza

python3 wando.py --command merge-metadata \
--i-paths sample-metadata-1.tsv \
--i-paths sample-metadata-2.tsv \
--o-path sample-metadata.tsv
```

# Create Visualizations
```
qiime feature-table summarize \
--i-table table.qza \
--o-visualization table.qzv \
--m-sample-metadata-file sample-metadata.tsv

qiime feature-table tabulate-seqs \
--i-data rep-seqs.qza \
--o-visualization rep-seqs.qzv
```

# One-Shot Pipeline

```
python3 /home/sbslee/dokdo/wando.py \
--command fastq2asv \
--i-path /home/sbslee/microbiome/wc300_project/fastq \
--p-trunc-len-f 260 \
--p-trunc-len-r 240 \
--p-trim-left-f 17 \
--p-trim-left-r 21
```