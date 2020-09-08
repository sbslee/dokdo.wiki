# Table of Contents
* [Introduction](#introduction)
* [Dependencies](#dependencies)
* [Import jejudo.py](#import)
* [Create a Jejudo Object](#create)
* [Describe a Jejudo Object](#describe)
* [Transform ASV Counts](#transform)
* [Subset a Jejudo Object](#subset)
* [Merge Two Jejudo Objects](#merge)
* [Collapse ASV Counts by Taxonomic Rank](#collapse)
* [Perform Ordination](#ordination)
* [Compare Two Jejudo Objects](#compare)

# Introduction <a name="introduction"></a>
This page describes things you can do with ``jejudo.py``.

# Dependencies <a name="dependencies"></a>
```
pandas
numpy
scikit-learn
matplotlib
matplotlib-venn
basemap
seaborn
```

# Import jejudo.py <a name="import"></a>
```
import sys
sys.path.append("/path/to/dokdo")
import jejudo
```

# Create a Jejudo Object <a name="create"></a>
```
jjd = jejudo.Jejudo()
jjd.read_files("asv_table.csv", "tax_table.csv", "smp_table.txt")
```

# Describe a Jejudo Object <a name="describe"></a>
Running ```jjd.describe()``` will give:
```
asv_table: [ 1676 taxa and 60 samples ]
tax_table: [ 1676 taxa and 7 ranks ]
smp_table: [ 60 samples and 2 features ]
seq_table: [ 1676 sequences ]
```

# Transform ASV Counts <a name="transform"></a>
```
jjd.z = jejudo.transform(jjd, 'z') # Z-score
jjd.p = jejudo.transform(jjd, 'p') # Proportion
```

# Subset a Jejudo Object <a name="subset"></a>
```
vd = jjd.subset('Site', 'VD')
```

# Merge Two Jejudo Objects <a name="merge"></a>
```
jjd3 = jejudo.concat(jjd1, jjd2)
```

# Collapse ASV Counts by Taxonomic Rank <a name="collapse"></a>
```
ranks = ['Kingdom', 'Phylum', 'Class', 'Order', 'Family', 'Genus', 'Species']
for rank in ranks:
    jejudo.collapse(jjd, rank).to_csv(rank + '.csv')
```

# Perform Ordination <a name="ordination"></a>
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

# Compare Two Jejudo Objects <a name="compare"></a>
To compare Jejudo objects created by, for example, two different pipelines, use:
```
jejudo.plot_comparison(jjd_A, jjd_B)
```

![comparison](https://drive.google.com/uc?export=view&id=1vgazrfM-r9M72RkRXq7MHpP-0k9zpoAv)
