This sections describes how to plot relative taxonomic abundance, like the one shown below.

[[images/abundance.png]]

First, assign taxonomy.

```
qiime feature-classifier classify-sklearn \
--i-classifier [classifier.qza] \
--i-reads rep-seqs.qza \
--o-classification taxonomy.qza

qiime metadata tabulate \
  --m-input-file taxonomy.qza \
  --o-visualization taxonomy.qzv
```

Next, create the visualization file.

```
qiime taxa barplot \
  --i-table table.qza \
  --i-taxonomy taxonomy.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization taxa-bar-plots.qzv
```

Finally, make the alpha diversity plot with your choice of method.

```
# Method 1: Online with QIIME2 View
https://view.qiime2.org/

# Method 2: Jupyter Notebook with QIIME2
Visualization.load('taxa-bar-plots.qzv')

# Method 3: Jupyter Notebook with dokdo
jejudo.plot_taxa_abundance('taxa-bar-plots.qzv',
                           color='Species')

# Method 4: Command Line with dokdo
python3 dokdo/wando.py --command plot-taxa-abundance \
--i-path taxa-bar-plots.qzv \
--o-path [output png/pdf file]
```
