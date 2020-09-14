This sections describes how to create an alpha diversity plot, like the one shown below.

[[images/shannon_group-significance.png]]

First, compute the diversity metrics. Note that ```--p-sampling-depth``` should be based on the alpha-rarefaction analysis.

```
qiime diversity core-metrics-phylogenetic \
  --i-phylogeny rooted-tree.qza \
  --i-table table.qza \
  --p-sampling-depth [sampling-depth] \
  --m-metadata-file sample-metadata.tsv \
  --output-dir core-metrics-results
```

Next, perform the significance tests.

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

Finally, make the alpha diversity plot with your choice of method.

```
# Method 1: Online with QIIME2 View
https://view.qiime2.org/

# Method 2: Jupyter Notebook with QIIME2
Visualization.load('core-metrics-results/shannon_group-significance.qzv')

# Method 3: Jupyter Notebook with dokdo
jejudo.plot_alpha_diversity(qzv_file='core-metrics-results/shannon_group-significance.qzv',
                            color='Site')

# Method 4: Command Line with dokdo
python3 dokdo/wando.py \
--command plot-alpha-diversity \
--i-path core-metrics-results/shannon_group-significance.qzv \
--p-color Site \
--o-path [output PNG/PDF file]
```
