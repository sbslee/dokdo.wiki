This page describes things you can do with ``jejudo.py``.

# Collapse ASV Counts by Taxonomic Rank
```
ranks = ["Kingdom", "Phylum", "Class", "Order", "Family", "Genus", "Species"]
for rank in ranks:
    jjd.collapse(rank).to_csv(rank + ".csv")
```