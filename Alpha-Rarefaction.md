This sections describes how to plot an alpha rarefaction curve, like the one shown below.

[[images/alpha-rarefaction-observed.png]]

Use the following command to create the ```alpha-rarefaction.qzv``` file. Note that ```--p-max-depth``` should be based on ```table.qzv```.

```
qiime diversity alpha-rarefaction \
--i-table table.qza \
--i-phylogeny rooted-tree.qza \
--p-max-depth [max depth] \
--m-metadata-file sample-metadata.tsv \
--o-visualization alpha-rarefaction.qzv
```

Finally, make the alpha diversity plot with your choice of method.

```
# Method 1: Online with QIIME2 View
https://view.qiime2.org/

# Method 2: Jupyter Notebook with QIIME2
Visualization.load('alpha-rarefaction.qzv')

# Method 3: Jupyter Notebook with dokdo
jejudo.plot_alpha_rarefaction(qzv_file='alpha-rarefaction.qzv',
                              color='Site')

# Method 4: Command Line with dokdo
python3 dokdo/wando.py --command plot-alpha-rarefaction \
--i-path alpha-rarefaction.qzv
--p-color Site
--o-path [output PNG/PDF file]
```
