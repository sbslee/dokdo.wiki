Currently, four ordination methods are available: ```TSNE```, ```PCA```, ```MDS``` and ```NMDS```. The resulting object is called "Udo". Below, we will apply ordination using ```PCA``` as an example.
```
jjd.z = jejudo.transform(jjd, 'z')
ud.z = jejudo.ordinate(jjd.z, 'PCA')
```

Plotting ordination is simple:
```
jejudo.plot_ordination(jjd.z, ud.z, feature='Site', figsize=(5,5))
```

[[images/pca_2d.png]]

You can also perform 3D ordination:
```
ud.z = jejudo.ordinate(jjd.z, 'PCA', n_components=3)
jejudo.plot_ordination(jjd.z, ud.z, feature='Site', figsize=(5,5), elev=10, azim=30)
```

[[images/pca_3d.png]]

Some ordination methods, such as PCA, allow computation of feature importance:
```
jejudo.plot_importance(jjd.z, ud.z)
```

[[images/importance.png]]

These methods also provide the percentage of variance explained by each dimension:
```
ud.z.embedding.explained_variance_ratio_
# array([0.25696505, 0.15500227])
```
