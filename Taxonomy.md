```
qiime feature-classifier classify-sklearn \
--i-classifier [classifier.qza] \
--i-reads rep-seqs.qza \
--o-classification taxonomy.qza
```