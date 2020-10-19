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

filter_result = feature_table.methods.filter_samples(table=Artifact.load('moving-pictures-tutorial/table.qza'),
                                                     metadata=Metadata.load('moving-pictures-tutorial/sample-metadata.tsv'),
                                                     where="[subject]='subject-1'")

filtered_table = filter_result.filtered_table
```













# Rarefy ASV Table <a name="Rarefy-ASV-Table"><a/>

```
from qiime2 import Artifact
from qiime2.plugins import feature_table

rarefy_result = feature_table.methods.rarefy(table=Artifact.load('moving-pictures-tutorial/table.qza'),
                                             sampling_depth=1103)
rarefy_result.rarefied_table.save('moving-pictures-tutorial/rarefied-table.qza')
```
















# Compute Distance Matrix <a name="Compute-Distance-Matrix"><a/>

```
from qiime2 import Artifact
from qiime2.plugins import diversity_lib

rarefied_table = Artifact.load('moving-pictures-tutorial/rarefied-table.qza')
phylogeny = Artifact.load('moving-pictures-tutorial/rooted-tree.qza')

distance_matrix_result = diversity_lib.methods.jaccard(table=rarefied_table)
# distance_matrix_result = diversity_lib.methods.bray_curtis(table=rarefied_table)
# distance_matrix_result = diversity_lib.methods.unweighted_unifrac(table=rarefied_table, phylogeny=phylogeny)
# distance_matrix_result = diversity_lib.methods.weighted_unifrac(table=rarefied_table, phylogeny=phylogeny)

distance_matrix = distance_matrix_result.distance_matrix

distance_matrix.save('moving-pictures-tutorial/jaccard_distance_matrix.qza')
```


















# Visualize Ordination <a name="Visualize-Ordination"><a/>

```
from qiime2 import Artifact
from qiime2 import Metadata
from qiime2.plugins import diversity
from qiime2.plugins import emperor

distance_matrix = Artifact.load('moving-pictures-tutorial/jaccard_distance_matrix.qza')
metadata = Metadata.load('moving-pictures-tutorial/sample-metadata.tsv')

pcoa_result = diversity.methods.pcoa(distance_matrix=distance_matrix)

pcoa = pcoa_result.pcoa
pcoa.save('moving-pictures-tutorial/jaccard_pcoa_results.qza')

emperor_result = emperor.visualizers.plot(pcoa=pcoa, metadata=metadata)
emperor_result.visualization.save('moving-pictures-tutorial/jaccard_emperor.qzv')
emperor_result.visualization
```















# Alpha Rarefaction <a name="Alpha-Rarefaction"><a/>

```
from qiime2 import Artifact
from qiime2 import Metadata
from qiime2.plugins import diversity

alpha_rarefaction_result = diversity.visualizers.alpha_rarefaction(table=Artifact.load('moving-pictures-tutorial/table.qza'),
                                                                   phylogeny=Artifact.load('moving-pictures-tutorial/rooted-tree.qza'),
                                                                   max_depth=4000,
                                                                   metadata=Metadata.load('moving-pictures-tutorial/sample-metadata.tsv'))

rarefaction = alpha_rarefaction_result.visualization
rarefaction.save('moving-pictures-tutorial/alpha-rarefaction.qzv')
rarefaction
```

If you do not include the `metadata` option, the visualization will only show sample-level results.






