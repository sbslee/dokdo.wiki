This sections describes how to create a 2D or 3D beta diversity plot, like the ones shown below.

[[images/bray_curtis_pcoa_results_2d.png]]

[[images/bray_curtis_pcoa_results_3d.png]]

First, compute the diversity metrics. Note that ```--p-sampling-depth``` should be based on the alpha-rarefaction analysis.

```
qiime emperor plot \
--i-pcoa core-metrics-results/bray_curtis_pcoa_results.qza \
--m-metadata-file sample-metadata.tsv \
--o-visualization core-metrics-results/bray_curtis_emperor.qzv
```

Finally, make the alpha diversity plot with your choice of method.

```

```
qiime diversity beta-group-significance \
    --i-distance-matrix distance.qza \
    --m-metadata-file sample-metadata.tsv \
    --m-metadata-column BodySite \
    --p-method permanova \
    --o-visualization BodySite_significance.qzv
```
# Method 1: Online with QIIME2 View
https://view.qiime2.org/

# Method 2: Jupyter Notebook with QIIME2
Visualization.load('core-metrics-results/bray_curtis_emperor.qzv')

# Method 3: Jupyter Notebook with dokdo
jejudo.plot_alpha_diversity(qzv_file='core-metrics-results/bray_curtis_pcoa_results.qza',
                            color='Site',
                            p_dim=2)

# Method 4: Command Line with dokdo
python3 dokdo/wando.py \
--command plot-alpha-diversity \
--i-path core-metrics-results/bray_curtis_pcoa_results.qza \
--p-color Site \
--o-path [output PNG/PDF file]
```


Here is the list of supported ordination methods:

* ```TSNE```: t-distributed stochastic neighbor embedding (t-SNE)
* ```PCA```: Principal component analysis (PCA)
* ```MDS```: Multidimensional scaling (MDS)
* ```NMDS```: Non-metric DMS (nMDS)

Note that DMS is equivalent to principal coordinates analysis (PCoA). Also, when the distance metric used is Euclidean, both PCoA and MDS are equivalent to PCA.

Both ```MDS``` and ```NMDS``` can accept a distance metric as a parameter. The default is ```euclidean```, but you can use any of the distance metrics supported by the ```sklearn.metrics.pairwise_distances``` function. Click [here](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise_distances.html) to see the full list. Here are some of the more biologically relevant ones:

* ```braycurtis```: [Bray-Curtis dissimilarity](https://en.wikipedia.org/wiki/Bray%E2%80%93Curtis_dissimilarity#:~:text=In%20ecology%20and%20biology%2C%20the,on%20counts%20at%20each%20site.)
* ```jaccard```: [Jaccard-Needham dissimilarity](https://en.wikipedia.org/wiki/Jaccard_index)

Note that ```jaccard``` uses pairwise presence/absence data (i.e. ignores infomration about abundance) and gives the percentage of taxa not found in both samples. Similarly, ```unifrac``` gives the percentage of phylogenetic branch length not found in both samples.

In any case, the resulting ordination object is called "Udo". An Udo object can be used for downstream analysis and plotting. Below, we will show an example of ordination analysis using PCA, chosen because of its simplicity. However, be aware that PCA is generally not the preferred ordination technique in microbial ecology because it assumes samples are linearly related.

Let us assume we have a Jejudo object called ```jjd``` which has already gone through proper filtering and transformation. Then, ordination can be performed as follows:
```
ud = jejudo.ordinate(jjd, 'PCA')
```




