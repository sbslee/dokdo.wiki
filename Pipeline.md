# Table of Contents

* [Introduction](#Introduction)
* [Directory Structure](#Directory-Structure)
* [Step 1. Demultiplexing](#Demultiplexing)
* [Step 2. Import Sequences to QIIME 2](#Import-Sequences-to-QIIME-2)
* [Step 3. Denoising](#Denoising)
* [Step 4. Merge Sequencing Runs](#Merge-Sequencing-Runs)
* [Step 5. Summarize and Filter ASV Table](#Summarize-and-Filter-ASV-Table)
* [Step 6. Build Phylogenetic Tree](#Build-Phylogenetic-Tree)
* [Step 7. Create Rarefaction Curves](#Create-Rarefaction-Curves)
* [Step 8. Compute Core Metrics](#Compute-Core-Metrics)
* [Step 9. Compute Alpha Diversity](#Compute-Alpha-Diversity)
* [Step 10. Create Taxonomy Barplot](#Create-Taxonomy-Barplot)










# Introduction <a name="Introduction"></a>

This page describes my pipeline for processing and analyzing data from the 16S rRNA amplicon sequencing. Obviously, the pipeline will not be suitable for everyone, so I highly recommend that you first go through the checklist below and make sure you are able to check all the boxes before proceeding.

- [ ] Sequencing data are paired-end reads.
- [ ] Paired reads have "enough" overlaps.

Throughout the page, you may see many Dokdo and QIIME 2 actions that you are not familiar with. Even though I will try to provide a brief explanation for each of the actions, if you want more detailed explanation, please refer to the appropriate page(s) in the Wiki page (e.g. [QIIME 2 CLI](QIIME-2-CLI)).










# Directory Structure <a name="Directory-Structure"></a>

Below figure displays my typical directory structure **after** the pipeline is run. Note that for this toy example, I only have two sequencing runs, but you can easily modify the structure to accommodate a scenario where there are more than two runs.

```
Project
 |__FASTQ
 |   |__Run1
 |   |   |__sample_S1_R1_001.fastq.gz
 |   |   |__sample_S1_R2_001.fastq.gz
 |   |   ...
 |   |__Run2
 |   |   |__sample_S1_R1_001.fastq.gz
 |   |   |__sample_S1_R2_001.fastq.gz
 |   |   ...
 |__Demux_Data
 |   |__manifest-file-run1.tsv
 |   |__manifest-file-run2.tsv
 |   |__paired-end-demux-run1.qza
 |   |__paired-end-demux-run2.qza
 |__Pipeline
 |   |__table-run1.qza
 |   |__table-run2.qza
 |   |__rep-seqs-run1.qza
 |   |__rep-seqs-run2.qza
 |   |__denoising-stats-run1.qza
 |   |__denoising-stats-run2.qza
 |   |__demux-run1.qzv
 |   |__demux-run2.qzv
 |   |__table-merged.qza
 |   |__rep-seqs-merged.qza
 |   |__sample-metadata.tsv
 |   |__alpha-rarefaction-max.qzv
 |   |__alpha-rarefaction-min.qzv
 |   |__aligned-rep-seqs.qza
 |   |__masked-aligned-rep-seqs.qza
 |   |__unrooted-tree.qza
 |   |__rooted-tree.qza
 |   |__taxonomy.qza
 |   |__taxa-bar-plots.qzv
 |   |__core-metrics-results
 |       |__jaccard_distance_matrix.qza
 |       |__jaccard_pcoa_results.qza
 |       |__jaccard_emperor.qzv
 |       |__bray_curtis_distance_matrix.qza
 |       |__bray_curtis_pcoa_results.qza
 |       |__bray_curtis_emperor.qzv
 |       |__unweighted_unifrac_distance_matrix.qza
 |       |__unweighted_unifrac_pcoa_results.qza
 |       |__unweighted_unifrac_emperor.qzv
 |       |__weighted_unifrac_distance_matrix.qza
 |       |__weighted_unifrac_pcoa_results.qza
 |       |__weighted_unifrac_emperor.qzv
 |       |__evenness_vector.qza
 |       |__evenness_group-significance.qzv
 |       |__shannon_vector.qza
 |       |__shannon_group-significance.qzv
 |       |__faith_pd_vector.qza
 |       |__faith_pd_group-significance.qzv
 |       |__observed_features_vector.qza
 |       |__observed_features_group-significance.qzv
 |__Analysis
     |__Read_Quality
     |__Rarefaction_Curve
     |__Alpha_Diversity
     |__Beta_Diversity
     |__Taxa_Barplots
     ...
```










# Step 1. Demultiplexing <a name="Demultiplexing"></a>

**Note: Skip this step if you already have demultiplexed FASTQ files.**

I use Illumina's `bcl2fastq` software to demultiplex sequencing data. The end product should be a directory containing two FASTQ files per sample (i.e. forward and reverse reads). Do not store FASTQ files from different sequencing runs in the same directory.










# Step 2. Import Sequences to QIIME 2 <a name="Import-Sequences-to-QIIME-2"></a>

```
qiime tools import \
--type 'SampleData[PairedEndSequencesWithQuality]' \
--input-path manifest_file.tsv \
--input-format PairedEndFastqManifestPhred33V2 \
--output-path paired-end-demux.qza
```

```
qiime demux summarize \
--i-data paired-end-demux.qza \
--o-visualization demux.qzv
```








# Step 3. Denoising <a name="Denoising"></a>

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








# Step 4. Merge Sequencing Runs <a name="Merge-Sequencing-Runs"></a>

**Note: This step can be skipped if there was only one sequencing run.**

We can merge multiple feature tables with the following:

```
qiime feature-table merge \
--i-tables table-run1.qza \
--i-tables table-run2.qza \
--i-tables table-run3.qza \
--o-merged-table table-merged.qza
```

```
Saved FeatureTable[Frequency] to: table-merged.qza
```

We can also merge multiple representative sequences with the following:

```
qiime feature-table merge-seqs \
--i-data rep-seqs-run1.qza \
--i-data rep-seqs-run2.qza \
--i-data rep-seqs-run3.qza \
--o-merged-data rep-seqs-merged.qza
```

```
Saved FeatureData[Sequence] to: rep-seqs-merged.qza
```










# Step 5. Summarize and Filter ASV Table <a name="Summarize-and-Filter-ASV-Table"></a>

**Note: In this step, the filtering part can be skipped when it's justifiable.**

At this point, your (merged) feature table will probably contain lots of false positive signals from contaminants, especially if the input DNA is from low-biomass samples.

## Summarize Original Table <a name="Summarize-Original-Table"></a>

We need to find the range of ASV frequency.

```
python3 ~/dokdo/cli.py summarize table.qza
```

To give:

```
Number of samples: 338
Number of features: 15935
Total frequency: 24019367.0
Frequency per sample:
0.00      7318.00
0.25     38498.00
0.50     59694.00
0.75     84168.75
1.00    441278.00
Frequency per feature:
0.00          1.0
0.25         20.0
0.50         56.0
0.75        172.0
1.00    6576141.0
```

## Contingency-Based Filtering <a name="Contingency-Based-Filtering"></a>

We filter out ASVs that are present only in a single sample.

```
qiime feature-table filter-features \
--i-table table.qza \
--p-min-samples 2 \
--o-filtered-table table-s2.qza
```

To give:

```
Saved FeatureTable[Frequency] to: table-s2.qza
```

## Total-Frequency-Based Filtering <a name="Total-Frequency-Based-Filtering"></a>

We filter out ASVs with a total abundance (summed across all samples) of less than 10.

```
qiime feature-table filter-features \
--i-table table-s2.qza \
--p-min-frequency 10 \
--o-filtered-table table-s2-f10.qza
```

To give:

```
Saved FeatureTable[Frequency] to: table-s2-f10.qza
```

## Taxonomy-Based Filtering <a name="Taxonomy-Based-Filtering"></a>

We filter the representative sequences according to the new ASV table.

```
qiime feature-table filter-seqs \
--i-data rep-seqs.qza \
--i-table table-s2-f10.qza \
--o-filtered-data rep-seqs-s2-f10.qza
```

To give:

```
Saved FeatureData[Sequence] to: rep-seqs-s2-f10.qza
```

We assign taxonomy to the filtered sequences. This step takes the most computational resource; therefore, instead of running it locally, run it in a server. Make a shell script named `taxonomy.sh`. I usually use 40 nodes.

```
#!/bin/bash

export LC_ALL=en_US.utf-8
export LANG=en_US.utf-8

qiime feature-classifier classify-sklearn \
--i-classifier <path_to_classifier> \
--i-reads rep-seqs-s2-f10.qza \
--p-n-jobs 40 \
--o-classification taxonomy.qza
```

```
qsub -S /bin/sh -cwd -q biall.q -V -pe pePAC 45 taxonomy.sh
```

To give:

```
Your job 9505790 ("taxonomy.sh") has been submitted
```

We filter out ASVs that were annotated as either mitochondria or chloroplast.

```
qiime taxa filter-table \
--i-table table-s2-f10.qza \
--i-taxonomy taxonomy-c0.qza \
--p-exclude mitochondria,chloroplast \
--o-filtered-table filtered-table.qza
```

To give:

```
Saved FeatureTable[Frequency] to: filtered-table.qza
```

We filter the representative sequences one last time.

```
qiime feature-table filter-seqs \
--i-data rep-seqs-s2-f10.qza \
--i-table filtered-table.qza \
--o-filtered-data filtered-rep-seqs.qza
```

To give:

```
Saved FeatureData[Sequence] to: filtered-rep-seqs.qza
```

## Summarize Filtered Table <a name="Summarize-Filtered-Table"></a>

We need to find the range of ASV frequency.

```
python3 ~/dokdo/cli.py summarize filtered-table.qza
```

To give:

```
Number of samples: 338
Number of features: 2583
Total frequency: 21026677.0
Frequency per sample:
0.00      2902.00
0.25     34001.25
0.50     53299.00
0.75     72941.00
1.00    367878.00
Frequency per feature:
0.00         10.0
0.25        124.0
0.50        387.0
0.75       1163.5
1.00    6576141.0
```

# Step 6. Build Phylogenetic Tree <a name="Build-Phylogenetic-Tree"></a>

We build a rooted phylogenetic tree from the filtered sequences.

```
qiime alignment mafft \
--i-sequences rep-seqs.qza \
--o-alignment aligned-rep-seqs.qza

qiime alignment mask \
--i-alignment aligned-rep-seqs.qza \
--o-masked-alignment masked-aligned-rep-seqs.qza

qiime phylogeny fasttree \
--i-alignment masked-aligned-rep-seqs.qza \
--o-tree unrooted-tree.qza

qiime phylogeny midpoint-root \
--i-tree unrooted-tree.qza \
--o-rooted-tree rooted-tree.qza
```

To give:

```
Saved FeatureData[AlignedSequence] to: aligned-rep-seqs.qza
aved FeatureData[AlignedSequence] to: masked-aligned-rep-seqs.qza
Saved Phylogeny[Unrooted] to: unrooted-tree.qza
Saved Phylogeny[Rooted] to: rooted-tree.qza
```

# Step 7. Create Rarefaction Curves <a name="Create-Rarefaction-Curves"></a>

I usually perform two separate rarefactions, one with the minimum sample frequency and another with the maximum. The former is useful for checking whether all samples are sufficiently sequenced (i.e. whether the lines hit the plateau), while the latter is useful for seeing the global trend of sample depth.

```
qiime diversity alpha-rarefaction \
--i-table filtered-table.qza \
--i-phylogeny rooted-tree.qza \
--p-max-depth 2902 \
--p-steps 20 \
--m-metadata-file sample-metadata.tsv \
--o-visualization alpha-rarefaction-min.qzv

qiime diversity alpha-rarefaction \
--i-table filtered-table.qza \
--i-phylogeny rooted-tree.qza \
--p-max-depth 367878 \
--p-iterations 3 \
--p-steps 100 \
--m-metadata-file sample-metadata.tsv \
--o-visualization alpha-rarefaction-max.qzv
```

To give:

```
Saved Visualization to: alpha-rarefaction-min.qzv
Saved Visualization to: alpha-rarefaction-max.qzv
```

# Step 8. Compute Core Metrics <a name="Compute-Core-Metrics"></a>

```
qiime diversity core-metrics-phylogenetic \
--i-table filtered-table.qza \
--i-phylogeny rooted-tree.qza \
--p-sampling-depth 2902 \
--m-metadata-file sample-metadata.tsv \
--output-dir core-metrics-results
```

To give:

```
Saved FeatureTable[Frequency] to: core-metrics-results/rarefied_table.qza
Saved SampleData[AlphaDiversity] to: core-metrics-results/faith_pd_vector.qza
Saved SampleData[AlphaDiversity] to: core-metrics-results/observed_features_vector.qza
Saved SampleData[AlphaDiversity] to: core-metrics-results/shannon_vector.qza
Saved SampleData[AlphaDiversity] to: core-metrics-results/evenness_vector.qza
Saved DistanceMatrix to: core-metrics-results/unweighted_unifrac_distance_matrix.qza
Saved DistanceMatrix to: core-metrics-results/weighted_unifrac_distance_matrix.qza
Saved DistanceMatrix to: core-metrics-results/jaccard_distance_matrix.qza
Saved DistanceMatrix to: core-metrics-results/bray_curtis_distance_matrix.qza
Saved PCoAResults to: core-metrics-results/unweighted_unifrac_pcoa_results.qza
Saved PCoAResults to: core-metrics-results/weighted_unifrac_pcoa_results.qza
Saved PCoAResults to: core-metrics-results/jaccard_pcoa_results.qza
Saved PCoAResults to: core-metrics-results/bray_curtis_pcoa_results.qza
Saved Visualization to: core-metrics-results/unweighted_unifrac_emperor.qzv
Saved Visualization to: core-metrics-results/weighted_unifrac_emperor.qzv
Saved Visualization to: core-metrics-results/jaccard_emperor.qzv
Saved Visualization to: core-metrics-results/bray_curtis_emperor.qzv
```

# Step 9. Compute Alpha Diversity <a name="Compute-Alpha-Diversity"></a>

We compute alpha diversity using three different metrics: Faith's phylogenetic diversity (PD), Pielou's evenness index, and the Shannon diversity index.

```
qiime diversity alpha-group-significance \
> --i-alpha-diversity core-metrics-results/faith_pd_vector.qza \
> --m-metadata-file sample-metadata.tsv \
> --o-visualization core-metrics-results/faith_pd_group-significance.qzv

qiime diversity alpha-group-significance \
--i-alpha-diversity core-metrics-results/evenness_vector.qza \
--m-metadata-file sample-metadata.tsv \
--o-visualization core-metrics-results/evenness_group-significance.qzv

qiime diversity alpha-group-significance \
--i-alpha-diversity core-metrics-results/shannon_vector.qza \
--m-metadata-file sample-metadata.tsv \
--o-visualization core-metrics-results/shannon_group-significance.qzv
```

To give:

```
Saved Visualization to: core-metrics-results/faith_pd_group-significance.qzv
Saved Visualization to: core-metrics-results/evenness_group-significance.qzv
Saved Visualization to: core-metrics-results/shannon_group-significance.qzv
```

# Step 10. Create Taxonomy Barplot <a name="Create-Taxonomy-Barplot"></a>

```
qiime taxa barplot \
--i-table filtered-table.qza \
--i-taxonomy taxonomy.qza \
--m-metadata-file sample-metadata.tsv \
--o-visualization taxa-bar-plots.qzv
```

To give:

```
Saved Visualization to: taxa-bar-plots.qzv
```
