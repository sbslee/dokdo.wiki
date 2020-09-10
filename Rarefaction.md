Use the following command to create the ```alpha-rarefaction.qzv``` file.
```
qiime diversity alpha-rarefaction \
  --i-table table.qza \
  --i-phylogeny rooted-tree.qza \
  --p-max-depth [should be chosen based on table.qzv] \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization alpha-rarefaction.qzv
```

The output file can be used to plot 