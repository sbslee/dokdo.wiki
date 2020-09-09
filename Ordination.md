Here is the list of supported ordination methods:

* ```TSNE```: t-distributed stochastic neighbor embedding (t-SNE)
* ```PCA```: Principal component analysis (PCA)
* ```MDS```: Multidimensional scaling (MDS)
* ```PCoA``` (=```MDS```): Principal coordinates analysis (PCoA) (=MDS)
* ```NMDS```: Non-metric multidimensional scaling (nMDS)

Some of the methods can accept a distance metric as a parameter.

The resulting ordination object is called "Udo". An Udo object can be used for downstream analysis and plotting.

Below, we will show an example of ordination using ```PCA```. Let us assume we have a Jejudo object called ```jjd``` which has already gone through proper filtering and transformation. Then, ordination can be performed as follows:
```
ud = jejudo.ordinate(jjd, 'PCA')
```

Plotting ordination is simple:
```
jejudo.plot_ordination(jjd, ud, color='Site')
```

[[images/pca_2d.png]]

You can also perform 3D ordination:
```
ud_3d = jejudo.ordinate(jjd, 'PCA', n_components=3)
jejudo.plot_ordination(jjd, ud_3d, color='Site')
```

[[images/pca_3d.png]]

Some ordination methods, such as PCA, allow computation of feature importance:
```
jejudo.plot_importance(jjd, ud)
```

[[images/importance.png]]

These methods also provide the percentage of variance explained by each dimension:
```
ud.embedding.explained_variance_ratio_
# array([0.25696505, 0.15500227])
```
