# Filter Samples from ASV Table

```
from qiime2 import Metadata
from qiime2 import Artifact
from qiime2.plugins import feature_table

filter_result = feature_table.methods.filter_samples(table=Artifact.load('table.qza'),
                                                     metadata=Metadata.load('sample-metadata.tsv'),
                                                     where="Site='VD'")

filtered_table = filter_result.filtered_table
```