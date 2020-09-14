Currently, three types of diversity index are supported: ```Shannon```, ```Simpson``` and ```InverseSimpson```:

```
fig, [ax1, ax2, ax3] = plt.subplots(1, 3, figsize=(30, 10))
jejudo.plot_richness(jjd, 'Site', measure='Shannon', ax=ax1)
jejudo.plot_richness(jjd, 'Site', measure='Simpson', ax=ax2)
jejudo.plot_richness(jjd, 'Site', measure='InverseSimpson', ax=ax3)
plt.savefig('diversity.png')
```

[[images/diversity.png]]

```
qiime diversity core-metrics-phylogenetic \
  --i-phylogeny rooted-tree.qza \
  --i-table table.qza \
  --p-sampling-depth 1109 \
  --m-metadata-file sample-metadata.tsv \
  --output-dir core-metrics-results

qiime diversity alpha-group-significance \
  --i-alpha-diversity core-metrics-results/faith_pd_vector.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization core-metrics-results/faith-pd-group-significance.qzv

qiime diversity alpha-group-significance \
  --i-alpha-diversity core-metrics-results/evenness_vector.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization core-metrics-results/evenness-group-significance.qzv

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