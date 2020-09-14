This sections describes how to create plot an alpha rarefaction curve, like the one shown below.

[[images/alpha-rarefaction-observed.png]]

Use the following command to create the ```alpha-rarefaction.qzv``` file.

```
qiime diversity alpha-rarefaction \
--i-table table.qza \
--i-phylogeny rooted-tree.qza \
--p-max-depth [should be chosen based on table.qzv] \
--m-metadata-file sample-metadata.tsv \
--o-visualization alpha-rarefaction.qzv
```

The output file can be used directly by QIIME2 View for plotting, as shown [here](https://view.qiime2.org/visualization/?type=html&src=https%3A%2F%2Fdocs.qiime2.org%2F2020.6%2Fdata%2Ftutorials%2Fmoving-pictures%2Falpha-rarefaction.qzv). However, it does not allow the user to download the plot. Therefore, if that is what you want, use the command below.

```
python3 dokdo/wando.py --command plot-alpha-rarefaction \
--i-path alpha-rarefaction.qzv
--p-color [feature]
--o-path [output png/pdf file]
```

If you are a user of Jupyter Notebook, you can use ```Visualization.load('alpha-rarefaction.qzv')``` instead of QIIME2 View for plotting. As before, however, the plot cannot be downloaded or stored as a variable. If this is what you want, use the command below.

```
jejudo.plot_alpha_rarefaction('alpha-rarefaction.qzv', color='Site', method='faith')
```
