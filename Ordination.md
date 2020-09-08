Currently, four ordination methods are available: ```TSNE```, ```PCA```, ```MDS``` and ```NMDS```. The resulting object is called "Udo". Below, we will apply ordination using ```PCA``` as an example.
```
jjd.z = jejudo.transform(jjd, 'z')
ud.z = jejudo.ordinate(jjd.z, 'PCA')
```

Plotting ordination is simple:
```
jejudo.plot_ordination(jjd.z, ud.z, feature='Site', figsize=(5,5))
```

![pca2d](https://drive.google.com/uc?export=view&id=12dQE9-yJCYJj5RRmzEBlFruYIgaCcZCY)

You can also perform 3D ordination:
```
ud.z = jejudo.ordinate(jjd.z, 'PCA', n_components=3)
jejudo.plot_ordination(jjd.z, ud.z, feature='Site', figsize=(5,5), elev=10, azim=30)
```

![pca3d](https://drive.google.com/uc?export=view&id=1ScD8jJoPwj1s8YManDq8fCPams39gYcm)

Some ordination methods, such as PCA, allow computation of feature importance:
```
jejudo.plot_importance(jjd.z, ud.z)
```

![importance](https://drive.google.com/uc?export=view&id=14VrWiCjd3CemJZrqlOUbL5PtR2sippYr)

These methods also provide the percentage of variance explained by each dimension:
```
ud.z.embedding.explained_variance_ratio_
# array([0.25696505, 0.15500227])
```