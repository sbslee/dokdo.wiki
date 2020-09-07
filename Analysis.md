This page describes things you can do with ``jejudo.py``.

# Import jejudo.py
```
import sys
sys.path.append("/path/to/dokdo")
import jejudo
```

# Create a Jejudo Object
```
jjd = jejudo.Jejudo()
jjd.read_files("asv_table.csv", "tax_table.csv", "smp_table.txt")
```

# Describe a Jejudo Object
Running ```jjd.describe()``` will give:
```
asv_table: [ 1676 taxa and 60 samples ]
tax_table: [ 1676 taxa and 7 ranks ]
smp_table: [ 60 samples and 2 features ]
seq_table: [ 1676 sequences ]
```

# Transform ASV Counts
```
jjd.z = jejudo.transform(jjd, 'z') # Z-score
jjd.p = jejudo.transform(jjd, 'p') # Proportion
```

# Subset a Jejudo Object
```
vd = jjd.subset('Site', 'VD')
```

# Merge Two Jejudo Objects
```
jjd3 = jejudo.concat(jjd1, jjd2)
```

# Collapse ASV Counts by Taxonomic Rank
```
ranks = ["Kingdom", "Phylum", "Class", "Order", "Family", "Genus", "Species"]
for rank in ranks:
    jjd.collapse(rank).to_csv(rank + ".csv")
```

# Perform Ordination
Currently, four ordination methods are available: ```TSNE```, ```PCA```, ```MDS``` and ```NMDS```. The resulting object is called "Udo". Below, we will use ```PCA``` as an example.
```
jjd.z = jejudo.transform(jjd, 'z')
ud.z = jejudo.ordinate(jjd.z, 'PCA')
```

Plotting ordination is simple:
```
jejudo.plot_ordination(jjd.z, ud.z, feature='Site', figsize=(5,5))
```

![pca2d](https://drive.google.com/uc?export=view&id=12dQE9-yJCYJj5RRmzEBlFruYIgaCcZCY)

You can also perform/plot 3D ordination:
```
ud.z = jejudo.ordinate(jjd.z, 'PCA', n_components=3)
jejudo.plot_ordination(jjd.z, ud.z, feature='Site', figsize=(5,5), elev=10, azim=30)
```

![pca3d](https://drive.google.com/uc?export=view&id=1ScD8jJoPwj1s8YManDq8fCPams39gYcm)

# Plot 2D PCA
To create a PCA object:
```
pca = jjd.pca2d("Site")
```

Use ```print(pca['summary'])``` to print the percentage of variance explained by each PC:
```
Variance explained by PC 1: 0.53
Variance explained by PC 2: 0.20
Total variance explained: 0.73
```

Using ```pca['plot1']``` will give:

To show the most contributing ASVs, use ```pca['plot2']```:

![pca2d](https://drive.google.com/uc?export=view&id=12dQE9-yJCYJj5RRmzEBlFruYIgaCcZCY)

Finally, to get the identity of the most contributing ASVs for PC1, use ```display(pca['loading1'])```:

![pca2d](https://drive.google.com/uc?export=view&id=1bi4033vyvf2QT5J3XN9e9AxPDM98euB7)

For PC2, use use ```display(pca['loading2'])```.

# Plot 3D PCA
Everything is essentially the same as 2D PCA:
```
pca = jjd.pca3d('Site')
pca['plot1']
```

![pca3d](https://drive.google.com/uc?export=view&id=1oQssGPLKBnTb8jz8zsWiSygbvjr4NjR8)