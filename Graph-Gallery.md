# Table of Contents

* [Introduction](#Introduction)
* [Grouped Stacked Bar Chart for Relative Taxa Abundance](#Grouped-Stacked-Bar-Chart-for-Relative-Taxa-Abundance)
* [Grouped Box Chart for Relative Taxa Abundance](#Grouped-Box-Chart-for-Relative-Taxa-Abundance)










# Introduction <a name="Introduction"></a>

The main purpose of this section is to showcase the awesome data visualization potentials of the Dokdo API.

As illustrated in the [Dokdo API page](https://github.com/sbslee/dokdo/wiki/Dokdo-API), enter the following at the beginning of your Jupyter Notebook before plotting:

```
import sys
sys.path.append('/Users/seungbeenlee/Desktop/dokdo')
import api

import matplotlib.pyplot as plt
%matplotlib inline

import seaborn as sns
sns.set()
```










## Grouped Stacked Bar Chart for Relative Taxa Abundance <a name="Grouped-Stacked-Bar-Chart-for-Relative-Taxa-Abundance"></a>

```
fig, [ax1, ax2, ax3, ax4] = plt.subplots(1, 4, figsize=(12, 7))

qzv_file = 'moving-pictures-tutorial/taxa-bar-plots.qzv'

kwargs = {'level': 6,
          'count': 8,
          'label_columns': ['sample-id'],
          'sort_by_mean2': False}

api.taxa_abundance_bar_plot(qzv_file,
                            ax=ax1,
                            include_samples={'body-site': ['gut']},
                            title='gut',
                            **kwargs)

api.taxa_abundance_bar_plot(qzv_file,
                            ax=ax2,
                            include_samples={'body-site': ['tongue']},
                            title='tongue',
                            hide_ylabels=True,
                            **kwargs)

api.taxa_abundance_bar_plot(qzv_file,
                            ax=ax3,
                            include_samples={'body-site': ['left palm']},
                            title='left palm',
                            hide_ylabels=True,
                            **kwargs)

api.taxa_abundance_bar_plot(qzv_file,
                            ax=ax4,
                            include_samples={'body-site': ['right palm']},
                            title='right palm',
                            show_legend=True,
                            legend_short=True,
                            hide_ylabels=True,
                            legend_loc='upper right',
                            **kwargs)

plt.tight_layout()
```

[[images/Graph-Gallery/output_5_0.png]]










## Grouped Box Chart for Relative Taxa Abundance <a name="Grouped-Box-Chart-for-Relative-Taxa-Abundance"></a>

```
import matplotlib.gridspec as gridspec

qzv_file = 'moving-pictures-tutorial/taxa-bar-plots.qzv'

kwargs = {
    'level': 7,
    'ylimits': [0.0002, 200],
    'log_scale': True,
}

f = plt.figure(figsize=(9, 6))
gs0 = gridspec.GridSpec(1, 3)

gs1 = gridspec.GridSpecFromSubplotSpec(1, 3, subplot_spec=gs0[0], wspace=0)
gs2 = gridspec.GridSpecFromSubplotSpec(1, 3, subplot_spec=gs0[1], wspace=0)
gs3 = gridspec.GridSpecFromSubplotSpec(1, 3, subplot_spec=gs0[2], wspace=0)

ax1 = f.add_subplot(gs1[0])
ax2 = f.add_subplot(gs1[1])
ax3 = f.add_subplot(gs1[2])
ax4 = f.add_subplot(gs2[0])
ax5 = f.add_subplot(gs2[1])
ax6 = f.add_subplot(gs2[2])
ax7 = f.add_subplot(gs3[0])
ax8 = f.add_subplot(gs3[1])
ax9 = f.add_subplot(gs3[2])

taxon = 'k__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Pasteurellales;f__Pasteurellaceae;g__Haemophilus;s__parainfluenzae'

api.taxa_abundance_box_plot(qzv_file,
                            ax=ax1,
                            taxa_names=[taxon],
                            include_samples={'body-site': ['gut']},
                            xlabels=['gut'],
                            **kwargs)

api.taxa_abundance_box_plot(qzv_file,
                            ax=ax2,
                            taxa_names=[taxon],
                            include_samples={'body-site': ['tongue']},
                            xlabels=['tongue'],
                            hide_ylabels=True,
                            title='Haemophilus parainfluenzae',
                            **kwargs)

api.taxa_abundance_box_plot(qzv_file,
                            ax=ax3,
                            taxa_names=[taxon],
                            include_samples={'body-site': ['left palm']},
                            xlabels=['left palm'],
                            hide_ylabels=True,
                            **kwargs)

taxon = 'k__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Pseudomonadales;f__Pseudomonadaceae;g__Pseudomonas;s__veronii'

api.taxa_abundance_box_plot(qzv_file,
                            ax=ax4,
                            taxa_names=[taxon],
                            include_samples={'body-site': ['gut']},
                            xlabels=['gut'],
                            hide_ylabels=True,
                            **kwargs)

api.taxa_abundance_box_plot(qzv_file,
                            ax=ax5,
                            taxa_names=[taxon],
                            include_samples={'body-site': ['tongue']},
                            xlabels=['tongue'],
                            hide_ylabels=True,
                            title='Pseudomonas veronii',
                            **kwargs)

api.taxa_abundance_box_plot(qzv_file,
                            ax=ax6,
                            taxa_names=[taxon],
                            include_samples={'body-site': ['left palm']},
                            xlabels=['left palm'],
                            hide_ylabels=True,
                            **kwargs)

taxon = 'k__Bacteria;p__Bacteroidetes;c__Bacteroidia;o__Bacteroidales;f__Prevotellaceae;g__Prevotella;s__melaninogenica'

api.taxa_abundance_box_plot(qzv_file,
                            ax=ax7,
                            taxa_names=[taxon],
                            include_samples={'body-site': ['gut']},
                            xlabels=['gut'],
                            hide_ylabels=True,
                            **kwargs)

api.taxa_abundance_box_plot(qzv_file,
                            ax=ax8,
                            taxa_names=[taxon],
                            include_samples={'body-site': ['tongue']},
                            xlabels=['tongue'],
                            hide_ylabels=True,
                            title='Prevotella melaninogenica',
                            **kwargs)

api.taxa_abundance_box_plot(qzv_file,
                            ax=ax9,
                            taxa_names=[taxon],
                            include_samples={'body-site': ['left palm']},
                            xlabels=['left palm'],
                            hide_ylabels=True,
                            **kwargs)

plt.tight_layout()
```

[[images/Graph-Gallery/output_7_0.png]]









