This sections describes how to plot relative taxonomic abundance, like the one shown below.

[[images/abundance.png]]

# Taxonomy Assignment

```
qiime feature-classifier classify-sklearn \
--i-classifier [classifier.qza] \
--i-reads rep-seqs.qza \
--o-classification taxonomy.qza

qiime metadata tabulate \
  --m-input-file taxonomy.qza \
  --o-visualization taxonomy.qzv
```

# Relative Taxonomic Abundance

Use the following command to create the ```taxa-bar-plots.qzv``` file.

```
qiime taxa barplot \
  --i-table table.qza \
  --i-taxonomy taxonomy.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization taxa-bar-plots.qzv
```

The output file can be used directly by QIIME2 View for plotting, as shown [here](https://view.qiime2.org/visualization/?type=html&src=https%3A%2F%2Fdocs.qiime2.org%2F2020.6%2Fdata%2Ftutorials%2Fmoving-pictures%2Ftaxa-bar-plots.qzv). You can also download the plot in SVG and convert it to PNG/PDF, but it can be tedious. If you want to be able to create the plot directly, use the command below.

```
python3 dokdo/wando.py --command plot-taxa-abundance \
--i-path taxa-bar-plots.qzv \
--o-path [output png/pdf file]
```

Similarly, if you are a user of Jupyter Notebook, you can use ```Visualization.load('taxa-bar-plots.qzv')``` instead of QIIME2 View for plotting. As before, however, the plot cannot be downloaded easily or stored as a variable. If this is what you want, use the command below.

```
jejudo.plot_taxa_abundance('taxa-bar-plots.qzv',
                           color='Species',
                           sortby=['Site', 'index'],
                           method='Relative',
                           figsize=(24,12),
                           legend=False)
```