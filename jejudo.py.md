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
jjd.read_files("asv_table.csv", "tax_table.csv", "sample_data.txt")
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

# Plot 2D PCA
```
jjd.pca2d("Site")
```

![pca2d](https://drive.google.com/file/d/1aoLLE7277LPbQPuubmqBAlikMVmW0iNn/view?usp=sharing)

# Plot 3D PCA
```
jjd.pca3d("Site")
```

![pca3d](https://drive.google.com/file/d/1oQssGPLKBnTb8jz8zsWiSygbvjr4NjR8/view?usp=sharing)