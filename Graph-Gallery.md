# Table of Contents

* [Introduction](#Introduction)
* [Relative Taxa Abundance](#Relative-Taxa-Abundance)
    * [Stacked Bar Chart](#Stacked-Bar-Chart)
    * [Grouped Stacked Bar Chart](#Grouped-Stacked-Bar-Chart)
    * [Box Chart](#Box-Chart)
    * [Grouped Box Chart](#Grouped-Box-Chart)










# Introduction <a name="Introduction"></a>

The main purpose of this section is to showcase the awesome data visualization potentials of the Dokdo API.

As illustrated in the [Dokdo API page](https://github.com/sbslee/dokdo/wiki/Dokdo-API), enter the following at the beginning of your Jupyter Notebook before plotting:

```
import sys
sys.path.append('/path/to/dokdo')
import api

import matplotlib.pyplot as plt
%matplotlib inline

import seaborn as sns
sns.set()
```










# Relative Taxa Abundance <a name="Relative-Taxa-Abundance"></a>

## Stacked Bar Chart <a name="Stacked-Bar-Chart"></a>

```
qzv_file = 'moving-pictures-tutorial/taxa-bar-plots.qzv'

api.taxa_abundance_bar_plot(qzv_file,
                            level=6,
                            count=8,
                            figsize=(14, 7),
                            show_legend=True,
                            legend_short=True)
```

[[images/Graph-Gallery/output_6_1.png]]










## Grouped Stacked Bar Chart <a name="Grouped-Stacked-Bar-Chart"></a>

```
fig, axes = plt.subplots(1, 5, figsize=(16, 7))

qzv_file = 'moving-pictures-tutorial/taxa-bar-plots.qzv'
kwargs = {'level': 6, 'count': 8, 'label_columns': ['sample-id'], 'sort_by_mean2': False, 'hide_ylabels': True}
body_sites = ['gut', 'tongue', 'left palm', 'right palm']

for i in range(4):
    api.taxa_abundance_bar_plot(qzv_file,
                                ax=axes[i],
                                include_samples={'body-site': [body_sites[i]]},
                                title=body_sites[i],
                                **kwargs)

api.taxa_abundance_bar_plot(qzv_file,
                            ax=axes[-1],
                            legend_short=True,
                            legend_only=True,
                            legend_loc='upper left',
                            **kwargs)

plt.tight_layout()
```

[[images/Graph-Gallery/output_8_0.png]]










## Box Chart <a name="Box-Chart"></a>

```
qzv_file = 'moving-pictures-tutorial/taxa-bar-plots.qzv'

api.taxa_abundance_box_plot(qzv_file,
                            figsize=(10, 6),
                            level=2,
                            count=8,
                            brief_xlabels=True)
```

[[images/Graph-Gallery/output_10_1.png]]










## Grouped Box Chart <a name="Grouped-Box-Chart"></a>

```
qzv_file = 'moving-pictures-tutorial/taxa-bar-plots.qzv'

taxa_names = [
    'k__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Pasteurellales;f__Pasteurellaceae;g__Haemophilus;s__parainfluenzae',
    'k__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Pseudomonadales;f__Pseudomonadaceae;g__Pseudomonas;s__veronii',
    'k__Bacteria;p__Bacteroidetes;c__Bacteroidia;o__Bacteroidales;f__Prevotellaceae;g__Prevotella;s__melaninogenica',
]

api.taxa_abundance_box_plot(qzv_file,
                            hue='body-site',
                            level=7,
                            taxa_names=taxa_names,
                            brief_xlabels=True,
                            figsize=(10, 9),
                            ylimits=[0.005, 200],
                            log_scale=True,
                            show_legend=True)
```

[[images/Graph-Gallery/output_12_1.png]]









