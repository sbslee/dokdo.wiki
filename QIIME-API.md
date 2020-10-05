# Table of Contents

* [Introduction](#Introduction)
* [Setup](#Setup)
* [Filter Samples from ASV Table](#Filter-Samples-from-ASV-Table)
* [Rarefy ASV Table](#Rarefy-ASV-Table)
* [Compute Distance Matrix](#Compute-Distance-Matrix)
* [Visualize Ordination](#Visualize-Ordination)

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
rarefy_result = feature_table.methods.rarefy(table=unrarefied_table, sampling_depth=100)
rarefied_table = rarefy_result.rarefied_table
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
pcoa_result = diversity.methods.pcoa(distance_matrix=distance_matrix_result.distance_matrix)
emperor_result = emperor.visualizers.plot(pcoa=pcoa_result.pcoa, metadata=metadata)
emperor_result.visualization
```
