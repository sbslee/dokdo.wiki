# Table of Contents

* [Introduction](#Introduction)
* [Filter ASV Table](#Filter-ASV-Table)
    * [Contingency-Based Filtering](#Contingency-Based-Filtering)









# Introduction <a name="Introduction"></a>

This page describes my data processing/analysis pipeline.


# Filter ASV Table <a name="Filter-ASV-Table"></a>

We need to find the range of ASV frequency.

```
python3 ~/dokdo/cli.py summarize table.qza
```

To give:

```
Number of samples: 338
Number of features: 15935
Total frequency: 24019367.0
Frequency per sample:
0.00      7318.00
0.25     38498.00
0.50     59694.00
0.75     84168.75
1.00    441278.00
Frequency per feature:
0.00          1.0
0.25         20.0
0.50         56.0
0.75        172.0
1.00    6576141.0
```

## Contingency-Based Filtering <a name="Contingency-Based-Filtering"></a>

We filter out ASVs that are present only in a single sample.

```
qiime feature-table filter-features \
--i-table table.qza \
--p-min-samples 2 \
--o-filtered-table table-s2.qza
```

To give:

```
Saved FeatureTable[Frequency] to: table-s2.qza
```

We filter out ASVs with a total abundance (summed across all samples) of less than 10.

```
qiime feature-table filter-features \
--i-table table-s2.qza \
--p-min-frequency 10 \
--o-filtered-table table-s2-f10.qza
```

To give:

```
Saved FeatureTable[Frequency] to: table-s2-f10.qza
```

We filter the representative sequences according to the new ASV table.
