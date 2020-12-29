# Table of Contents

* [Introduction](#Introduction)
* [Filter ASV Table](#Filter-ASV-Table)









# Introduction <a name="Introduction"></a>

This page describes my data processing/analysis pipeline.


# Filter ASV Table <a name="Filter-ASV-Table"></a>

We need to find the range of ASV frequency.

```
$ python3 ~/dokdo/cli.py summarize table.qza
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
