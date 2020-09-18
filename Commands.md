# Table of Contents
* [action-collapse](#action-collapse)
* [action-tax2seq](#action-tax2seq)

# action-collapse <a name="action-collapse"></a>

This convenience command wraps the ```qiime taxa collapse``` command from QIIME2 ([ref](https://docs.qiime2.org/2020.8/plugins/available/taxa/collapse/)) and produces seven collapsed tables, one for each taxonomic level.

```
python3 dokdo/wando.py --command action-collapse \
--i-table [TEXT, required, table.qza] \
--i-tax [TEXT, required, taxonomy.qza] \
--o-prefix [TEXT, required, output prefix]
```

# action-tax2seq <a name="action-tax2seq"></a>

This command returns all of the observed sequences specifically for the taxon of interest.

```
python3 dokdo/wando.py --command action-tax2seq \
--i_rep_seqs [TEXT, requried, rep-seqs.qza] \
--i_tax [TEXT, required, taxonomy.qza] \
--p_tax [TEXT, required, target taxon (e.g. g__Lactobacillus)]
```