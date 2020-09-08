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

# Compare Two Jejudo Objects <a name="compare"></a>
To compare Jejudo objects created by, for example, two different pipelines, use:
```
jejudo.plot_comparison(jjd_A, jjd_B)
```

![comparison](https://drive.google.com/uc?export=view&id=1vgazrfM-r9M72RkRXq7MHpP-0k9zpoAv)
