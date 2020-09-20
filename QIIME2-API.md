# Filter Samples from ASV Table

```
from qiime2 import Metadata
from qiime2 import Artifact

metadata = Metadata.load('sample-metadata-kmeans.tsv')
table = Artifact.load('table.qza')

filter_result = feature_table.methods.filter_samples(table=table,
                                                     metadata=metadata,
                                                     where="Site='VD'")

filtered_table = filter_result.filtered_table
```