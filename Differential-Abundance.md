```
qiime feature-table filter-samples \
  --i-table table.qza \
  --m-metadata-file sample-metadata.tsv \
  --p-where "Site='VD'" \
  --o-filtered-table vd-table.qza
  
qiime composition add-pseudocount \
  --i-table table.qza \
  --o-composition-table comp-table.qza

qiime composition ancom \
  --i-table comp-table.qza \
  --m-metadata-file sample-metadata.tsv \
  --m-metadata-column Site \
  --o-visualization ancom.qzv
```

If filtering for multiple categories for a column:
```
qiime feature-table filter-samples \
--i-table table.qza \
--m-metadata-file sample-metadata.tsv \
--p-where "[Site] IN ('N', 'T')" \
--o-filtered-table tissue-table.qza
```