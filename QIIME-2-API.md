# Table of Contents

* [Introduction](#Introduction)
* [Setup](#Setup)
* [Filter Samples from ASV Table](#Filter-Samples-from-ASV-Table)
* [Rarefy ASV Table](#Rarefy-ASV-Table)
* [Compute Distance Matrix](#Compute-Distance-Matrix)
* [Visualize Ordination](#Visualize-Ordination)
* [Alpha Rarefaction](#Alpha-Rarefaction)

# Introduction <a name="Introduction"></a>

This page is in progress.

# Setup <a name="Setup"></a>

```
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
import skbio as sb
from qiime2 import Metadata
from qiime2 import Artifact
from qiime2.plugins import feature_table
from qiime2.plugins import diversity
from qiime2.plugins import diversity_lib
from qiime2.plugins import emperor
from tempfile import TemporaryDirectory
```

# Filter Samples from ASV Table <a name="Filter-Samples-from-ASV-Table"></a>

```
filter_result = feature_table.methods.filter_samples(table=Artifact.load('table.qza'),
                                                     metadata=Metadata.load('sample-metadata.tsv'),
                                                     where="Site='VD'")

filtered_table = filter_result.filtered_table
```













# Rarefy ASV Table <a name="Rarefy-ASV-Table"><a/>

```
from qiime2.plugins import feature_table

rarefy_result = feature_table.methods.rarefy(table=Artifact.load('moving-pictures-tutorial/table.qza'),
                                             sampling_depth=1103)
rarefy_result.rarefied_table.save('moving-pictures-tutorial/rarefied-table.qza')
```
















# Compute Distance Matrix <a name="Compute-Distance-Matrix"><a/>

```
distance_matrix_result = diversity_lib.methods.jaccard(rarefied_table)
# distance_matrix_result = diversity_lib.methods.bray_curtis(rarefied_table)
# distance_matrix_result = diversity_lib.methods.unweighted_unifrac(rarefied_table,
                                                                    phylogeny=phylogeny)
# distance_matrix_result = diversity_lib.methods.weighted_unifrac(rarefied_table,
                                                                  phylogeny=phylogeny)
t = TemporaryDirectory()
distance_matrix_result.distance_matrix.export_data(t.name)
df = pd.read_table(f'{t.name}/distance-matrix.tsv', index_col=0)
dist = sb.stats.distance.DistanceMatrix(df, ids=df.columns)
```


















# Visualize Ordination <a name="Visualize-Ordination"><a/>

```
from qiime2 import Artifact
from qiime2 import Metadata
from qiime2.plugins import diversity
from qiime2.plugins import diversity_lib
from qiime2.plugins import emperor

rarefied_table = Artifact.load('moving-pictures-tutorial/rarefied-table.qza')
metadata = Metadata.load('moving-pictures-tutorial/sample-metadata.tsv')
phylogeny = Artifact.load('moving-pictures-tutorial/rooted-tree.qza')

distance_matrix_result = diversity_lib.methods.jaccard(table=rarefied_table)
# distance_matrix_result = diversity_lib.methods.bray_curtis(table=rarefied_table)
# distance_matrix_result = diversity_lib.methods.unweighted_unifrac(table=rarefied_table, phylogeny=phylogeny)
# distance_matrix_result = diversity_lib.methods.weighted_unifrac(table=rarefied_table, phylogeny=phylogeny)

pcoa_result = diversity.methods.pcoa(distance_matrix=distance_matrix_result.distance_matrix)

emperor_result = emperor.visualizers.plot(pcoa=pcoa_result.pcoa, metadata=metadata)
emperor_result.visualization
```















# Alpha Rarefaction <a name="Alpha-Rarefaction"><a/>

```
from qiime2 import Artifact
from qiime2 import Metadata
from qiime2.plugins import diversity

alpha_rarefaction_result = diversity.visualizers.alpha_rarefaction(table=Artifact.load('table.qza'),
                                                                   max_depth=5000,
                                                                   metadata=Metadata.load('sample-metadata.tsv'))

alpha_rarefaction_result.visualization.save('alpha-rarefaction.qzv')
```

If you do not include the `metadata` option, the visualization will only show sample-level results.






