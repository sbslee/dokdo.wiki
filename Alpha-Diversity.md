This sections describes how to create an alpha diversity plot, like the one shown below.

[[images/shannon_group-significance.png]]

First, compute the diversity metrics.

```
qiime diversity core-metrics-phylogenetic \
  --i-phylogeny rooted-tree.qza \
  --i-table table.qza \
  --p-sampling-depth 1109 \
  --m-metadata-file sample-metadata.tsv \
  --output-dir core-metrics-results
```

```
qiime diversity alpha-group-significance \
  --i-alpha-diversity core-metrics-results/faith_pd_vector.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization core-metrics-results/faith_pd_group-significance.qzv

qiime diversity alpha-group-significance \
  --i-alpha-diversity core-metrics-results/evenness_vector.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization core-metrics-results/evenness_group-significance.qzv

qiime diversity alpha-group-significance \
  --i-alpha-diversity core-metrics-results/shannon_vector.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization core-metrics-results/shannon_group-significance.qzv
```

```
jejudo.plot_alpha_diversity(qzv_file='core-metrics-results/shannon_group-significance.qzv',
                            color='Site')
```

```
python3 /Users/seungbeenlee/Desktop/dokdo/wando.py \
--command plot-alpha-diversity \
--i-path /Users/seungbeenlee/Desktop/merged/core-metrics-results/shannon_group-significance.qzv \
--p-color Site \
--o-path [output PNG/PDF file]
```