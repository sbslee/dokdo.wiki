This page describes things you can do with ``jejudo.py``.

# Import jejudo.py
```
import sys
sys.path.append("/path/to/dokdo")
import jejudo
```

# Create a Jejudo Object
```
import jejudo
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

# Merge Two Jejudo Objects
```
vd = jjd.subset('Site', 'VD')
```

# Subset a Jejudo Object 
```
jjd3 = jejudo.concat(jjd1, jjd2)
```

# Collapse ASV Counts by Taxonomic Rank
```
ranks = ["Kingdom", "Phylum", "Class", "Order", "Family", "Genus", "Species"]
for rank in ranks:
    jjd.collapse(rank).to_csv(rank + ".csv")
```

# Plot 2D PCA
```
jjd.pca2d("Site")
```

![pca2d](https://drive.google.com/uc?export=view&id=1aoLLE7277LPbQPuubmqBAlikMVmW0iNn)

# Plot 3D PCA
```
jjd.pca3d("Site")
```

![pca3d](https://drive.google.com/uc?export=view&id=1oQssGPLKBnTb8jz8zsWiSygbvjr4NjR8)