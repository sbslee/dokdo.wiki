# Table of Contents

* [Introduction](#Introduction)
* [Setup](#Setup)
* [Filter Samples from ASV Table](#Filter-Samples-from-ASV-Table)
* [Rarefy ASV Table](#Rarefy-ASV-Table)
* [Compute Distance Matrix](#Compute-Distance-Matrix)

# Introduction <a name="Introduction"></a>

This page is in progress.

# Setup <a name="Setup"></a>

```
from qiime2 import Metadata
from qiime2 import Artifact
from qiime2.plugins import feature_table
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
```
