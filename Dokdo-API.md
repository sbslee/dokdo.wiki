**Important note: This page assumes you are using the latest Dokdo version 1.7.0. If you are using an older version, please consider updating.**

# Table of Contents

* [Introduction](#Introduction)
* [Tips](#Tips)
    * [Setting Figure Properties](#Setting-Figure-Properties)
        * [Aesthetics](#Aesthetics)
        * [Plot Size](#Plot-Size)
        * [Title, Axis, Legend, Font Size](#_artist)
        * [Sample Filtering](#Sample-Filtering)
    * [Plotting Legend Separately](#Plotting-Legend-Separately)
    * [Plotting QIIME 2 Files vs. Objects](#Plotting-QIIME-2-Files-vs-Objects)
* [General Methods](#General-Methods)
    * [get_mf](#get_mf)
    * [ordinate](#ordinate)
    * [pname](#pname)
    * [num2sig](#num2sig)
    * [wilcoxon](#wilcoxon)
    * [mannwhitneyu](#mannwhitneyu)
* [Main Plotting Methods](#Main-Plotting-Methods)
    * [read_quality_plot](#read_quality_plot)
    * [denoising_stats_plot](#denoising_stats_plot)
    * [alpha_rarefaction_plot](#alpha_rarefaction_plot)
    * [alpha_diversity_plot](#alpha_diversity_plot)
    * [beta_2d_plot](#beta_2d_plot)
    * [beta_3d_plot](#beta_3d_plot)
    * [beta_scree_plot](#beta_scree_plot)
    * [beta_parallel_plot](#beta_parallel_plot)
    * [distance_matrix_plot](#distance_matrix_plot)
    * [taxa_abundance_bar_plot](#taxa_abundance_bar_plot)
    * [taxa_abundance_box_plot](#taxa_abundance_box_plot)
    * [ancom_volcano_plot](#ancom_volcano_plot)
* [Other Plotting Methods](#Other-Plotting-Methods)
    * [addsig](#addsig)
    * [addpairs](#addpairs)
    * [addbiplot](#addbiplot)
    * [barplot](#barplot)
    * [heatmap](#heatmap)
    * [regplot](#regplot)










# Introduction <a name="Introduction"></a>

This page describes the Dokdo API, which is designed to be used with Jupyter Notebook in Python. Before using the Dokdo API, please make sure your notebook is open within an environment where QIIME 2 and Dokdo are already installed.

First, at the beginning of your notebook, enter the following to import the Dokdo API.

```
import dokdo
```

Next, add the following to make figures. You should have the `matplotlib` package already installed in your environment because it is included in QIIME 2 installation. With the magic function `%matplotlib inline`, the output of plotting methods will be displayed inline within Jupyter Notebook.

```
import matplotlib.pyplot as plt
%matplotlib inline
```

Finally, set the seed so that our results are reproducible.

```
import numpy as np
np.random.seed(1)
```










# Tips <a name="Tips"></a>

## Setting Figure Properties <a name="Setting-Figure-Properties"></a>

In this section, you'll learn how to control various properties of a figure using the plotting method `denoising_stats_plot` as an example. This method creates a grouped box chart using denoising statistics from the DADA 2 algorithm. For more details about the method, see the [denoising_stats_plot](#denoising_stats_plot) section.

Let's start with a toy example. The figure below does not have a legend, which is bad, but let's not worry about that now.

```
qza_file = 'data/atacama-soil-microbiome-tutorial/denoising-stats.qza'
metadata_file = 'data/atacama-soil-microbiome-tutorial/sample-metadata.tsv'
where = 'transect-name'

args = [qza_file, metadata_file, where]

dokdo.denoising_stats_plot(*args)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-1-20210311.png')
```

[[images/Dokdo-API/Setting-Figure-Properties-1-20210311.png]]

### Aesthetics <a name="Aesthetics"></a>

The first thing we can do is changing the figure style. I personally like the `seaborn` package's default style.

```
import seaborn as sns

with sns.axes_style('darkgrid'):
    dokdo.denoising_stats_plot(*args)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-2-20210311.png')
```

[[images/Dokdo-API/Setting-Figure-Properties-2-20210311.png]]

If you're coming from the world of R software, you may find the `ggplot` style more soothing for your eyes.

```
import matplotlib.pyplot as plt

with plt.style.context('ggplot'):
    dokdo.denoising_stats_plot(*args)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-3-20210311.png')
```

[[images/Dokdo-API/Setting-Figure-Properties-3-20210311.png]]

Note that in both cases, the styling is set locally. If you plan to make many plots and want to set the style for all of them (i.e. globally), use the following.

```
import seaborn as sns
sns.set()
# import matplotlib.pyplot as plt
# plt.style.use('ggplot')
```

Finally, you can turn off the styling at any point after setting it globally with the following.

```
# import matplotlib
# matplotlib.rc_file_defaults()
```

### Plot Size <a name="Plot-Size"></a>

There are various ways you can control the figure size. The easiest way is to use the `figsize` argument in a plotting method call, as shown below.

```
dokdo.denoising_stats_plot(*args, figsize=(9, 3))

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-4-20210311.png')
```

[[images/Dokdo-API/Setting-Figure-Properties-4-20210311.png]]

If you plan to draw more than one plot in the same figure (i.e. multiple "subplots"), you can specify size for the entire figure in the following way.

```
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(9, 3))

dokdo.denoising_stats_plot(*args, ax=ax1)
dokdo.denoising_stats_plot(*args, ax=ax2)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-5-20210311.png')
```

[[images/Dokdo-API/Setting-Figure-Properties-5-20210311.png]]

You can also set the width and/or height of individual subplots using `width_ratios` and `height_ratios` from `gridspec_kw`.

```
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(9, 3), gridspec_kw={'width_ratios': [8, 2]})

dokdo.denoising_stats_plot(*args, ax=ax1)
dokdo.denoising_stats_plot(*args, ax=ax2)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-6-20210311.png')
```

[[images/Dokdo-API/Setting-Figure-Properties-6-20210311.png]]

Alternatively, you can combine empty subplots to create a bigger subplot using `gridspec`.

```
import matplotlib.gridspec as gridspec

fig, axes  = plt.subplots(2, 2, figsize=(9, 5))

dokdo.denoising_stats_plot(*args, ax=axes[0][0])
dokdo.denoising_stats_plot(*args, ax=axes[1][0])

gs = axes[0, 1].get_gridspec()

for ax in axes[0:2, 1]:
    ax.remove()

axbig = fig.add_subplot(gs[0:2, 1])
dokdo.denoising_stats_plot(*args, ax=axbig)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-7-20210311.png')
```

[[images/Dokdo-API/Setting-Figure-Properties-7-20210311.png]]

### Title, Axis, Legend, Font Size <a name="_artist"></a>

Each main plotting method takes a dictionary argument called `artist_kwargs` as input that is passed down to the private method `_artist` as shown below. For example, the `show_legend` argument defined in `_artist` is set as `False` by default, which means if you want to include the figure legend, you should include `artist_kwargs=dict(show_legend=True)` in your method call.

Note that internally, different plotting methods use a different set of default keyword arguments for `_artist`. For example, by default, the `denoising_stats_plot` method passes `ylabel='Read depth'` to `_artist` whereas the `taxa_abundance_bar_plot` method passes `ylabel='Relative abundance (%)'`. Of course, you can always easily change the y-axis label with `artist_kwargs=dict(ylabel='My new y-axis label')`

```
Help on function _artist in module dokdo.api.common:

_artist(ax, title=None, title_fontsize=None, xlabel=None, xlabel_fontsize=None, ylabel=None, ylabel_fontsize=None, zlabel=None, zlabel_fontsize=None, xticks=None, yticks=None, xticklabels=None, xticklabels_fontsize=None, yticklabels=None, yticklabels_fontsize=None, xrot=None, xha=None, xmin=None, xmax=None, ymin=None, ymax=None, xlog=False, ylog=False, hide_xtexts=False, hide_ytexts=False, hide_ztexts=False, hide_xlabel=False, hide_ylabel=False, hide_zlabel=False, hide_xticks=False, hide_yticks=False, hide_zticks=False, hide_xticklabels=False, hide_yticklabels=False, hide_zticklabels=False, show_legend=False, legend_loc='best', legend_ncol=1, legend_labels=None, remove_duplicates=False, legend_only=False, legend_fontsize=None, legend_markerscale=None, legend_lw=None, legend_title=None, plot_method=None)
    This method controls various properties of a figure.

    Parameters
    ----------
    ax : matplotlib.axes.Axes
        Axes object to draw the plot onto.
    title : str, optional
        Sets the figure title.
    title_fontsize : float or str, optional
        Sets the title font size.
    xlabel : str, optional
        Set the x-axis label.
    xlabel_fontsize : float or str, optional
        Sets the x-axis label font size.
    ylabel : str, optional
        Set the y-axis label.
    ylabel_fontsize : float or str, optional
        Sets the y-axis label font size.
    zlabel : str, optional
        Set the z-axis label.
    zlabel_fontsize : float or str, optional
        Sets the z-axis label font size.
    xticks : list, optional
        Positions of x-axis ticks.
    yticks : list, optional
        Positions of y-axis ticks.
    xticklabels : list, optional
        Tick labels for the x-axis.
    xticklabels_fontsize : float or str, optional
        Font size for the x-axis tick labels.
    yticklabels : list, optional
        Tick labels for the y-axis.
    yticklabels_fontsize : float or str, optional
        Font size for the y-axis tick labels.
    xrot : float, optional
        Rotation degree of tick labels for the x-axis.
    xha : str, optional
        Horizontal alignment of tick labels for the x-axis.
    xmin : float, optional
        Minimum value for the x-axis.
    xmax : float, optional
        Maximum value for the x-axis.
    ymin : float, optional
        Minimum value for the y-axis.
    ymax : float, optional
        Maximum value for the x-axis.
    xlog : bool, default: False
        Draw the x-axis in log scale.
    ylog : bool, default: False
        Draw the y-axis in log scale.
    hide_xtexts : bool, default: False
        Hides all the x-axis texts.
    hide_ytexts : bool, default: False
        Hides all the y-axis texts.
    hide_ztexts : bool, default: False
        Hides all the z-axis texts.
    hide_xlabel : bool, default: False
        Hides the x-axis label.
    hide_ylabel : bool, default: False
        Hides the y-axis label.
    hide_zlabel : bool, default: False
        Hides the z-axis label.
    hide_xticks : bool, default: False
        Hides ticks and tick labels for the x-axis.
    hide_yticks : bool, default: False
        Hides ticks and tick labels for the y-axis.
    hide_zticks : bool, default: False
        Hides ticks and tick labels for the z-axis.
    hide_xticklabels : bool, default: False
        Hides tick labels for the x-axis.
    hide_yticklabels : bool, default: False
        Hides tick labels for the y-axis.
    hide_zticklabels : bool, default: False
        Hides tick labels for the z-axis.
    show_legend : bool, default: False
        Show the figure legend.
    legend_loc : str, default: 'best'
        Legend location specified as in matplotlib.pyplot.legend.
    legend_ncol : int, default: 1
        Number of columns that the legend has.
    legend_only : bool, default: False
        Clear the figure and display the legend only.
    legend_fontsize : float or str, optional
        Sets the legend font size.
    legend_markerscale : float, optional
        Relative size of legend markers compared with the original.
    legend_lw : float, optional
        Width of the lines in the legend.
    legend_title: str, optional
        Legend title.
    plot_method : str, optional
        Name of the plotting method. This argument is internally used for
        the `alpha_rarefaction_plot` method. Not to be used by users.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    Notes
    -----
    Font size can be specified by provding a number or a string as defined in:
    {'xx-small', 'x-small', 'small', 'medium', 'large', 'x-large', 'xx-large'}.
```

Below are some simple examples.

```
fig, [[ax1, ax2, ax3], [ax4, ax5, ax6]] = plt.subplots(2, 3, figsize=(15, 8))

artist_kwargs1 = dict(title='My title')
artist_kwargs2 = dict(title='ylog=True', ylog=True, ymin=0.5E1, ymax=1.5E5)
artist_kwargs3 = dict(title='legend_ncol=2', show_legend=True, legend_ncol=2)
artist_kwargs4 = dict(title='hide_yticks=True', hide_yticks=True)
artist_kwargs5 = dict(title='title_fontsize=20', title_fontsize=20)
artist_kwargs6 = dict(title='legend_fontsize=15', show_legend=True, legend_ncol=2, legend_fontsize=15)

dokdo.denoising_stats_plot(*args, ax=ax1, artist_kwargs=artist_kwargs1)
dokdo.denoising_stats_plot(*args, ax=ax2, artist_kwargs=artist_kwargs2)
dokdo.denoising_stats_plot(*args, ax=ax3, artist_kwargs=artist_kwargs3)
dokdo.denoising_stats_plot(*args, ax=ax4, artist_kwargs=artist_kwargs4)
dokdo.denoising_stats_plot(*args, ax=ax5, artist_kwargs=artist_kwargs5)
dokdo.denoising_stats_plot(*args, ax=ax6, artist_kwargs=artist_kwargs6)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-8-20210311.png')
```

[[images/Dokdo-API/Setting-Figure-Properties-8-20210311.png]]

### Sample Filtering <a name="Sample-Filtering"></a>

Sometimes, you may want to plot only a subset of the samples. This can be easily done by providing filtered metadata to the plotting method.

```
from qiime2 import Metadata

mf = dokdo.get_mf(metadata_file)
mf = mf[mf['transect-name'] == 'Yungay']
metadata = Metadata(mf)

dokdo.denoising_stats_plot(qza_file, metadata=metadata, where=where)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-9-20210311.png')
```

[[images/Dokdo-API/Setting-Figure-Properties-9-20210311.png]]

## Plotting Legend Separately <a name="Plotting-Legend-Separately"></a>

In some situations, we may wish to plot the graph and the legend separately. For example, the `taxa_abundance_bar_plot` method by default displays the whole taxa name, which can be quite long and disrupting as shown below.

```
qzv_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'

dokdo.taxa_abundance_bar_plot(qzv_file,
                              level=2,
                              count=8,
                              figsize=(9, 5),
                              artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/Plotting-Legend-Separately-1C.png')
```

[[images/Dokdo-API/Plotting-Legend-Separately-1C.png]]

We can ameliorate the issue by plotting the legend separately with `legend_only=True`.

```
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(11, 5), gridspec_kw={'width_ratios': [9, 1]})

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax1,
                              level=2,
                              count=8)

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax2,
                              level=2,
                              count=8,
                              artist_kwargs=dict(legend_loc='upper left',
                                                 legend_only=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/Plotting-Legend-Separately-2C.png')
```

[[images/Dokdo-API/Plotting-Legend-Separately-2C.png]]










## Plotting QIIME 2 Files vs. Objects <a name="Plotting-QIIME-2-Files-vs-Objects"></a>

Thus far, for plotting purposes, we have only used files created by the QIIME 2 CLI (i.e. `.qza` and `.qzv` files). However, we can also plot Python objects created by the QIIME 2 API.

For example, we can directly plot the Artifact object from the `diversity.visualizers.alpha_rarefaction` method (i.e. QIIME 2 API).

```
from qiime2 import Artifact
from qiime2 import Metadata
from qiime2.plugins import diversity

table = Artifact.load('data/moving-pictures-tutorial/table.qza')
phylogeny = Artifact.load('data/moving-pictures-tutorial/rooted-tree.qza')
metadata = Metadata.load('data/moving-pictures-tutorial/sample-metadata.tsv')

rarefaction_result = diversity.visualizers.alpha_rarefaction(table=table,
                                                             metadata=metadata,
                                                             phylogeny=phylogeny,
                                                             max_depth=4000)
rarefaction = rarefaction_result.visualization

dokdo.alpha_rarefaction_plot(rarefaction)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Plotting-QIIME-2-Objects-1C.png')
```

[[images/Dokdo-API/Plotting-QIIME-2-Objects-1C.png]]

As expected, above gives the same result as using the Visualization file created by the `qiime diversity alpha-rarefaction` command (i.e. QIIME 2 CLI).

```
qzv_file = 'data/moving-pictures-tutorial/alpha-rarefaction.qzv'

dokdo.alpha_rarefaction_plot(qzv_file)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Plotting-QIIME-2-Objects-2C.png')
```

[[images/Dokdo-API/Plotting-QIIME-2-Objects-2C.png]]










# General Methods <a name="General-Methods"></a>

## get_mf <a name="get_mf"></a>

```
Help on function get_mf in module dokdo.api.get_mf:

get_mf(metadata)
    Convert a file or object from QIIME 2 metadata to a dataframe.

    This method automatically detects the type of input metadata and
    then converts it to a pandas.DataFrame object.

    Parameters
    ----------
    metadata : str or qiime2.Metadata
        Metadata file or object.

    Returns
    -------
    pandas.DataFrame
        DataFrame object containing metadata.
```

This is a simple example.

```
mf = dokdo.get_mf('data/moving-pictures-tutorial/sample-metadata.tsv')
mf.head()
```

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>barcode-sequence</th>
      <th>body-site</th>
      <th>year</th>
      <th>month</th>
      <th>day</th>
      <th>subject</th>
      <th>reported-antibiotic-usage</th>
      <th>days-since-experiment-start</th>
    </tr>
    <tr>
      <th>sample-id</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>L1S8</th>
      <td>AGCTGACTAGTC</td>
      <td>gut</td>
      <td>2008.0</td>
      <td>10.0</td>
      <td>28.0</td>
      <td>subject-1</td>
      <td>Yes</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>L1S57</th>
      <td>ACACACTATGGC</td>
      <td>gut</td>
      <td>2009.0</td>
      <td>1.0</td>
      <td>20.0</td>
      <td>subject-1</td>
      <td>No</td>
      <td>84.0</td>
    </tr>
    <tr>
      <th>L1S76</th>
      <td>ACTACGTGTGGT</td>
      <td>gut</td>
      <td>2009.0</td>
      <td>2.0</td>
      <td>17.0</td>
      <td>subject-1</td>
      <td>No</td>
      <td>112.0</td>
    </tr>
    <tr>
      <th>L1S105</th>
      <td>AGTGCGATGCGT</td>
      <td>gut</td>
      <td>2009.0</td>
      <td>3.0</td>
      <td>17.0</td>
      <td>subject-1</td>
      <td>No</td>
      <td>140.0</td>
    </tr>
    <tr>
      <th>L2S155</th>
      <td>ACGATGCGACCA</td>
      <td>left palm</td>
      <td>2009.0</td>
      <td>1.0</td>
      <td>20.0</td>
      <td>subject-1</td>
      <td>No</td>
      <td>84.0</td>
    </tr>
  </tbody>
</table>
</div>










## ordinate <a name="ordinate"></a>

```
Help on function ordinate in module dokdo.api.ordinate:

ordinate(table, metadata=None, metric='jaccard', sampling_depth=-1, phylogeny=None, number_of_dimensions=None, biplot=False)
    Perform ordination using principal coordinate analysis (PCoA).

    This method wraps multiple QIIME 2 methods to perform ordination and
    returns Artifact object containing PCoA results.

    Under the hood, this method filters the samples (if requested), performs
    rarefying of the feature table (if requested), computes distance matrix,
    and then runs PCoA.

    By default, the method returns PCoAResults. For creating a biplot,
    use `biplot=True` which returns PCoAResults % Properties('biplot').

    Parameters
    ----------
    table : str or qiime2.Artifact
        Artifact file or object corresponding to FeatureTable[Frequency].
    metadata : str or qiime2.Metadata, optional
        Metadata file or object. All samples in 'metadata' that are also in
        the feature table will be retained.
    metric : str, default: 'jaccard'
        Metric used for distance matrix computation ('jaccard',
        'bray_curtis', 'unweighted_unifrac', or 'weighted_unifrac').
    sampling_depth : int, default: -1
        If negative, skip rarefying. If 0, rarefy to the sample with minimum
        depth. Otherwise, rarefy to the provided sampling depth.
    phylogeny : str, optional
        Rooted tree file. Required if using 'unweighted_unifrac', or
        'weighted_unifrac' as metric.
    number_of_dimensions : int, optional
        Dimensions to reduce the distance matrix to.
    biplot : bool, default: False
        If true, return PCoAResults % Properties('biplot').

    Returns
    -------
    qiime2.Artifact
        Artifact object corresponding to PCoAResults or
        PCoAResults % Properties('biplot').

    See Also
    --------
    beta_2d_plot
    beta_3d_plot
    beta_scree_plot
    beta_parallel_plot

    Notes
    -----
    The resulting Artifact object can be directly used for plotting.
```

Below is a simple example. Note that the default distance metric used is `jaccard`. The resulting object `pcoa` can be directly used for plotting by the `beta_2d_plot` method as shown below.

```
table_file = 'data/moving-pictures-tutorial/table.qza'
metadata_file = 'data/moving-pictures-tutorial/sample-metadata.tsv'

pcoa_results = dokdo.ordinate(table_file)
dokdo.beta_2d_plot(pcoa_results, metadata=metadata_file, hue='body-site', artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/ordinate-1-20210405.png')
```

[[images/Dokdo-API/ordinate-1-20210405.png]]

You can choose a subset of samples.

```
from qiime2 import Metadata

mf = dokdo.get_mf(metadata_file)
mf = mf[mf['body-site'].isin(['gut', 'left palm'])]

pcoa_results = dokdo.ordinate(table_file, metadata=Metadata(mf))
dokdo.beta_2d_plot(pcoa_results, metadata=metadata_file, hue='body-site', artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/ordinate-2-20210405.png')
```

[[images/Dokdo-API/ordinate-2-20210405.png]]

You can also generate a biplot.

```
pcoa_results = dokdo.ordinate(table_file, biplot=True, number_of_dimensions=10)

fig, ax = plt.subplots(1, 1, figsize=(8, 8))

dokdo.beta_2d_plot(pcoa_results, ax=ax, metadata=metadata_file, hue='body-site', artist_kwargs=dict(show_legend=True))
dokdo.addbiplot(pcoa_results, ax=ax, count=7)

plt.tight_layout()
plt.savefig('images/Dokdo-API/ordinate-3-20210405.png')
```

[[images/Dokdo-API/ordinate-3-20210405.png]]










## pname <a name="pname"></a>

```
Help on function pname in module dokdo.api.pname:

pname(name)
    Return a prettified taxon name.

    Parameters
    ----------
    name : str
        Taxon name.

    Returns
    -------
    str
        Prettified name.
```

Below are some examples.

```
a = 'd__Bacteria;p__Actinobacteriota;c__Actinobacteria;o__Actinomycetales;f__Actinomycetaceae;g__Actinomyces;s__Schaalia_radingae'
b = 'Unassigned;__;__;__;__;__;__'
c = 'd__Bacteria;__;__;__;__;__;__'
d = 'd__Bacteria;p__Acidobacteriota;c__Acidobacteriae;o__Bryobacterales;f__Bryobacteraceae;g__Bryobacter;__'

print(dokdo.pname(a))
print(dokdo.pname(b))
print(dokdo.pname(c))
print(dokdo.pname(d))
```

```
s__Schaalia_radingae
Unassigned
d__Bacteria
g__Bryobacter
```










## num2sig <a name="num2sig"></a>

```
Help on function num2sig in module dokdo.api.num2sig:

num2sig(num)
    Convert a p-avalue to a signifiacne annotation.

    Significance annotations are defined as follows:

    | P-value              | Signifiacne |
    | -------------------- | ----------- |
    |   0.05 < P           | ns          |
    |   0.01 < P <= 0.05   | *           |
    |  0.001 < P <= 0.01   | **          |
    | 0.0001 < P <= 0.001  | ***         |
    |          P <= 0.0001 | ****        |

    Parameters
    ----------
    num : float
        P-value to be converted.

    Returns
    -------
    str
        Signifiance annotation.
```

Below are some examples.

```
print(dokdo.num2sig(0.06))
print(dokdo.num2sig(0.03))
print(dokdo.num2sig(0.009))
print(dokdo.num2sig(0.0005))
print(dokdo.num2sig(1E-9))
```

```
ns
*
**
***
****
```










## wilcoxon <a name="wilcoxon"></a>

```
Help on function wilcoxon in module dokdo.api.wilcoxon:

wilcoxon(taxon, csv_file, subject, category, group1, group2, ann=False)
    Compute the p-value from the Wilcoxon Signed-rank test.

    This method tests the null hypothesis that two related paired
    samples come from the same distribution for a given taxon
    using the `scipy.stats.wilcoxon()` method.

    Note that one of the inputs for this method is a .csv file
    from the `dokdo.taxa_abundance_box_plot()` method which
    contains the relvant data (e.g. relative abundance).

    Parameters
    ----------
    taxon : str
        Target taxon name.
    csv_file : str
        Path to the .csv file.
    subject : str
        Column name to indicate pair information.
    category : str
        Column name to be tested.
    group1 : str
        First group in the category column.
    group2 : str
        Second group in the category column.
    ann : bool, default: False
        If True, return a signifiacne annotation instead of a p-value.
        See `dokdo.num2sig` for how signifiacne levels are defined.

    Returns
    -------
    float or str
        P-value or signifiance annotatiom.
```

Below is a simple example where we pretend we only have the samples shown below and they are from a single subject. We are interested in comparing the relative abundance of the phylum *Preteobacteria* between the left palm and right palm. We also want to perofrm the comparison in the context of `days-since-experiment-start` (i.e. paired comparison).

```
from qiime2 import Metadata

metadata = Metadata.load('data/moving-pictures-tutorial/sample-metadata.tsv')
sample_names = ['L2S240', 'L3S242', 'L2S155', 'L4S63', 'L2S175', 'L3S313', 'L2S204', 'L4S112', 'L2S222', 'L4S137']
metadata = metadata.filter_ids(sample_names)
mf = dokdo.get_mf(metadata)
mf = mf[['body-site', 'days-since-experiment-start']]
mf.sort_values(['days-since-experiment-start', 'body-site'])
```

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>body-site</th>
      <th>days-since-experiment-start</th>
    </tr>
    <tr>
      <th>sample-id</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>L2S240</th>
      <td>left palm</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>L3S242</th>
      <td>right palm</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>L2S155</th>
      <td>left palm</td>
      <td>84.0</td>
    </tr>
    <tr>
      <th>L4S63</th>
      <td>right palm</td>
      <td>84.0</td>
    </tr>
    <tr>
      <th>L2S175</th>
      <td>left palm</td>
      <td>112.0</td>
    </tr>
    <tr>
      <th>L3S313</th>
      <td>right palm</td>
      <td>112.0</td>
    </tr>
    <tr>
      <th>L2S204</th>
      <td>left palm</td>
      <td>140.0</td>
    </tr>
    <tr>
      <th>L4S112</th>
      <td>right palm</td>
      <td>140.0</td>
    </tr>
    <tr>
      <th>L2S222</th>
      <td>left palm</td>
      <td>168.0</td>
    </tr>
    <tr>
      <th>L4S137</th>
      <td>right palm</td>
      <td>168.0</td>
    </tr>
  </tbody>
</table>
</div>

```
taxon = 'k__Bacteria;p__Proteobacteria'
csv_file = 'output/Dokdo-API/wilcoxon.csv'
barplot_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'

ax = dokdo.taxa_abundance_box_plot(barplot_file, level=2, hue='body-site', taxa_names=[taxon],
                                   show_others=False, figsize=(6, 6), sample_names=sample_names,
                                   include_samples={'body-site': ['left palm', 'right palm']},
                                   csv_file=csv_file, artist_kwargs=dict(show_legend=True, ymax=70))

dokdo.addpairs(taxon, csv_file, 'days-since-experiment-start', 'body-site', ['left palm', 'right palm'], ax=ax)

plt.tight_layout()
plt.savefig('images/Dokdo-API/wilcoxon-1-20210308.png')
```

[[images/Dokdo-API/wilcoxon-1-20210308.png]]

```
p_value = dokdo.wilcoxon(taxon, csv_file, 'days-since-experiment-start', 'body-site', 'left palm', 'right palm')
print(f'The p-value is {p_value:.6f}')
```

```
The p-value is 0.062500
```










## mannwhitneyu <a name="mannwhitneyu"></a>

```
Help on function mannwhitneyu in module dokdo.api.mannwhitneyu:

mannwhitneyu(taxon, csv_file, category, group1, group2, ann=False)
    Compute the p-value from the Mann–Whitney U test.

    This method tests the null hypothesis that two independent
    samples come from the same distribution for a given taxon
    using the `scipy.stats.mannwhitneyu()` method.

    Note that one of the inputs for this method is a .csv file
    from the `dokdo.taxa_abundance_box_plot()` method which
    contains the relvant data (e.g. relative abundance).

    Parameters
    ----------
    taxon : str
        Target taxon name.
    csv_file : str
        Path to the .csv file.
    category : str
        Column name to be tested.
    group1 : str
        First group in the category column.
    group2 : str
        Second group in the category column.
    ann : bool, default: False
        If True, return a signifiacne annotation instead of a p-value.
        See `dokdo.num2sig` for how signifiacne levels are defined.

    Returns
    -------
    float or str
        P-value or signifiance annotation.
```

Below is a sample example where we compare the relative abundance of the phylum *Proteobacteria* between the left palm and right palm. Before we can calculate the p-value for this comparison, we first need to create a .csv file containing the relevant data using the `taxa_abundance_box_plot()` method.

```
taxon = 'k__Bacteria;p__Proteobacteria'
csv_file = 'output/Dokdo-API/mannwhitneyu.csv'
barplot_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'

ax = dokdo.taxa_abundance_box_plot(barplot_file, level=2, hue='body-site', taxa_names=[taxon],
                                   show_others=False, figsize=(6, 6), add_datapoints=True,
                                   include_samples={'body-site': ['left palm', 'right palm']},
                                   csv_file=csv_file, artist_kwargs=dict(show_legend=True, ymax=70))

plt.tight_layout()
plt.savefig('images/Dokdo-API/mannwhitneyu-1-20210308.png')
```

[[images/Dokdo-API/mannwhitneyu-1-20210308.png]]

```
p_value = dokdo.mannwhitneyu(taxon, csv_file, 'body-site', 'left palm', 'right palm')
print(f'The p-value is {p_value:.6f}')
```

```
The p-value is 0.235243
```










# Main Plotting Methods <a name="Main-Plotting-Methods"></a>

## read_quality_plot <a name="read_quality_plot"></a>

```
Help on function read_quality_plot in module dokdo.api.read_quality_plot:

read_quality_plot(demux, strand='forward', ax=None, figsize=None, artist_kwargs=None)
    Create a read quality plot.

    Parameters
    ----------
    demux : str or qiime2.Visualization
        Visualization file or object from the q2-demux plugin.
    strand : str, default: 'forward'
        Read strand to be displayed (either 'forward' or 'reverse').
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    Notes
    -----
    Example usage of the q2-demux plugin:
        CLI -> $ qiime demux summarize [OPTIONS]
        API -> from qiime2.plugins.demux.visualizers import summarize
```

Below is a simple example.


```
qzv_file = 'data/atacama-soil-microbiome-tutorial/demux-subsample.qzv'

fig, [ax1, ax2] = plt.subplots(1, 2)

artist_kwargs1 = dict(title='Forward read')
artist_kwargs2 = dict(title='Reverse read', hide_ylabel=True, hide_yticklabels=True)

dokdo.read_quality_plot(qzv_file, strand='forward', ax=ax1, artist_kwargs=artist_kwargs1)
dokdo.read_quality_plot(qzv_file, strand='reverse', ax=ax2, artist_kwargs=artist_kwargs2)

plt.tight_layout()
plt.savefig('images/Dokdo-API/read_quality_plot-1C.png')
```

[[images/Dokdo-API/read_quality_plot-1C.png]]










## denoising_stats_plot <a name="denoising_stats_plot"></a>

```
Help on function denoising_stats_plot in module dokdo.api.denoising_stats_plot:

denoising_stats_plot(stats, metadata, where, ax=None, figsize=None, pseudocount=False, order=None, hide_nsizes=False, artist_kwargs=None)
    Create a grouped box chart for denoising statistics from DADA 2.

    Parameters
    ----------
    stats : str or qiime2.Artifact
        Artifact file or object from the q2-dada2 plugin.
    metadata : str or qiime2.Metadata
        Metadata file or object.
    where : str
        Column name of the sample metadata.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    pseudocount : bool, default: False
        Add pseudocount to remove zeros.
    order : list, optional
        Order to plot the categorical levels in.
    hide_nsizes : bool, default: False
        Hide sample size from x-axis labels.
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    Notes
    -----
    Example usage of the q2-dada2 plugin:
        CLI -> qiime dada2 denoise-paired [OPTIONS]
        API -> from qiime2.plugins.dada2.methods import denoise_paired
```

Below is a simple example.

```
qza_file = 'data/atacama-soil-microbiome-tutorial/denoising-stats.qza'
metadata_file = 'data/atacama-soil-microbiome-tutorial/sample-metadata.tsv'

dokdo.denoising_stats_plot(qza_file, metadata_file, 'transect-name', artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/denoising_stats_plot-1C.png')
```

[[images/Dokdo-API/denoising_stats_plot-1C.png]]










## alpha_rarefaction_plot <a name="alpha_rarefaction_plot"></a>

```
Help on function alpha_rarefaction_plot in module dokdo.api.alpha_rarefaction_plot:

alpha_rarefaction_plot(rarefaction, hue='sample-id', metric='shannon', ax=None, figsize=None, hue_order=None, units=None, estimator='mean', seed=1, artist_kwargs=None)
    Create an alpha rarefaction plot.

    Parameters
    ----------
    rarefaction : str or qiime2.Visualization
        Visualization file or object from the q2-diversity plugin.
    hue : str, default: 'sample-id'
        Grouping variable that will produce lines with different colors. If not
        provided, sample IDs will be used.
    metric : str, default: 'shannon'
        Diversity metric ('shannon', 'observed_features', or 'faith_pd').
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    hue_order : list, optional
        Specify the order of categorical levels of the 'hue' semantic.
    units : str, optional
        Grouping variable identifying sampling units. When used, a separate
        line will be drawn for each unit with appropriate semantics, but no
        legend entry will be added.
    estimator : str, default: 'mean', optional
        Method for aggregating across multiple observations of the y variable
        at the same x level. If None, all observations will be drawn.
    seed : int, default: 1
        Seed for reproducible bootstrapping.
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    Notes
    -----
    Example usage of the q2-diversity plugin:
        CLI -> qiime diversity alpha-rarefaction [OPTIONS]
        API -> from qiime2.plugins.diversity.visualizers import alpha_rarefaction
```

Below is a simple example.

```
qzv_file = 'data/moving-pictures-tutorial/alpha-rarefaction.qzv'
artist_kwargs = dict(show_legend=True, legend_ncol=5)

dokdo.alpha_rarefaction_plot(qzv_file,
                             figsize=(8, 5),
                             artist_kwargs=artist_kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/alpha_rarefaction_plot-1-20210109.png')
```

[[images/Dokdo-API/alpha_rarefaction_plot-1-20210109.png]]

We can group the samples by body-site.

```
artist_kwargs = dict(show_legend=True)

dokdo.alpha_rarefaction_plot(qzv_file,
                             hue='body-site',
                             metric='observed_features',
                             figsize=(8, 5),
                             units='sample-id',
                             estimator=None,
                             artist_kwargs=artist_kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/alpha_rarefaction_plot-2-20210109.png')
```

[[images/Dokdo-API/alpha_rarefaction_plot-2-20210109.png]]

Alternatively, we can aggregate the samples by body-site.

```
artist_kwargs = dict(show_legend=True)

dokdo.alpha_rarefaction_plot(qzv_file,
                             hue='body-site',
                             metric='observed_features',
                             figsize=(8, 5),
                             artist_kwargs=artist_kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/alpha_rarefaction_plot-3-20210109.png')
```

[[images/Dokdo-API/alpha_rarefaction_plot-3-20210109.png]]










## alpha_diversity_plot <a name="alpha_diversity_plot"></a>

```
Help on function alpha_diversity_plot in module dokdo.api.alpha_diversity_plot:

alpha_diversity_plot(alpha_diversity, metadata, where, ax=None, figsize=None, add_swarmplot=False, order=None, hide_nsizes=False, artist_kwargs=None)
    Create an alpha diversity plot.

    Parameters
    ----------
    alpha_diversity : str or qiime2.Artifact
        Artifact file or object with the semantic type
        `SampleData[AlphaDiversity]`.
    metadata : str or qiime2.Metadata
        Metadata file or object.
    where : str
        Column name to be used for the x-axis.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    add_swarmplot : bool, default: False
        Add a swarm plot on top of the box plot.
    order : list, optional
        Order to plot the categorical levels in.
    hide_nsizes : bool, default: False
        Hide sample size from x-axis labels.
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.
```

Below is a simple example.

```
qzv_file = 'data/moving-pictures-tutorial/faith_pd_vector.qza'
metadata_file = 'data/moving-pictures-tutorial/sample-metadata.tsv'

dokdo.alpha_diversity_plot(qzv_file, metadata_file, 'body-site')

plt.tight_layout()
plt.savefig('images/Dokdo-API/alpha_diversity_plot-1-20210307.png')
```

[[images/Dokdo-API/alpha_diversity_plot-1-20210307.png]]










## beta_2d_plot <a name="beta_2d_plot"></a>

```
Help on function beta_2d_plot in module dokdo.api.beta_2d_plot:

beta_2d_plot(pcoa_results, metadata=None, hue=None, size=None, style=None, s=80, alpha=None, ax=None, figsize=None, hue_order=None, style_order=None, legend_type='brief', artist_kwargs=None)
    Create a 2D scatter plot from PCoA results.

    Parameters
    ----------
    pcoa_results : str or qiime2.Artifact
        Artifact file or object corresponding to PCoAResults or
        PCoAResults % Properties('biplot').
    metadata : str or qiime2.Metadata, optional
        Metadata file or object.
    hue : str, optional
        Grouping variable that will produce points with different colors.
    size : str, optional
        Grouping variable that will produce points with different sizes.
    style : str, optional
        Grouping variable that will produce points with different markers.
    s : float, default: 80.0
        Marker size.
    alpha : float, optional
        Proportional opacity of the points.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    hue_order : list, optional
        Specify the order of categorical levels of the 'hue' semantic.
    style_order : list, optional
        Specify the order of categorical levels of the 'style' semantic.
    legend_type : str, default: 'brief'
        Legend type as in seaborn.scatterplot ('brief' or 'full').
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    See Also
    --------
    ordinate
    beta_3d_plot
    beta_scree_plot
    beta_parallel_plot
    addbiplot

    Notes
    -----
    Example usage of the q2-diversity plugin:
        CLI -> qiime diversity pcoa [OPTIONS]
        API -> from qiime2.plugins.diversity.methods import pcoa
```

Below is a simple example.

```
qza_file = 'data/moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza'

dokdo.beta_2d_plot(qza_file)

plt.tight_layout()
plt.savefig('images/Dokdo-API/beta_2d_plot-1C.png')
```

[[images/Dokdo-API/beta_2d_plot-1C.png]]

We can color the datapoints with `hue`. We can also change the style of datapoints with `style`. If the variable of interest is numeric, we can use `size` to control the size of datapoints. Finally, we can combine all those groupings.

```
metadata_file = 'data/moving-pictures-tutorial/sample-metadata.tsv'

fig, [[ax1, ax2], [ax3, ax4]] = plt.subplots(2, 2, figsize=(8, 8))

artist_kwargs1 = dict(show_legend=True, title="hue='body-site'")
artist_kwargs2 = dict(show_legend=True, title="style='subject'")
artist_kwargs3 = dict(show_legend=True, title="size='days-since-experiment-start'")
artist_kwargs4 = dict(title="Combined groupings")

dokdo.beta_2d_plot(qza_file, metadata_file, ax=ax1, hue='body-site', artist_kwargs=artist_kwargs1)
dokdo.beta_2d_plot(qza_file, metadata_file, ax=ax2, style='subject', artist_kwargs=artist_kwargs2)
dokdo.beta_2d_plot(qza_file, metadata_file, ax=ax3, size='days-since-experiment-start', artist_kwargs=artist_kwargs3)
dokdo.beta_2d_plot(qza_file, metadata_file, ax=ax4, hue='body-site', style='subject', size='days-since-experiment-start', artist_kwargs=artist_kwargs4)

plt.tight_layout()
plt.savefig('images/Dokdo-API/beta_2d_plot-2C.png')
```

[[images/Dokdo-API/beta_2d_plot-2C.png]]










## beta_3d_plot <a name="beta_3d_plot"></a>

```
Help on function beta_3d_plot in module dokdo.api.beta_3d_plot:

beta_3d_plot(pcoa_results, metadata=None, hue=None, azim=-60, elev=30, s=80, ax=None, figsize=None, hue_order=None, artist_kwargs=None)
    Create a 3D scatter plot from PCoA results.

    Parameters
    ----------
    pcoa_results : str or qiime2.Artifact
        Artifact file or object corresponding to PCoAResults or
        PCoAResults % Properties('biplot').
    metadata : str or qiime2.Metadata, optional
        Metadata file or object.
    hue : str, optional
        Grouping variable that will produce points with different colors.
    azim : int, default: -60
        Elevation viewing angle.
    elev : int, default: 30
        Azimuthal viewing angle.
    s : float, default: 80.0
        Marker size.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    hue_order : list, optional
        Specify the order of categorical levels of the 'hue' semantic.
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    See Also
    --------
    ordinate
    beta_2d_plot
    beta_scree_plot
    beta_parallel_plot
    addbiplot

    Notes
    -----
    Example usage of the q2-diversity plugin:
        CLI -> qiime diversity pcoa [OPTIONS]
        API -> from qiime2.plugins.diversity.methods import pcoa
```

Below is a simple example.

```
qza_file = 'data/moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza'
metadata_file = 'data/moving-pictures-tutorial/sample-metadata.tsv'

dokdo.beta_3d_plot(qza_file,
                   metadata_file,
                   'body-site',
                   figsize=(6, 6),
                   artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/beta_3d_plot-1-20210203.png')
```

[[images/Dokdo-API/beta_3d_plot-1-20210203.png]]

We can control the camera angle with `elev` and `azim`.

```
fig = plt.figure(figsize=(12, 6))

ax1 = fig.add_subplot(1, 2, 1, projection='3d')
ax2 = fig.add_subplot(1, 2, 2, projection='3d')

dokdo.beta_3d_plot(qza_file, metadata_file, ax=ax1, hue='body-site', elev=15)
dokdo.beta_3d_plot(qza_file, metadata_file, ax=ax2, hue='body-site', azim=70)

plt.tight_layout()
plt.savefig('images/Dokdo-API/beta_3d_plot-2-20210203.png')
```

[[images/Dokdo-API/beta_3d_plot-2-20210203.png]]










## beta_scree_plot <a name="beta_scree_plot"></a>

```
Help on function beta_scree_plot in module dokdo.api.beta_scree_plot:

beta_scree_plot(pcoa_results, count=5, ax=None, figsize=None, color='blue', artist_kwargs=None)
    Create a scree plot from PCoA results.

    Parameters
    ----------
    pcoa_results : str or qiime2.Artifact
        Artifact file or object corresponding to PCoAResults.
    count : int, default: 5
        Number of principal components to be displayed.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    color : str, default: 'blue'
        Bar color.
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    See Also
    --------
    ordinate
    beta_2d_plot
    beta_3d_plot
    beta_parallel_plot

    Notes
    -----
    Example usage of the q2-diversity plugin:
        CLI -> qiime diversity pcoa [OPTIONS]
        API -> from qiime2.plugins.diversity.methods import pcoa
```

Below is a simple example.

```
qza_file = 'data/moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza'

dokdo.beta_scree_plot(qza_file)

plt.tight_layout()
plt.savefig('images/Dokdo-API/beta_scree_plot-1-20201217.png')
```

[[images/Dokdo-API/beta_scree_plot-1-20201217.png]]










## beta_parallel_plot <a name="beta_parallel_plot"></a>

```
Help on function beta_parallel_plot in module dokdo.api.beta_parallel_plot:

beta_parallel_plot(pcoa_results, hue=None, hue_order=None, metadata=None, count=5, ax=None, figsize=None, artist_kwargs=None)
    Create a parallel plot from PCoA results.

    Parameters
    ----------
    pcoa_results : str or qiime2.Artifact
        Artifact file or object corresponding to PCoAResults.
    hue : str, optional
        Grouping variable that will produce lines with different colors.
    hue_order : list, optional
        Specify the order of categorical levels of the 'hue' semantic.
    metadata : str or qiime2.Metadata, optional
        Metadata file or object. Required if 'hue' is used.
    count : int, default: 5
        Number of principal components to be displayed.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    See Also
    --------
    ordinate
    beta_2d_plot
    beta_3d_plot
    beta_scree_plot

    Notes
    -----
    Example usage of the q2-diversity plugin:
        CLI -> qiime diversity pcoa [OPTIONS]
        API -> from qiime2.plugins.diversity.methods import pcoa
```

Below is a simple example.

```
qza_file = 'data/moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza'

dokdo.beta_parallel_plot(qza_file)

plt.tight_layout()
plt.savefig('images/Dokdo-API/beta_parallel_plot-1-20210202.png')
```

[[images/Dokdo-API/beta_parallel_plot-1-20210202.png]]

We can group the lines by body-site.

```
metadata_file = 'data/moving-pictures-tutorial/sample-metadata.tsv'

dokdo.beta_parallel_plot(qza_file, metadata=metadata_file, hue='body-site', artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/beta_parallel_plot-2-20210202.png')
```

[[images/Dokdo-API/beta_parallel_plot-2-20210202.png]]










## distance_matrix_plot <a name="distance_matrix_plot"></a>

```
Help on function distance_matrix_plot in module dokdo.api.distance_matrix_plot:

distance_matrix_plot(distance_matrix, bins=100, pairs=None, ax=None, figsize=None, density=False, artist_kwargs=None)
    Create a histogram from a distance matrix.

    Parameters
    ----------
    distance_matrix : str or qiime2.Artifact
        Artifact file or object with the semantic type
        `DistanceMatrix`.
    bins : int, optional
        Number of bins to be displayed.
    pairs : list, optional
        List of sample pairs to be shown in red vertical lines.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    density : bool, default: False
        If True, draw and return a probability density.
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.
```

Below is a simple example.

```
qza_file = 'data/moving-pictures-tutorial/unweighted_unifrac_distance_matrix.qza'

dokdo.distance_matrix_plot(qza_file)

plt.tight_layout()
plt.savefig('images/Dokdo-API/distance_matrix_plot-1-20210405.png')
```

[[images/Dokdo-API/distance_matrix_plot-1-20210405.png]]

We can indicate the distance between any two samples on top of the histogram using `pairs`.

```
dokdo.distance_matrix_plot(qza_file, pairs=[['L1S8', 'L1S57'], ['L2S175', 'L2S204']])

plt.tight_layout()
plt.savefig('images/Dokdo-API/distance_matrix_plot-2-20210405.png')
```

[[images/Dokdo-API/distance_matrix_plot-2-20210405.png]]

Finally, we can show a density histogram.

```
dokdo.distance_matrix_plot(qza_file, density=True)

plt.tight_layout()
plt.savefig('images/Dokdo-API/distance_matrix_plot-3-20210405.png')
```

[[images/Dokdo-API/distance_matrix_plot-3-20210405.png]]










## taxa_abundance_bar_plot <a name="taxa_abundance_bar_plot"></a>

```
Help on function taxa_abundance_bar_plot in module dokdo.api.taxa_abundance_bar_plot:

taxa_abundance_bar_plot(taxa, metadata=None, level=1, by=None, ax=None, figsize=None, width=0.8, count=0, exclude_samples=None, include_samples=None, exclude_taxa=None, sort_by_names=False, colors=None, label_columns=None, orders=None, sample_names=None, csv_file=None, taxa_names=None, sort_by_mean1=True, sort_by_mean2=True, sort_by_mean3=True, show_others=True, cmap_name='Accent', legend_short=False, artist_kwargs=None)
    Create a taxa abundance plot.

    Although the input visualization file should contain medatadata already,
    you can replace it with new metadata by using the 'metadata' option.

    Parameters
    ----------
    taxa : str or qiime2.Visualization
        Visualization file or object from the q2-taxa plugin.
    metadata : str or qiime2.Metadata, optional
        Metadata file or object.
    level : int, default: 1
        Taxonomic level at which the features should be collapsed.
    by : list, optional
        Column name(s) to be used for sorting the samples. Using 'sample-id'
        will sort the samples by their name, in addition to other column
        name(s) that may have been provided. If multiple items are provided,
        sorting will occur by the order of the items.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    width : float, default: 0.8
        The width of the bars.
    count : int, default: 0
        The number of taxa to display. When 0, display all.
    exclude_samples : dict, optional
        Filtering logic used for sample exclusion.
        Format: {'col': ['item', ...], ...}.
    include_samples : dict, optional
        Filtering logic used for sample inclusion.
        Format: {'col': ['item', ...], ...}.
    exclude_taxa : list, optional
        The taxa names to be excluded when matched. Case insenstivie.
    sort_by_names : bool, default: False
        If true, sort the columns (i.e. species) to be displayed by name.
    colors : list, optional
        The bar colors.
    label_columns : list, optional
        The column names to be used as the x-axis labels.
    orders : dict, optional
        Dictionary of {column1: [element1, element2, ...], column2:
        [element1, element2...], ...} to indicate the order of items. Used to
        sort the sampels by the user-specified order instead of ordering
        numerically or alphabetically.
    sample_names : list, optional
        List of sample IDs to be included.
    csv_file : str, optional
        Path of the .csv file to output the dataframe to.
    taxa_names : list, optional
        List of taxa names to be displayed.
    sort_by_mean1 : bool, default: True
        Sort taxa by their mean relative abundance before sample filtration.
    sort_by_mean2 : bool, default: True
        Sort taxa by their mean relative abundance after sample filtration by
        'include_samples' or 'exclude_samples'.
    sort_by_mean3 : bool, default: True
        Sort taxa by their mean relative abundance after sample filtration by
        'sample_names'.
    show_others : bool, default: True
        Include the 'Others' category.
    cmap_name : str, default: 'Accent'
        Name of the colormap passed to `matplotlib.cm.get_cmap()`.
    legend_short : bool, default: False
        If true, only display the smallest taxa rank in the legend.
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    See Also
    --------
    taxa_abundance_box_plot

    Notes
    -----
    Example usage of the q2-taxa plugin:
        CLI -> qiime taxa barplot [OPTIONS]
        API -> from qiime2.plugins.taxa.visualizers import barplot
```

Below is a simple example showing taxonomic abundance at the kingdom level (i.e. `level=1`), which is the default taxonomic rank.

```
qzv_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'

dokdo.taxa_abundance_bar_plot(qzv_file,
                              figsize=(10, 7),
                              artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-1-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_bar_plot-1-20210405.png]]

We can change the taxonomic rank from kingdom to genus by setting `level=6`. Note that I removed `show_legend=True` because otherwise there will be too many taxa to display on the legend. Note also that the colors are recycled in each bar.

```
dokdo.taxa_abundance_bar_plot(qzv_file,
                              figsize=(10, 7),
                              level=6)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-2-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_bar_plot-2-20210405.png]]

We can only show the top seven most abundant genera plus 'Others' with `count=8`.

```
dokdo.taxa_abundance_bar_plot(qzv_file,
                              figsize=(10, 7),
                              level=6,
                              count=8,
                              legend_short=True,
                              artist_kwargs=dict(show_legend=True,
                                                 legend_loc='upper left'))

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-3-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_bar_plot-3-20210405.png]]

We can plot the figure and the legend separately.

```
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(12, 7), gridspec_kw={'width_ratios': [9, 1]})

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax1,
                              level=6,
                              count=8)

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax2,
                              level=6,
                              count=8,
                              legend_short=True,
                              artist_kwargs=dict(legend_only=True,
                                                 legend_loc='upper left'))

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-4-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_bar_plot-4-20210405.png]]

We can use a different color map to display more unique genera (e.g. 20).

```
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(12, 7), gridspec_kw={'width_ratios': [9, 1]})

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax1,
                              level=6,
                              count=20,
                              cmap_name='tab20')

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax2,
                              level=6,
                              count=20,
                              cmap_name='tab20',
                              legend_short=True,
                              artist_kwargs=dict(legend_only=True,
                                                 legend_loc='upper left'))

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-5-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_bar_plot-5-20210405.png]]

We can sort the samples by the body-site column in metadata with `by=['body-site']`. To check whether the sorting worked properly, we can change the x-axis tick labels to include each sample's body-site with `label_columns`.

```
dokdo.taxa_abundance_bar_plot(qzv_file,
                              by=['body-site'],
                              label_columns=['body-site', 'sample-id'],
                              figsize=(10, 7),
                              level=6,
                              count=8,
                              legend_short=True,
                              artist_kwargs=dict(show_legend=True,
                                                 legend_loc='upper left'))

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-6-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_bar_plot-6-20210405.png]]

If you want to sort the samples in a certain order instead of ordering numerically or alphabetically, use the `orders` option.

```
dokdo.taxa_abundance_bar_plot(qzv_file,
                              by=['body-site'],
                              label_columns=['body-site', 'sample-id'],
                              figsize=(10, 7),
                              level=6,
                              count=8,
                              orders={'body-site': ['left palm', 'tongue', 'gut', 'right palm']},
                              legend_short=True,
                              artist_kwargs=dict(show_legend=True,
                                                 legend_loc='upper left'))

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-7-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_bar_plot-7-20210405.png]]

We can only display the 'gut' and 'tongue' samples with `include_samples`.

```
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(9, 7), gridspec_kw={'width_ratios': [9, 1]})

kwargs = dict(include_samples={'body-site': ['gut', 'tongue']},
                by=['body-site'],
                label_columns=['body-site', 'sample-id'],
                level=6,
                count=8)

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax1,
                              **kwargs)

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax2,
                              **kwargs,
                              legend_short=True,
                              artist_kwargs=dict(legend_only=True,
                                                 legend_loc='upper left'))

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-8-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_bar_plot-8-20210405.png]]

We can make multiple bar charts grouped by body-site. When making a grouped bar chart, it's important to include `sort_by_mean2=False` in order to have the same bar colors for the same taxa across different groups.

```
fig, [ax1, ax2, ax3, ax4, ax5] = plt.subplots(1, 5, figsize=(16, 7), gridspec_kw={'width_ratios': [2, 2, 2, 2, 1]})

kwargs = dict(level=6, count=8, sort_by_mean2=False)

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax1,
                              include_samples={'body-site': ['gut']},
                              **kwargs,
                              artist_kwargs=dict(title='gut'))

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax2,
                              include_samples={'body-site': ['left palm']},
                              **kwargs,
                              artist_kwargs=dict(title='left palm',
                                                 hide_ylabel=True,
                                                 hide_yticks=True))

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax3,
                              include_samples={'body-site': ['right palm']},
                              **kwargs,
                              artist_kwargs=dict(title='right palm',
                                                 hide_ylabel=True,
                                                 hide_yticks=True))

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax4,
                              include_samples={'body-site': ['tongue']},
                              **kwargs,
                              artist_kwargs=dict(title='tongue',
                                                 hide_ylabel=True,
                                                 hide_yticks=True))

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax5,
                              **kwargs,
                              legend_short=True,
                              artist_kwargs=dict(legend_only=True,
                                                 legend_loc='upper left'))

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-9-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_bar_plot-9-20210405.png]]

We can select specific samples with `sample_names`. We can also manually set the x-axis tick labels with `xticklabels`. Finally, you can pick specific colors for the bars.

```
fig, [ax1, ax2, ax3] = plt.subplots(1, 3, figsize=(10, 5))

kwargs = dict(level=6, count=3, legend_short=True, sample_names=['L2S382', 'L4S112'])

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax1,
                              **kwargs,
                              artist_kwargs=dict(show_legend=True,
                                                 legend_loc='upper right',
                                                 title="sample_names=['L2S382', 'L4S112']"))

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax2,
                              **kwargs,
                              artist_kwargs=dict(show_legend=True,
                                                 legend_loc='upper right',
                                                 title="xticklabels=['A', 'B']",
                                                 xticklabels=['A', 'B']))

dokdo.taxa_abundance_bar_plot(qzv_file,
                              ax=ax3,
                              colors=['tab:blue', 'tab:orange', 'tab:gray'],
                              **kwargs,
                              artist_kwargs=dict(show_legend=True,
                                                 legend_loc='upper right',
                                                 title="colors=['tab:blue', 'tab:orange', 'tab:gray']"))

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-10-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_bar_plot-10-20210405.png]]










## taxa_abundance_box_plot <a name="taxa_abundance_box_plot"></a>

```
Help on function taxa_abundance_box_plot in module dokdo.api.taxa_abundance_box_plot:

taxa_abundance_box_plot(taxa, metadata=None, hue=None, hue_order=None, add_datapoints=False, level=1, by=None, ax=None, figsize=None, count=0, exclude_samples=None, include_samples=None, exclude_taxa=None, sort_by_names=False, sample_names=None, csv_file=None, size=5, pseudocount=False, taxa_names=None, brief_xlabels=False, show_means=False, meanprops=None, show_others=True, sort_by_mean=True, jitter=1, alpha=None, artist_kwargs=None)
    Create a taxa abundance box plot.

    Parameters
    ----------
    taxa : str or qiime2.Visualization
        Visualization file or object from the q2-taxa plugin.
    metadata : str or qiime2.Metadata, optional
        Metadata file or object.
    hue : str, optional
        Grouping variable that will produce boxes with different colors.
    hue_order : list, optional
        Specify the order of categorical levels of the 'hue' semantic.
    add_datapoints : bool, default: False
        Show datapoints on top of the boxes.
    level : int, default: 1
        Taxonomic level at which the features should be collapsed.
    by : list, optional
        Column name(s) to be used for sorting the samples. Using 'sample-id'
        will sort the samples by their name, in addition to other column
        name(s) that may have been provided. If multiple items are provided,
        sorting will occur by the order of the items.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    count : int, default: 0
        The number of taxa to display. When 0, display all.
    exclude_samples : dict, optional
        Filtering logic used for sample exclusion.
        Format: {'col': ['item', ...], ...}.
    include_samples : dict, optional
        Filtering logic used for sample inclusion.
        Format: {'col': ['item', ...], ...}.
    exclude_taxa : list, optional
        The taxa names to be excluded when matched. Case insenstivie.
    sort_by_names : bool, default: False
        If true, sort the columns (i.e. species) to be displayed by name.
    sample_names : list, optional
        List of sample IDs to be included.
    csv_file : str, optional
        Path of the .csv file to output the dataframe to.
    size : float, default: 5.0
        Radius of the markers, in points.
    pseudocount : bool, default: False
        Add pseudocount to remove zeros.
    taxa_names : list, optional
        List of taxa names to be displayed.
    brief_xlabels : bool, default: False
        If true, only display the smallest taxa rank in the x-axis labels.
    show_means : bool, default: False
        Add means to the boxes.
    meanprops : dict, optional
        The meanprops argument as in matplotlib.pyplot.boxplot.
    show_others : bool, default: True
        Include the 'Others' category.
    sort_by_mean : bool, default: True
        Sort taxa by their mean relative abundance after sample filtration.
    jitter : float, default: 1
        Amount of jitter (only along the categorical axis) to apply.
    alpha : float, optional
        Proportional opacity of the points.
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    See Also
    --------
    taxa_abundance_bar_plot
    addpairs

    Notes
    -----
    Example usage of the q2-taxa plugin:
        CLI -> qiime taxa barplot [OPTIONS]
        API -> from qiime2.plugins.taxa.visualizers import barplot
```

Below is a simple example showing taxonomic abundance at the phylum level (i.e. `level=2`).

```
qzv_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'

dokdo.taxa_abundance_box_plot(qzv_file, level=2)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_box_plot-1-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_box_plot-1-20210405.png]]

We can control how many taxa to display with `count`. Also, we can make the x-axis tick labels pretty with `brief_xlabels`. We can manually set the x-axis tick labels with `xticklabels`. Lastly, we can select specific taxa to display with `taxa_names`.

```
fig, [[ax1, ax2], [ax3, ax4]] = plt.subplots(2, 2, figsize=(10, 10))

kwargs = {'level' : 2}

artist_kwargs1 = dict(title='count=4')
artist_kwargs2 = dict(title='brief_xlabels=True')
artist_kwargs3 = dict(xticklabels=['A', 'B', 'C', 'D'], title="xticklabels=['A', 'B', 'C', 'D']")
artist_kwargs4 = dict(title="taxa_names=[...]")

dokdo.taxa_abundance_box_plot(qzv_file, ax=ax1, count=4, artist_kwargs=artist_kwargs1, **kwargs)
dokdo.taxa_abundance_box_plot(qzv_file, ax=ax2, count=4, brief_xlabels=True, artist_kwargs=artist_kwargs2, **kwargs)
dokdo.taxa_abundance_box_plot(qzv_file, ax=ax3, count=4, artist_kwargs=artist_kwargs3, **kwargs)
dokdo.taxa_abundance_box_plot(qzv_file, ax=ax4, taxa_names=['k__Bacteria;p__Firmicutes', 'k__Bacteria;p__Proteobacteria'], artist_kwargs=artist_kwargs4, **kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_box_plot-2-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_box_plot-2-20210405.png]]

We can group the boxes by a metadata column with `hue`. For this plot, we will draw the y-axis in log scale with `ylog`. To do this, we actually need to adjust the y-axis limits with `ymin` and `ymax`, and also add a pseudocount of 1 to remove 0s with `pseudocount` (because 0s cannot be shown in log scale). We will also add data points with `add_datapoints=True`.

```
artist_kwargs = dict(ylog=True, ymin=0.05, ymax=200, show_legend=True)

dokdo.taxa_abundance_box_plot(qzv_file,
                              level=2,
                              figsize=(10, 7),
                              hue='body-site',
                              size=3,
                              count=4,
                              pseudocount=True,
                              add_datapoints=True,
                              artist_kwargs=artist_kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_box_plot-3-20210405.png')
```

[[images/Dokdo-API/taxa_abundance_box_plot-3-20210405.png]]










## ancom_volcano_plot <a name="ancom_volcano_plot"></a>

```
Help on function ancom_volcano_plot in module dokdo.api.ancom_volcano_plot:

ancom_volcano_plot(ancom, ax=None, figsize=None, s=80, artist_kwargs=None)
    Create an ANCOM volcano plot.

    Parameters
    ----------
    ancom : str
        Visualization file or object from the q2-composition plugin.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    s : float, default: 80.0
        Marker size.
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    Notes
    -----
    Example usage of the q2-composition plugin:
        CLI -> qiime composition ancom [OPTIONS]
        API -> from qiime2.plugins.composition.visualizers import ancom
```

Below is a simple example.

```
dokdo.ancom_volcano_plot('data/moving-pictures-tutorial/ancom-subject.qzv', figsize=(8, 5))

plt.tight_layout()
plt.savefig('images/Dokdo-API/ancom_volcano_plot-1C.png')
```

[[images/Dokdo-API/ancom_volcano_plot-1C.png]]










# Other Plotting Methods <a name="Other-Plotting-Methods"></a>

## addsig <a name="addsig"></a>

```
Help on function addsig in module dokdo.api.addsig:

addsig(x1, x2, y, t='', h=1.0, lw=1.0, lc='black', tc='black', ax=None, figsize=None, fontsize=None)
    Add signifiance annotation between two groups in a box plot.

    Parameters
    ----------
    x1 : float
        Position of the first box.
    x2 : float
        Position of the second box.
    y : float
        Bottom position of the drawing.
    t : str, default: ''
        Text.
    h : float, default: 1.0
        Height of the drawing.
    lw : float, default: 1.0
        Line width.
    lc : str, default: 'black'
        Line color.
    tc : str, default: 'black'
        Text color.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    fontsize : float, optional
        Sets the fontsize.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.
```

Below is a simple example.

```
vector_file = 'data/moving-pictures-tutorial/faith_pd_vector.qza'
metadata_file = 'data/moving-pictures-tutorial/sample-metadata.tsv'

ax = dokdo.alpha_diversity_plot(vector_file,
                                metadata_file,
                                'body-site',
                                figsize=(8, 5),
                                artist_kwargs=dict(ymin=0, ymax=30))

dokdo.addsig(0, 1, 20, t='***', ax=ax)
dokdo.addsig(1, 2, 26, t='ns', ax=ax)

plt.tight_layout()
plt.savefig('images/Dokdo-API/addsig-1-20210203.png')
```

[[images/Dokdo-API/addsig-1-20210203.png]]










## addpairs <a name="addpairs"></a>

```
Help on function addpairs in module dokdo.api.addpairs:

addpairs(taxon, csv_file, subject, category, groups, ax=None, figsize=None, width=0.8, **kwargs)
    Add paired lines in a plot created by `dokdo.taxa_abundance_box_plot`.

    Parameters
    ----------
    taxon : str
        Target taxon name.
    csv_file : str
        Path to the .csv file from the `taxa_abundance_box_plot` method.
    subject : str
        Column name to indicate pair information.
    category : str
        Column name to be studied.
    groups : list
        Groups in the category column.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    width : float, default: 0.8
        Width of all the elements for one level of the grouping variable.
    kwargs : other keyword arguments
        All other keyword arguments are passed to `seaborn.lineplot`.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    See Also
    --------
    taxa_abundance_box_plot
```

Below is a simple example where we pretend we only have the samples shown below and they are from a single subject. We are interested in comparing the relative abundance of the phylum *Preteobacteria* between the left palm and right palm. We also want to perofrm the comparison in the context of `days-since-experiment-start` (i.e. paired comparison).

```
from qiime2 import Metadata

metadata = Metadata.load('data/moving-pictures-tutorial/sample-metadata.tsv')
sample_names = ['L2S240', 'L3S242', 'L2S155', 'L4S63', 'L2S175', 'L3S313', 'L2S204', 'L4S112', 'L2S222', 'L4S137']
metadata = metadata.filter_ids(sample_names)
mf = dokdo.get_mf(metadata)
mf = mf[['body-site', 'days-since-experiment-start']]
mf.sort_values(['days-since-experiment-start', 'body-site'])
```

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>body-site</th>
      <th>days-since-experiment-start</th>
    </tr>
    <tr>
      <th>sample-id</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>L2S240</th>
      <td>left palm</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>L3S242</th>
      <td>right palm</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>L2S155</th>
      <td>left palm</td>
      <td>84.0</td>
    </tr>
    <tr>
      <th>L4S63</th>
      <td>right palm</td>
      <td>84.0</td>
    </tr>
    <tr>
      <th>L2S175</th>
      <td>left palm</td>
      <td>112.0</td>
    </tr>
    <tr>
      <th>L3S313</th>
      <td>right palm</td>
      <td>112.0</td>
    </tr>
    <tr>
      <th>L2S204</th>
      <td>left palm</td>
      <td>140.0</td>
    </tr>
    <tr>
      <th>L4S112</th>
      <td>right palm</td>
      <td>140.0</td>
    </tr>
    <tr>
      <th>L2S222</th>
      <td>left palm</td>
      <td>168.0</td>
    </tr>
    <tr>
      <th>L4S137</th>
      <td>right palm</td>
      <td>168.0</td>
    </tr>
  </tbody>
</table>
</div>

```
qzv_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'


ax = dokdo.taxa_abundance_box_plot(qzv_file,
                                   level=2,
                                   hue='body-site',
                                   taxa_names=['k__Bacteria;p__Proteobacteria'],
                                   show_others=False,
                                   figsize=(6, 6),
                                   sample_names=sample_names,
                                   include_samples={'body-site': ['left palm', 'right palm']},
                                   csv_file='output/Dokdo-API/addpairs.csv',
                                   artist_kwargs=dict(show_legend=True, ymax=70))

plt.tight_layout()
dokdo.addpairs('k__Bacteria;p__Proteobacteria', 'output/Dokdo-API/addpairs.csv', 'days-since-experiment-start', 'body-site', ['left palm', 'right palm'], ax=ax)
p_value = dokdo.wilcoxon('k__Bacteria;p__Proteobacteria', 'output/Dokdo-API/addpairs.csv', 'days-since-experiment-start', 'body-site', 'left palm', 'right palm')
dokdo.addsig(-0.2, 0.2, 65, t=f'p-value = {p_value}', ax=ax)
plt.savefig('images/Dokdo-API/addpairs-1-20210308.png')
```

[[images/Dokdo-API/addpairs-1-20210308.png]]

Note that the method suppors more than two groups.

```
from qiime2 import Metadata

metadata = Metadata.load('data/moving-pictures-tutorial/sample-metadata.tsv')
mf = dokdo.get_mf(metadata)
mf = mf[mf['subject'] == 'subject-1']
mf = mf[['body-site', 'days-since-experiment-start']]
mf = mf.drop_duplicates()

qzv_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'

ax = dokdo.taxa_abundance_box_plot(qzv_file,
                                   metadata=Metadata(mf),
                                   level=2,
                                   hue='body-site',
                                   taxa_names=['k__Bacteria;p__Proteobacteria'],
                                   show_others=False,
                                   figsize=(6, 6),
                                   add_datapoints=True,
                                   csv_file='output/Dokdo-API/addpairs.csv',
                                   artist_kwargs=dict(show_legend=True, ymax=70))

dokdo.addpairs('k__Bacteria;p__Proteobacteria', 'output/Dokdo-API/addpairs.csv', 'days-since-experiment-start', 'body-site', ['gut', 'left palm', 'right palm', 'tongue'], ax=ax)
plt.savefig('images/Dokdo-API/addpairs-2-20210308.png')
```

[[images/Dokdo-API/addpairs-2-20210308.png]]










## addbiplot <a name="addbiplot"></a>

```
Help on function addbiplot in module dokdo.api.addbiplot:

addbiplot(pcoa_results, taxonomy=None, dim=2, scale=1.0, count=5, fontsize=None, name_type='feature', level=None, ax=None, figsize=None)
    Adds arrows (i.e. features) to a PCoA scatter plot.

    This method can handle both 2D and 3D plots.

    Parameters
    ----------
    pcoa_results : str or qiime2.Artifact
        Artifact file or object corresponding to
        PCoAResults % Properties('biplot').
    taxonomy : str or qiime2.Artifact
        Artifact file or object corresponding to FeatureData[Taxonomy].
        Required if `name_type='taxon'` or `name_type='confidence'.
    dim : [2, 3], default: 2
        Dimension of the input scatter plot.
    scale : float, default: 1.0
        Scale for arrow length.
    count : int, default: 5
        Number of important features to be displayed.
    fontsize : float or str, optional
        Sets font size.
    name_type : ['feature', 'taxon', 'confidence'], default: 'feature'
        Determines the type of names displayed. Using 'taxon' and 'confidence'
        requires taxonomy.
    level : int, optional
        Taxonomic rank to be displayed. Only use with `name_type='taxon'`.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    See Also
    --------
    ordinate
    beta_2d_plot
    beta_3d_plot
```

Below is a simple example.

```
table_file = 'data/moving-pictures-tutorial/table.qza'
metadata_file = 'data/moving-pictures-tutorial/sample-metadata.tsv'

pcoa_results = dokdo.ordinate(table_file, sampling_depth=0, biplot=True, number_of_dimensions=10)

ax = dokdo.beta_2d_plot(pcoa_results, hue='body-site', metadata=metadata_file, figsize=(8, 8), artist_kwargs=dict(show_legend=True))

dokdo.addbiplot(pcoa_results, ax=ax, count=3)

plt.tight_layout()
plt.savefig('images/Dokdo-API/addbiplot-1-20210203.png')
```

[[images/Dokdo-API/addbiplot-1-20210203.png]]

We can also draw a 3D biplot.

```
ax = dokdo.beta_3d_plot(pcoa_results, hue='body-site', metadata=metadata_file, figsize=(8, 8), artist_kwargs=dict(show_legend=True))

dokdo.addbiplot(pcoa_results, ax=ax, count=3, dim=3)

plt.tight_layout()
plt.savefig('images/Dokdo-API/addbiplot-2-20210203.png')
```

[[images/Dokdo-API/addbiplot-2-20210203.png]]

Finally, we can display taxonomic classification instead of feature ID.

```
taxonomy_file = 'data/moving-pictures-tutorial/taxonomy.qza'

ax = dokdo.beta_3d_plot(pcoa_results, hue='body-site', metadata=metadata_file, figsize=(8, 8), artist_kwargs=dict(show_legend=True))

dokdo.addbiplot(pcoa_results, ax=ax, count=3, dim=3, taxonomy=taxonomy_file, name_type='taxon', level=6)

plt.tight_layout()
plt.savefig('images/Dokdo-API/addbiplot-3-20210203.png')
```

[[images/Dokdo-API/addbiplot-3-20210203.png]]










## barplot <a name="barplot"></a>

```
Help on function barplot in module dokdo.api.barplot:

barplot(barplot_file, group, axis=0, figsize=(10, 10), level=1, count=0, items=None, by=None, label_columns=None, metadata=None, artist_kwargs=None, ylabel_fontsize=None, xaxis_repeated=False, cmap_name='Accent')
    Create a grouped abundance bar plot.

    Under the hood, this method essentially wraps the
    `taxa_abundance_bar_plot` method.

    Parameters
    ----------
    barplot_file : str or qiime2.Visualization
        Visualization file or object from the q2-taxa plugin.
    group : str
        Metadata column.
    axis : int, default : 0
        By default, charts will be stacked vertically. Use 1 for horizontal
        stacking.
    figsize : tuple, default: (10, 10)
        Width, height in inches. Format: (float, float).
    level : int, default: 1
        Taxonomic level at which the features should be collapsed.
    count : int, default: 0
        The number of taxa to display. When 0, display all.
    items : list, optional
        Specify the order of charts.
    by : list, optional
        Column name(s) to be used for sorting the samples. Using 'index' will
        sort the samples by their name, in addition to other column name(s)
        that may have been provided. If multiple items are provided, sorting
        will occur by the order of the items.
    label_columns : list, optional
        The column names to be used as the x-axis labels.
    metadata : str or qiime2.Metadata, optional
        Metadata file or object.
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.
    ylabel_fontsize : float or str, optional
        Sets the y-axis label font size.
    xaxis_repeated : bool, default: False
        If true, remove all x-axis tick labels except for the bottom subplot.
        Ignored if `axis=1`.
    cmap_name : str, default: 'Accent'
        Name of the colormap passed to `matplotlib.cm.get_cmap()`.

    See Also
    --------
    taxa_abundance_bar_plot
```

Below is a simple example.

```
barplot_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'

dokdo.barplot(barplot_file, 'body-site', axis=1, figsize=(10, 6), level=6, count=8)

plt.savefig('images/Dokdo-API/barplot-1-20201217.png')
```

[[images/Dokdo-API/barplot-1-20201217.png]]

We can draw the subplots vertically, which is particularly useful when the samples are matched.

```
dokdo.barplot(barplot_file, 'body-site', axis=0, figsize=(8, 10), level=6, count=8, xaxis_repeated=True)

plt.savefig('images/Dokdo-API/barplot-2-20201217.png')
```

[[images/Dokdo-API/barplot-2-20201217.png]]










## heatmap <a name="heatmap"></a>

```
Help on function heatmap in module dokdo.api.heatmap:

heatmap(table, metadata=None, hue1=None, hue_order1=None, hue1_cmap='tab10', hue1_loc='upper right', hue2=None, hue_order2=None, hue2_cmap='Pastel1', hue2_loc='upper left', normalize=None, method='average', metric='euclidean', figsize=(10, 10), row_cluster=True, col_cluster=True, **kwargs)
    Create a hierarchically clustered heatmap of a feature table.

    Internally, this method uses the `seaborn.clustermap()` method to
    create a heatmap.

    Parameters
    ----------
    table : str or qiime2.Artifact
        Artifact file or object corresponding to FeatureTable[Frequency].
    metadata : str or qiime2.Metadata, optional
        Metadata file or object.
    hue1 : str, optional
        First grouping variable that will produce labels with different
        colors.
    hue_order1 : list, optional
        Specify the order of categorical levels of the 'hue1' semantic.
    hue1_cmap : str, default: 'tab10'
        Name of the colormap passed to `matplotlib.cm.get_cmap()` for `hue1`.
    hue1_loc : str, default: 'upper right'
        Location of the legend for `hue1`.
    hue2 : str, optional
        Second grouping variable that will produce labels with different
        colors.
    hue_order2 : list, optional
        Specify the order of categorical levels of the 'hue2' semantic.
    hue2_cmap : str, default: 'Pastel1'
        Name of the colormap passed to `matplotlib.cm.get_cmap()` for `hue2`.
    hue2_loc : str, default: 'upper left'
        Location of the legend for `hue2`.
    normalize : str, optional
        Normalize the feature table by adding a psuedocount of 1 and then
        taking the log10 of the table or performing centre log ratio
        transformation. Choices: {'log10', 'clr'}.
    method : str, default: 'average'
        Linkage method to use for calculating clusters. See
        `scipy.cluster.hierarchy.linkage()` documentation for more
        information.
    metric : str, default: 'euclidean'
        Distance metric to use for the data. See
        `scipy.spatial.distance.pdist()` documentation for more options.
    figsize : tuple, default: (10, 10)
        Width, height in inches. Format: (float, float).
    row_cluster : bool, default: True
        If True, cluster the rows.
    col_cluster : bool, default: True
        If True, cluster the columns.
    kwargs : other keyword arguments
        All other keyword arguments are passed to `seaborn.clustermap()`.

    Returns
    -------
    seaborn.matrix.ClusterGrid
        A ClusterGrid instance.
```

Below is a simple example.

```
table_file = 'data/moving-pictures-tutorial/table.qza'

dokdo.heatmap(table_file, normalize='log10')

plt.savefig('images/Dokdo-API/heatmap-1-20210307.png')
```

[[images/Dokdo-API/heatmap-1-20210307.png]]

We can color the samples by `body-site`. For this example, we will use the centered log-ratio transformation.

```
metadata_file = 'data/moving-pictures-tutorial/sample-metadata.tsv'

dokdo.heatmap(table_file, normalize='clr', metadata=metadata_file, hue1='body-site')

plt.savefig('images/Dokdo-API/heatmap-2-20210307.png')
```

[[images/Dokdo-API/heatmap-2-20210307.png]]

We can add an additional grouping variable `subject`. Note that `xticklabels` and `yticklabels` are extra keyword arguments that are passed to the `seaborn.clustermap()` method.

```
metadata_file = 'data/moving-pictures-tutorial/sample-metadata.tsv'

dokdo.heatmap(table_file, normalize='clr', metadata=metadata_file, hue1='body-site',
              hue2='subject', xticklabels=False, yticklabels=False)

plt.savefig('images/Dokdo-API/heatmap-3-20210307.png', bbox_inches='tight')
```

[[images/Dokdo-API/heatmap-3-20210307.png]]










## regplot <a name="regplot"></a>

```
Help on function regplot in module dokdo.api.regplot:

regplot(taxon, csv_file, subject, category, group1, group2, label=None, ax=None, figsize=None, artist_kwargs=None)
    Plot relative abundance data and a linear regression model fit from
    paired samples for the given taxon.

    Parameters
    ----------
    taxon : str
        Target taxon name.
    csv_file : str
        Path to the .csv file from the `taxa_abundance_box_plot` method.
    subject : str
        Column name to indicate pair information.
    category : str
        Column name to be studied.
    group1 : str
        First group in the category column.
    group2 : str
        Second group in the category column.
    label : str
        Label to use in a legend.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    artist_kwargs : dict, optional
        Keyword arguments passed down to the _artist() method.

    Returns
    -------
    matplotlib.axes.Axes
        Axes object with the plot drawn onto it.

    See Also
    --------
    taxa_abundance_box_plot
```

Below is a simple example where we pretend we only have the samples shown below and they are from a single subject. We are interested in comparing the relative abundance of the phylum *Preteobacteria* between the left palm and right palm. We also want to perofrm the comparison in the context of `days-since-experiment-start` (i.e. paired comparison).

```
from qiime2 import Metadata

metadata = Metadata.load('data/moving-pictures-tutorial/sample-metadata.tsv')
sample_names = ['L2S240', 'L3S242', 'L2S155', 'L4S63', 'L2S175', 'L3S313', 'L2S204', 'L4S112', 'L2S222', 'L4S137']
metadata = metadata.filter_ids(sample_names)
mf = dokdo.get_mf(metadata)
mf = mf[['body-site', 'days-since-experiment-start']]
mf.sort_values(['days-since-experiment-start', 'body-site'])
```

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>body-site</th>
      <th>days-since-experiment-start</th>
    </tr>
    <tr>
      <th>sample-id</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>L2S240</th>
      <td>left palm</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>L3S242</th>
      <td>right palm</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>L2S155</th>
      <td>left palm</td>
      <td>84.0</td>
    </tr>
    <tr>
      <th>L4S63</th>
      <td>right palm</td>
      <td>84.0</td>
    </tr>
    <tr>
      <th>L2S175</th>
      <td>left palm</td>
      <td>112.0</td>
    </tr>
    <tr>
      <th>L3S313</th>
      <td>right palm</td>
      <td>112.0</td>
    </tr>
    <tr>
      <th>L2S204</th>
      <td>left palm</td>
      <td>140.0</td>
    </tr>
    <tr>
      <th>L4S112</th>
      <td>right palm</td>
      <td>140.0</td>
    </tr>
    <tr>
      <th>L2S222</th>
      <td>left palm</td>
      <td>168.0</td>
    </tr>
    <tr>
      <th>L4S137</th>
      <td>right palm</td>
      <td>168.0</td>
    </tr>
  </tbody>
</table>
</div>

Next, we will run the `taxa_abundance_box_plot()` method to create the input file for the `regplot()` method.

```
qzv_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'

dokdo.taxa_abundance_box_plot(qzv_file,
                              level=2,
                              hue='body-site',
                              taxa_names=['k__Bacteria;p__Proteobacteria'],
                              show_others=False,
                              figsize=(6, 6),
                              sample_names=sample_names,
                              add_datapoints=True,
                              include_samples={'body-site': ['left palm', 'right palm']},
                              csv_file='output/Dokdo-API/addpairs.csv',
                              artist_kwargs=dict(show_legend=True, ymax=70))

plt.tight_layout()
plt.savefig('images/Dokdo-API/regplot-1-20210308.png')
```

[[images/Dokdo-API/regplot-1-20210308.png]]

Finally, run the `regplot()` method.

```
dokdo.regplot('k__Bacteria;p__Proteobacteria',
              'output/Dokdo-API/addpairs.csv',
              'days-since-experiment-start',
              'body-site',
              'left palm',
              'right palm')

plt.tight_layout()
plt.savefig('images/Dokdo-API/regplot-2-20210308.png')
```

[[images/Dokdo-API/regplot-2-20210308.png]]
