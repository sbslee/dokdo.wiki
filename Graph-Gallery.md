# Table of Contents

* [Introduction](#Introduction)
* [Read Quality](#Read-Quality)
* [Denoising Statistics](#Denoising-Statistics)
* [Rarefaction Curve](#Rarefaction-Curve)
    * [Line Chart](#Line-Chart)
    * [Grouped Line Chart](#Grouped-Line-Chart)
* [Alpha Diversity](#Alpha-Diversity)
* [Beta Diversity](#Beta-Diversity)
    * [2D](#2D)
    * [3D](#3D)
* [Distance Matrix Histogram](#Distance-Matrix-Histogram)
* [Relative Taxa Abundance](#Relative-Taxa-Abundance)
    * [Stacked Bar Chart](#Stacked-Bar-Chart)
    * [Grouped Stacked Bar Chart](#Grouped-Stacked-Bar-Chart)
    * [Box Chart](#Box-Chart)
    * [Grouped Box Chart](#Grouped-Box-Chart)
* [ANCOM Volcano Plot](#ANCOM-Volcano-Plot)










# Introduction <a name="Introduction"></a>

The main purpose of this page is to showcase the awesome data visualization potentials of the Dokdo API. For each example plot, I will provide the reproducible Python code. If you want to learn more about the plotting methods, please visit the [Dokdo API page](https://github.com/sbslee/dokdo/wiki/Dokdo-API).

As illustrated in the Dokdo API page, before plotting enter the following at the beginning of your Jupyter Notebook.

```
import sys
sys.path.append('/path/to/dokdo')
import api

import matplotlib.pyplot as plt
%matplotlib inline

import seaborn as sns
sns.set()
```










# Read Quality <a name="Read-Quality"></a>

```
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(10, 6))

api.read_quality_plot('atacama-soil-microbiome-tutorial/demux-subsample.qzv', 'forward', ax=ax1)
api.read_quality_plot('atacama-soil-microbiome-tutorial/demux-subsample.qzv', 'reverse', ax=ax2)
```

[[images/Graph-Gallery/output_5_1.png]]










# Denoising Statistics <a name="Denoising-Statistics"></a>

```
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(7, 5))
```

[[images/Graph-Gallery/output_7_1.png]]










# Rarefaction Curve <a name="Rarefaction-Curve"></a>

## Line Chart <a name="Line-Chart"></a>

```
api.alpha_rarefaction_plot('moving-pictures-tutorial/alpha-rarefaction.qzv',
                           figsize=(12, 7),
                           show_legend=True,
                           legend_ncol=5)
```

[[images/Graph-Gallery/output_10_1.png]]

## Grouped Line Chart <a name="Grouped-Line-Chart"></a>

```
api.alpha_rarefaction_plot('moving-pictures-tutorial/alpha-rarefaction.qzv',
                           hue='body-site',
                           metric='observed_features',
                           figsize=(12, 7),
                           show_legend=True)
```

[[images/Graph-Gallery/output_12_1.png]]










# Alpha Diversity <a name="Alpha-Diversity"></a>

```
api.alpha_diversity_plot('moving-pictures-tutorial/faith-pd-group-significance.qzv',
                         'body-site',
                         figsize=(8, 5))
```

[[images/Graph-Gallery/output_14_1.png]]










# Beta Diversity <a name="Beta-Diversity"></a>

## 2D <a name="2D"></a>

```
api.beta_2d_plot('moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza',
                 'moving-pictures-tutorial/sample-metadata.tsv',
                 hue='body-site',
                 figsize=(8, 8),
                 show_legend=True,
                 legend_loc='upper left')
```

[[images/Graph-Gallery/output_17_1.png]]


## 3D <a name="3D"></a>

```
api.beta_3d_plot('moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza',
                 'moving-pictures-tutorial/sample-metadata.tsv',
                 'body-site',
                 figsize=(8, 8),
                 show_legend=True,
                 azim=60)
```

[[images/Graph-Gallery/output_19_1.png]]










# Distance Matrix Histogram <a name="Distance-Matrix-Histogram"></a>

```
api.distance_matrix_plot('moving-pictures-tutorial/unweighted_unifrac_distance_matrix.qza',
                         figsize=(6, 4))
```

[[images/Graph-Gallery/output_21_1.png]]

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

[[images/Graph-Gallery/output_24_1.png]]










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

[[images/Graph-Gallery/output_26_0.png]]










## Box Chart <a name="Box-Chart"></a>

```
qzv_file = 'moving-pictures-tutorial/taxa-bar-plots.qzv'

api.taxa_abundance_box_plot(qzv_file,
                            figsize=(10, 6),
                            level=2,
                            count=8,
                            brief_xlabels=True)
```

[[images/Graph-Gallery/output_28_1.png]]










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

[[images/Graph-Gallery/output_30_1.png]]










# ANCOM Volcano Plot <a name="ANCOM-Volcano-Plot"></a>

```
api.ancom_volcano_plot('moving-pictures-tutorial/ancom-subject.qzv',
                       figsize=(8, 5))
```

[[images/Graph-Gallery/output_32_1.png]]