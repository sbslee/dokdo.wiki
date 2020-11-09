# Table of Contents

* [Introduction](#Introduction)
* [Filter Samples from ASV Table](#Filter-Samples-from-ASV-Table)
* [Rarefy ASV Table](#Rarefy-ASV-Table)
* [Compute Distance Matrix](#Compute-Distance-Matrix)
* [Visualize Ordination](#Visualize-Ordination)
* [Alpha Rarefaction](#Alpha-Rarefaction)










# Introduction <a name="Introduction"></a>

This page is in progress.










# Filter Samples from ASV Table <a name="Filter-Samples-from-ASV-Table"></a>

```
from qiime2 import Artifact
from qiime2 import Metadata
from qiime2.plugins import feature_table

filter_result = feature_table.methods.filter_samples(table=Artifact.load('data/moving-pictures-tutorial/table.qza'),
                                                     metadata=Metadata.load('data/moving-pictures-tutorial/sample-metadata.tsv'),
                                                     where="[subject]='subject-1'")

filtered_table = filter_result.filtered_table
```










# Rarefy ASV Table <a name="Rarefy-ASV-Table"><a/>

```
from qiime2 import Artifact
from qiime2.plugins import feature_table

rarefy_result = feature_table.methods.rarefy(table=Artifact.load('data/moving-pictures-tutorial/table.qza'),
                                             sampling_depth=1103)
rarefy_result.rarefied_table.save('output/QIIME-2-API/rarefied-table.qza')
```










# Compute Distance Matrix <a name="Compute-Distance-Matrix"><a/>

```
from qiime2 import Artifact
from qiime2.plugins import diversity_lib

rarefied_table = Artifact.load('output/QIIME-2-API/rarefied-table.qza')
phylogeny = Artifact.load('data/moving-pictures-tutorial/rooted-tree.qza')

distance_matrix_result = diversity_lib.methods.jaccard(table=rarefied_table)
# distance_matrix_result = diversity_lib.methods.bray_curtis(table=rarefied_table)
# distance_matrix_result = diversity_lib.methods.unweighted_unifrac(table=rarefied_table, phylogeny=phylogeny)
# distance_matrix_result = diversity_lib.methods.weighted_unifrac(table=rarefied_table, phylogeny=phylogeny)

distance_matrix = distance_matrix_result.distance_matrix

distance_matrix.save('output/QIIME-2-API/jaccard_distance_matrix.qza')
```










# Visualize Ordination <a name="Visualize-Ordination"><a/>

```
from qiime2 import Artifact
from qiime2 import Metadata
from qiime2.plugins import diversity
from qiime2.plugins import emperor

distance_matrix = Artifact.load('data/moving-pictures-tutorial/jaccard_distance_matrix.qza')
metadata = Metadata.load('data/moving-pictures-tutorial/sample-metadata.tsv')

pcoa_result = diversity.methods.pcoa(distance_matrix=distance_matrix)

pcoa = pcoa_result.pcoa
pcoa.save('output/QIIME-2-API/jaccard_pcoa_results.qza')

emperor_result = emperor.visualizers.plot(pcoa=pcoa, metadata=metadata)

emperor = emperor_result.visualization
emperor.save('output/QIIME-2-API/jaccard_emperor.qzv')
emperor
```










# Alpha Rarefaction <a name="Alpha-Rarefaction"><a/>

```
from qiime2 import Artifact
from qiime2 import Metadata
from qiime2.plugins import diversity

alpha_rarefaction_result = diversity.visualizers.alpha_rarefaction(table=Artifact.load('data/moving-pictures-tutorial/table.qza'),
                                                                   phylogeny=Artifact.load('data/moving-pictures-tutorial/rooted-tree.qza'),
                                                                   max_depth=4000,
                                                                   metadata=Metadata.load('data/moving-pictures-tutorial/sample-metadata.tsv'))

rarefaction = alpha_rarefaction_result.visualization
rarefaction.save('output/QIIME-2-API/alpha-rarefaction.qzv')
rarefaction
```

If you do not include the `metadata` option, the visualization will only show sample-level results.










