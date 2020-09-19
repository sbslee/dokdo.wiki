# Table of Contents
* [Usage](#usage)
* [action-collapse](#action-collapse)
* [action-tax2seq](#action-tax2seq)

# Usage <a name="usage"></a>

```
(qiime2-2020.8) SEUNGs-MacBook-Pro-2:dokdo seungbeenlee$ python3 cli.py -h
usage: cli.py [-h] command ...

positional arguments:
  command     name of command
    collapse  create 7 collapsed ASV tables, one for each taxonomic level
    tax2seq   return mapping between ASVs and taxonomic classifications

optional arguments:
  -h, --help  show this help message and exit
```

# collapse <a name="collapse"></a>

This convenience command wraps the ```qiime taxa collapse``` command from QIIME2 ([ref](https://docs.qiime2.org/2020.8/plugins/available/taxa/collapse/)) and produces seven collapsed tables, one for each taxonomic level.

```
(qiime2-2020.8) SEUNGs-MacBook-Pro-2:dokdo seungbeenlee$ python3 cli.py collapse -h
usage: cli.py collapse [-h] table taxonomy

positional arguments:
  table       path to input table.qza file
  taxonomy    path to input taxonomy.qza file

optional arguments:
  -h, --help  show this help message and exit
```

# tax2seq <a name="tax2seq"></a>

This command returns the observed sequences aligned to the taxon of interest.

```
(qiime2-2020.8) SEUNGs-MacBook-Pro-2:dokdo seungbeenlee$ python3 cli.py tax2seq -h
usage: cli.py tax2seq [-h] taxonomy rep_seqs output

positional arguments:
  taxonomy    path to input taxonomy.qza file
  rep_seqs    path to input rep-seqs.qza file
  output      path to output csv file

optional arguments:
  -h, --help  show this help message and exit
```