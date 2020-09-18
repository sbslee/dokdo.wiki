# Table of Contents
* [action-collapse](#action-collapse)

# action-collapse <a name="action-collapse"></a>
This convenience command wraps the ```qiime taxa collapse``` command ([ref](https://docs.qiime2.org/2020.8/plugins/available/taxa/collapse/)) from QIIME2 and produces seven collapsed tables, one for each taxon.
```
python3 dokdo/wando.py --command action-collapse \
--i-table TEXT [table.qza, required]
--i-tax TEXT [taxonomy.qza, required]
--o-prefix TEXT [Output prefix, required]
```