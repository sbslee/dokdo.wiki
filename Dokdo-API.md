# Table of Contents

* [Introduction](#Introduction)
* [Setting Figure Properties](#Setting-Figure-Properties)
    * [Aesthetics](#Aesthetics)
    * [Title, Axis, Legend](#Title,-Axis,-Legend)
    * [Plotting Legend Separately](#Plotting-Legend-Separately)
* [General Methods](#General-Methods)
    * [get_mf](#get_mf)
    * [ordinate](#ordinate)
* [Main Plotting Methods](#Main-Plotting-Methods)
    * [read_quality_plot](#read_quality_plot)
    * [denoising_stats_plot](#denoising_stats_plot)
    * [alpha_rarefaction_plot](#alpha_rarefaction_plot)
    * [alpha_diversity_plot](#alpha_diversity_plot)
    * [beta_2d_plot](#beta_2d_plot)
    * [beta_3d_plot](#beta_3d_plot)
    * [distance_matrix_plot](#distance_matrix_plot)
    * [taxa_abundance_bar_plot](#taxa_abundance_bar_plot)
    * [taxa_abundance_box_plot](#taxa_abundance_box_plot)
    * [ancom_volcano_plot](#ancom_volcano_plot)
* [Other Plotting Methods](#Other-Plotting-Methods)
    * [beta_2d_plot_gallery](#beta_2d_plot_gallery)
    * [addsig](#addsig)










# Introduction <a name="Introduction"></a>

This page describes the Dokdo API, which is designed to be used with Jupyter Notebook in Python. Make sure your notebook is open within a conda environment with QIIME 2.

At the beginning of your notebook, enter the following:

```
import sys
sys.path.append('/path/to/dokdo')
import api
```

If you are planning to make plots with the Dokdo API, add:

```
import matplotlib.pyplot as plt
%matplotlib inline
```

You should have the `matplotlib` package already installed in your environment because it is included in QIIME 2. With the magic function `%matplotlib inline`, the output of plotting methods will be displayed inline within Jupyter Notebook.










# Setting Figure Properties <a name="Setting-Figure-Properties"></a>

At this point, you are ready to make some pretty plots. Below, I will provide some useful tips for setting various properties of a figure using the Dokdo API. I will use the `denoising_stats_plot` method as an example.

```
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         show_legend=True,
                         figsize=(10, 7))
```

[[images/Dokdo-API/Setting-Figure-Properties-1.png]]

## Aesthetics <a name="Aesthetics"></a>

To make your plots even more attractive, you can change the figure style.

```
import seaborn as sns

with sns.axes_style('darkgrid'):
    api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                             'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                             'transect-name',
                             show_legend=True,
                             figsize=(10, 7))
```

[[images/Dokdo-API/Setting-Figure-Properties-2.png]]

Similar to `matplotlib`, the `seaborn` package should have been already installed with QIIME 2. I heavily use `seaborn` in Dokdo for plotting, and personally plots look way better with extra styling.


If you are coming from the world of the R software, you may find the `ggplot` style more soothing for your eyes.

```
import matplotlib.pyplot as plt

with plt.style.context('ggplot'):
    api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                             'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                             'transect-name',
                             show_legend=True,
                             figsize=(10, 7))
```

[[images/Dokdo-API/Setting-Figure-Properties-3.png]]

Note that in both cases, the styling is set locally. If you are planning to make many plots and if you want to set the style for all of them (i.e. globally), use the following:

```
import seaborn as sns
sns.set()

# import matplotlib.pyplot as plt
# plt.style.use('ggplot')
```

Finally, if you want to turn off the styling at any point after setting it globally, use the following:

```
# import matplotlib
# matplotlib.rc_file_defaults()
```

## Title, Axis, Legend <a name="Title,-Axis,-Legend"></a>

For each main plotting method (e.g. `denoising_stats_plot`), in addition to the keyword arguments that are described in the method's docstring, you can also provide other keyword arguments that are accepted by the private method `_artist` as shown below. For example, the `show_legend` argument is set as `False` by default, which means if you want to include a figure legend, you should include `show_legend=show` in the method call. Note that different methods can have a different set of default keyword arguments (e.g. `xlabel` is different between `denoising_stats_plot` and `read_quality_plot`).

```
_artist(ax, title=None, xlabel=None, ylabel=None, zlabel=None, hide_xlabel=False, hide_ylabel=False, hide_zlabel=False, hide_xticks=False, hide_yticks=False, hide_zticks=False, hide_xticklabels=False, hide_yticklabels=False, hide_zticklabels=False, xticks=None, yticks=None, xticklabels=None, yticklabels=None, xrot=None, xha=None, xmin=None, xmax=None, ymin=None, ymax=None, xlog=False, ylog=False, show_legend=False, legend_loc='best', legend_ncol=1, legend_labels=None, legend_short=False, remove_duplicates=False, legend_only=False, **kwargs)
    This method controls various properties of a figure.
    
    Parameters
    ----------
    ax : matplotlib.axes.Axes
        Axes object to draw the plot onto.
    title : str, optional
        Sets the figure title.
    xlabel : str, optional
        Set the x-axis label.
    ylabel : str, optional
        Set the y-axis label.
    zlabel : str, optional
        Set the z-axis label.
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
    xticks : list, optional
        Positions of x-axis ticks.
    yticks : list, optional
        Positions of y-axis ticks.
    xticklabels : list, optional
        Tick labels for the x-axis.
    yticklabels : list, optional
        Tick labels for the y-axis.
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
    show_legend : bool, default: False
        Show the figure legend.
    legend_loc : str, default: 'best'
        Legend location specified as in matplotlib.pyplot.legend.
    legend_ncol : int, default: 1
        Number of columns that the legend has.
    legend_only : bool, default: False
        Clear the figure and display the legend only.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

As an example, you can 1) add a figure title with `title`, 2) draw the y-axis in log scale with `ylog`, 3) set y-axis limits with `ymin` and `ymax`, and 4) set the number of columns in the legend with `legend_ncol`.

```
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(10, 7),
                         title='FIGURE TITLE',
                         show_legend=True,
                         legend_ncol=2,
                         ylog=True,
                         ymin=0.5E1,
                         ymax=1.5E5)
```

[[images/Dokdo-API/Setting-Figure-Properties-4B.png]]

## Plotting Legend Separately <a name="Plotting-Legend-Separately"></a>

For some figures, you may want to plot the graph and the legend separately. For example, box charts created by the `taxa_abundance_bar_plot` method, by default, display the whole taxa names as shown below, which can be quite long and disrupting.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=7,
                            count=8,
                            figsize=(14, 5),
                            show_legend=True)
```

[[images/Dokdo-API/Setting-Figure-Properties-5.png]]

To address this, we can plot the graph and the legend separately with `legend_only=True`.

```
fig, [ax1, ax2] = plt.subplots(2, 1, figsize=(14, 10))

api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            ax=ax1,
                            level=7,
                            count=8)

api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            ax=ax2,
                            level=7,
                            count=8,
                            legend_only=True)
```

[[images/Dokdo-API/Setting-Figure-Properties-6.png]]

Here is another example using the `alpha_rarefaction_plot` method.

```
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(20, 7))

api.alpha_rarefaction_plot('moving-pictures-tutorial/alpha-rarefaction.qzv',
                           ax=ax1)

api.alpha_rarefaction_plot('moving-pictures-tutorial/alpha-rarefaction.qzv',
                           ax=ax2,
                           show_legend=True,
                           legend_only=True,
                           legend_loc='center left',
                           legend_ncol=2)
```

[[images/Dokdo-API/Setting-Figure-Properties-7.png]]

Note that for `taxa_abundance_bar_plot`, if you want to keep only one figure, we can simply shorten the taxa names with `legend_short=True`.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=7,
                            count=8,
                            figsize=(14, 5),
                            show_legend=True,
                            legend_short=True,
                            legend_loc='upper left')
```

[[images/Dokdo-API/Setting-Figure-Properties-8.png]]










# General Methods <a name="General-Methods"></a>

## get_mf <a name="get_mf"></a>

```
get_mf(metadata)
    This method automatically detects the type of input metadata and converts 
    it to DataFrame object.
    
    Parameters
    ----------
    metadata : str or qiime2.metadata.metadata.Metadata
        Metadata file or object.
    
    Returns
    -------
    pandas.DataFrame
        DataFrame object containing metadata.
```

This is a simple example.

```
mf = api.get_mf('moving-pictures-tutorial/sample-metadata.tsv')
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
ordinate(table, metadata=None, where=None, metric='jaccard', phylogeny=None)
    This method wraps multiple QIIME 2 methods to perform ordination and 
    returns Artifact object containing PCoA results.
    
    Under the hood, this method performs sample filtration, rarefaction, 
    distance matrix computation, and PCoA analysis.
    
    Parameters
    ----------
    table : str
        Table file.
    metadata : str, optional
        Metadata file.
    where : str, optional
        SQLite WHERE clause specifying sample metadata criteria.
    metric : str, default: 'jaccard'
        Metric used for distance matrix computation ('jaccard',
        'bray_curtis', 'unweighted_unifrac', or 'weighted_unifrac').
    phylogeny : str, optional
        Rooted tree file. Required if using 'unweighted_unifrac', or 
        'weighted_unifrac' as metric.
    
    Returns
    -------
    qiime2.sdk.result.Artifact
        Artifact containing PCoA results from 'diversity.methods.pcoa'.
```

Below is a simple examples. Note that the default distance metric used is 'jaccard'.

```
pcoa = api.ordinate('moving-pictures-tutorial/table.qza')
api.beta_2d_plot(pcoa,
                 metadata='moving-pictures-tutorial/sample-metadata.tsv',
                 hue='body-site',
                 show_legend=True)
```

[[images/Dokdo-API/ordinate-1.png]]

You can choose a subset of samples.

```
pcoa = api.ordinate('moving-pictures-tutorial/table.qza',
                    metadata='moving-pictures-tutorial/sample-metadata.tsv',
                    where="[body-site] IN ('gut', 'left palm')")
api.beta_2d_plot(pcoa,
                 metadata='moving-pictures-tutorial/sample-metadata.tsv',
                 hue='body-site',
                 show_legend=True)
```

[[images/Dokdo-API/ordinate-2.png]]










# Main Plotting Methods <a name="Main-Plotting-Methods"></a>

## read_quality_plot <a name="read_quality_plot"></a>

```
read_quality_plot(demux, strand='forward', ax=None, figsize=None, **kwargs)
    This method creates a read quality plot.
    
    Parameters
    ----------
    demux : str
        Path to the visualization file from the 'qiime demux summarize' 
        command.
    strand : str, default: 'forward'
        Read strand to be displayed (either 'forward' or 'reverse').
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    kwargs : key, value mappings
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example.


```
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(10, 6))

api.read_quality_plot('atacama-soil-microbiome-tutorial/demux-subsample.qzv',
                      strand='forward',
                      ax=ax1)
api.read_quality_plot('atacama-soil-microbiome-tutorial/demux-subsample.qzv',
                      strand='reverse',
                      ax=ax2)
```

[[images/Dokdo-API/read_quality_plot-A1.png]]










## denoising_stats_plot <a name="denoising_stats_plot"></a>

```
denoising_stats_plot(stats, metadata, where, ax=None, figsize=None, pseudocount=False, order=None, hide_nsizes=False, **kwargs)
    This method creates a grouped box plot using denoising statistics from 
    DADA2 (i.e. the 'qiime dada2 denoise-paired' command).
    
    Parameters
    ----------
    stats : str
        Path to the denoising-stats.qza file.
    metadata : str or qiime2.metadata.metadata.Metadata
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
    kwargs : key, value mappings
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example.

```
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         show_legend=True,
                         figsize=(10, 7))
```

[[images/Dokdo-API/denoising_stats_plot-1A.png]]










## alpha_rarefaction_plot <a name="alpha_rarefaction_plot"></a>

```
alpha_rarefaction_plot(rarefaction, hue='sample-id', metric='shannon', ax=None, figsize=None, hue_order=None, **kwargs)
    This method creates an alpha rarefaction plot.
    
    Parameters
    ----------
    rarefaction : str or qiime2.sdk.result.Visualization
        Visualization file or object from alpha rarefaction.
    hue : str, default: 'sample-id'
        Grouping variable that will produce lines with different colors.
    metric : str, default: 'shannon'
        Diversity metric ('shannon', 'observed_features', or 'faith_pd').
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    hue_order : list, optional
        Specify the order of categorical levels of the 'hue' semantic.
    kwargs : key, value mappings
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example.

```
api.alpha_rarefaction_plot('moving-pictures-tutorial/alpha-rarefaction.qzv',
                           figsize=(9, 7),
                           show_legend=True,
                           legend_ncol=5)
```

[[images/Dokdo-API/alpha_rarefaction_plot-1.png]]

We can use observed ASV frequencies as the y-axis instead of Shannon Index with `metric='observed_features'`.

```
api.alpha_rarefaction_plot('moving-pictures-tutorial/alpha-rarefaction.qzv',
                           metric='observed_features',
                           figsize=(9, 7))
```

[[images/Dokdo-API/alpha_rarefaction_plot-2.png]]

We can also group the samples by body-site.

```
api.alpha_rarefaction_plot('moving-pictures-tutorial/alpha-rarefaction.qzv',
                           hue='body-site',
                           metric='observed_features',
                           figsize=(9, 7),
                           show_legend=True)
```

[[images/Dokdo-API/alpha_rarefaction_plot-3.png]]

If you used the QIIME 2 API to perform alpha rarefaction, you can directly supply the Visualization object (`rarefaction`) as shown below. Click [here](QIIME-2-API#alpha-rarefaction-) to learn how to create such Visualization objects.

```
from qiime2 import Visualization

rarefaction = Visualization.load('moving-pictures-tutorial/alpha-rarefaction.qzv')

api.alpha_rarefaction_plot(rarefaction,
                           hue='body-site',
                           metric='observed_features',
                           figsize=(9, 7),
                           show_legend=True)
```

[[images/Dokdo-API/alpha_rarefaction_plot-4.png]]










## alpha_diversity_plot <a name="alpha_diversity_plot"></a>

```
alpha_diversity_plot(significance, where, ax=None, figsize=None, add_swarmplot=False, order=None, ylabel=None, **kwargs)
    This method creates an alpha diversity plot.
    
    Parameters
    ----------
    significance : str
        Path to the visualization file from the 'qiime diversity 
        alpha-group-significance' command.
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
    ylabel : str, optional
        Y-axis label.
    kwargs : key, value mappings
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example.

```
api.alpha_diversity_plot('moving-pictures-tutorial/faith-pd-group-significance.qzv',
                         'body-site',
                         figsize=(8, 5))
```

[[images/Dokdo-API/alpha_diversity_plot-1.png]]

You can specify the order of x-axis labels.

```
api.alpha_diversity_plot('moving-pictures-tutorial/faith-pd-group-significance.qzv',
                         'body-site',
                         figsize=(8, 5),
                         order=['left palm', 'right palm', 'gut', 'tongue'])
```

[[images/Dokdo-API/alpha_diversity_plot-2.png]]

You can add significance annotation with the `addsig` [method](#addsig).

```
api.alpha_diversity_plot('moving-pictures-tutorial/faith-pd-group-significance.qzv',
                         'body-site',
                         figsize=(8, 5))
api.addsig(0, 1, 20, t='***')
```

[[images/Dokdo-API/alpha_diversity_plot-3.png]]










## beta_2d_plot <a name="beta_2d_plot"></a>

```
beta_2d_plot(ordination, metadata=None, hue=None, size=None, style=None, s=80, alpha=None, ax=None, figsize=None, hue_order=None, style_order=None, legend_type='brief', **kwargs)
    This method creates a 2D beta diversity plot.
    
    Parameters
    ----------
    ordination : str or qiime2.sdk.result.Artifact
        Artifact file or object from ordination.
    metadata : str or qiime2.metadata.metadata.Metadata, optional
        Metadata file or object.
    hue : str, optional
        Grouping variable that will produce points with different colors.
    size : str, optional
        Grouping variable that will produce points with different sizes.
    style : str, optional
        Grouping variable that will produce points with different markers.
    s : int, default: 80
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
    kwargs : key, value mappings
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example.

```
api.beta_2d_plot('moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza',
                 'moving-pictures-tutorial/sample-metadata.tsv',
                 hue='body-site',
                 figsize=(8, 8),
                 show_legend=True,
                 legend_loc='upper left')
```

[[images/Dokdo-API/beta_2d_plot-1.png]]

We can simultaneously group the data points by `body-site` and `subject`.

```
api.beta_2d_plot('moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza',
                 'moving-pictures-tutorial/sample-metadata.tsv',
                 hue='body-site',
                 style='subject',
                 figsize=(8, 8),
                 show_legend=True,
                 legend_loc='upper left')
```

[[images/Dokdo-API/beta_2d_plot-2.png]]

We can add one more grouping by `days-since-experiment-start`.

```
api.beta_2d_plot('moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza',
                 'moving-pictures-tutorial/sample-metadata.tsv',
                 hue='body-site',
                 style='subject',
                 size='days-since-experiment-start',
                 figsize=(8, 8),
                 show_legend=True,
                 legend_loc='upper left')
```

[[images/Dokdo-API/beta_2d_plot-3.png]]

If you used the QIIME 2 API to perform ordination, you can directly supply the Artifact object (`pcoa`) as shown below. Click [here](QIIME-2-API#visualize-ordination-) to learn how to create such Artifact objects.

```
from qiime2 import Artifact
from qiime2 import Metadata

pcoa = Artifact.load('moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza')
metadata = Metadata.load('moving-pictures-tutorial/sample-metadata.tsv')

api.beta_2d_plot(pcoa,
                 metadata=metadata,
                 hue='body-site',
                 figsize=(8, 8),
                 show_legend=True)
```

[[images/Dokdo-API/beta_2d_plot-4.png]]










## beta_3d_plot <a name="beta_3d_plot"></a>

```
beta_3d_plot(ordination, metadata, hue=None, azim=-60, elev=30, s=80, ax=None, figsize=None, hue_order=None, **kwargs)
    This method creates a 3D beta diversity plot.
    
    Parameters
    ----------
    ordination : str
        Path to the artifact file from ordination (e.g. 
        bray_curtis_pcoa_results.qza).
    metadata : str or qiime2.metadata.metadata.Metadata
        Metadata file or object.
    hue : str, optional
        Grouping variable that will produce points with different colors.
    azim : int, default: -60
        Elevation viewing angle.
    elev : int, default: 30
        Azimuthal viewing angle.
    s : int, default: 80
        Marker size.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    hue_order : list, optional
        Specify the order of categorical levels of the 'hue' semantic.
    kwargs : key, value mappings
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example.

```
api.beta_3d_plot('moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza',
                 'moving-pictures-tutorial/sample-metadata.tsv',
                 'body-site',
                 figsize=(8, 8),
                 show_legend=True,
                 azim=60)
```

[[images/Dokdo-API/beta_3d_plot-A1.png]]










## distance_matrix_plot <a name="distance_matrix_plot"></a>

```
distance_matrix_plot(distance_matrix, bins=100, pairs=None, ax=None, figsize=None, **kwargs)
    This method creates a histogram from a distance matrix.
    
    Parameters
    ----------
    distance_matrix : str or qiime2.sdk.result.Artifact
         Artifact file or object from distance matrix computation.
    bins : int, optional
        Number of bins to be displayed.
    pairs : list, optional
        List of sample pairs to be shown in red vertical lines.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    kwargs : key, value mappings
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example.

```
api.distance_matrix_plot('moving-pictures-tutorial/unweighted_unifrac_distance_matrix.qza',
                         figsize=(6, 4))
```

[[images/Dokdo-API/distance_matrix_plot-1.png]]

We can separately indicate the distance between any two samples on top of the histogram using `pairs`. 

```
api.distance_matrix_plot('moving-pictures-tutorial/unweighted_unifrac_distance_matrix.qza',
                         figsize=(6, 4),
                         pairs=[['L1S8', 'L1S57'], ['L2S175', 'L2S204']])
```

[[images/Dokdo-API/distance_matrix_plot-2.png]]

If you used the QIIME 2 API to perform distance matrix computation, you can directly supply the Artifact object (`distance_matrix`) as shown below. Click [here](QIIME-2-API#compute-distance-matrix-) to learn how to create such Artifact objects.

```
from qiime2 import Artifact

distance_matrix = Artifact.load('moving-pictures-tutorial/jaccard_distance_matrix.qza')

api.distance_matrix_plot(distance_matrix,
                         figsize=(6, 4),
                         pairs=[['L1S8', 'L1S57'], ['L2S175', 'L2S204']])
```

[[images/Dokdo-API/distance_matrix_plot-3.png]]










## taxa_abundance_bar_plot <a name="taxa_abundance_bar_plot"></a>

```
taxa_abundance_bar_plot(taxa, metadata=None, level=1, by=None, ax=None, figsize=None, width=0.8, count=0, exclude_samples=None, include_samples=None, exclude_taxa=None, sort_by_names=False, colors=None, label_columns=None, orders=None, sample_names=None, csv_file=None, taxa_names=None, sort_by_mean1=True, sort_by_mean2=True, **kwargs)
    This method creates a taxa abundance plot.
    
    Although the input visualization file should contain medatadata already, 
    you can replace it with new metadata by using the 'metadata' option.
    
    Parameters
    ----------
    taxa : str
        Path to the visualization file from the 'qiime taxa barplot'.
    metadata : str or qiime2.Metadata, optional
        Metadata file or object.
    level : int, default: 1
        Taxonomic level at which the features should be collapsed.
    by : list, optional
        Column name(s) to be used for sorting the samples. Using 'index' will 
        sort the samples by their name, in addition to other column name(s) 
        that may have been provided. If multiple items are provided, sorting 
        will occur by the order of the items.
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
        Sort taxa by their mean abundance before sample filtration.
    sort_by_mean2 : bool, default: True
        Sort taxa by their mean abundance after sample filtration.
    kwargs : key, value mappings
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example showing taxonomic abundance at the kingdom level (i.e. `level=1`), which is the default taxonomic rank.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            figsize=(10, 7),
                            show_legend=True)

plt.tight_layout()
```

[[examples/images/Dokdo-API/taxa_abundance_bar_plot-1A.png]]

We can change the taxonomic rank from kingdom to species by setting `level=7`. Note that I removed `show_legend=True` because otherwise there will be too many taxa to display on the legend.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            figsize=(10, 7),
                            level=7)

plt.tight_layout()
```

[[examples/images/Dokdo-API/taxa_abundance_bar_plot-2A.png]]

We can only show the top seven most abundant species plus 'Others' with `count=8`.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            figsize=(10, 7),
                            level=7,
                            count=8,
                            show_legend=True,
                            legend_loc='upper left',
                            legend_short=True)

plt.tight_layout()
```

[[examples/images/Dokdo-API/taxa_abundance_bar_plot-3A.png]]

We can plot the figure and the legend separately.

```
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(12, 7), gridspec_kw={'width_ratios': [9, 1]})

api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            ax=ax1,
                            level=7,
                            count=8)

api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            ax=ax2,
                            level=7,
                            count=8,
                            legend_loc='upper left',
                            legend_short=True,
                            legend_only=True)

plt.tight_layout()
```

[[examples/images/Dokdo-API/taxa_abundance_bar_plot-4A.png]]

We can sort the samples by the body-site column in metadata with `by=['body-site']`. To check whether the sorting worked properly, we can change the x-axis tick labels to include each sample's body-site with `label_columns`.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            by=['body-site'],
                            label_columns=['body-site', 'sample-id'],
                            figsize=(10, 7),
                            level=7,
                            count=8,
                            show_legend=True,
                            legend_loc='upper left',
                            legend_short=True)

plt.tight_layout()
```

[[examples/images/Dokdo-API/taxa_abundance_bar_plot-5A.png]]

If you want to sort the samples in a certain order instead of ordering numerically or alphabetically, use the `orders` option.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            by=['body-site'],
                            label_columns=['body-site', 'sample-id'],
                            figsize=(10, 7),
                            level=7,
                            count=8,
                            show_legend=True,
                            legend_loc='upper left',
                            legend_short=True,
                            orders={'body-site': ['left palm', 'tongue', 'gut', 'right palm']})

plt.tight_layout()
```

[[examples/images/Dokdo-API/taxa_abundance_bar_plot-6A.png]]

We can only display the 'gut' and 'tongue' samples with `include_samples`.

```
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(9, 7), gridspec_kw={'width_ratios': [9, 1]})

api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            by=['body-site'],
                            ax=ax1,
                            label_columns=['body-site', 'sample-id'],
                            include_samples={'body-site': ['gut', 'tongue']},
                            figsize=(6, 7),
                            level=7,
                            count=8)

api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            by=['body-site'],
                            ax=ax2,
                            label_columns=['body-site', 'sample-id'],
                            include_samples={'body-site': ['gut', 'tongue']},
                            figsize=(6, 7),
                            level=7,
                            count=8,
                            show_legend=True,
                            legend_loc='upper left',
                            legend_only=True,
                            legend_short=True)

plt.tight_layout()
```

[[examples/images/Dokdo-API/taxa_abundance_bar_plot-7A.png]]

We can make multiple bar charts grouped by body-site. When making a grouped bar chart, it's important to include `sort_by_mean2=False` in order to have the same bar colors for the same taxa.

```
fig, [ax1, ax2, ax3, ax4, ax5] = plt.subplots(1, 5, figsize=(16, 7))

qzv_file = 'moving-pictures-tutorial/taxa-bar-plots.qzv'

kwargs = {'level': 6,
          'count': 8,
          'label_columns': ['sample-id'],
          'sort_by_mean2': False}

api.taxa_abundance_bar_plot(qzv_file,
                            ax=ax1,
                            legend_loc='upper left',
                            include_samples={'body-site': ['gut']},
                            **kwargs)

api.taxa_abundance_bar_plot(qzv_file,
                            ax=ax2,
                            legend_loc='upper left',
                            include_samples={'body-site': ['tongue']},
                            hide_ylabel=True,
                            hide_yticks=True,
                            **kwargs)

api.taxa_abundance_bar_plot(qzv_file,
                            ax=ax3,
                            include_samples={'body-site': ['left palm']},
                            hide_ylabel=True,
                            hide_yticks=True,
                            **kwargs)

api.taxa_abundance_bar_plot(qzv_file,
                            ax=ax4,
                            legend_loc='upper left',
                            include_samples={'body-site': ['right palm']},
                            hide_ylabel=True,
                            hide_yticks=True,
                            **kwargs)

api.taxa_abundance_bar_plot(qzv_file,
                            ax=ax5,
                            legend_short=True,
                            legend_only=True,
                            legend_loc='upper left',
                            **kwargs)

plt.tight_layout()
```

[[examples/images/Dokdo-API/taxa_abundance_bar_plot-8A.png]]

We can select specific samples with `sample_names`. We can also manually set the x-axis tick labels with `xticklabels`. Finally, you can pick specific colors for the bars.

```
fig, [ax1, ax2, ax3] = plt.subplots(1, 3, figsize=(10, 5))

api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            ax=ax1,
                            title="sample_names=['L2S382', 'L4S112']",
                            figsize=(5, 6),
                            level=7,
                            count=3,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True,
                            sample_names=['L2S382', 'L4S112'])

api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            ax=ax2,
                            title="xticklabels=['A', 'B']",
                            figsize=(5, 6),
                            level=7,
                            count=3,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True,
                            sample_names=['L2S382', 'L4S112'],
                            xticklabels=['A', 'B'])

api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            ax=ax3,
                            title="colors=['tab:blue', 'tab:orange', 'tab:gray']",
                            colors=['tab:blue', 'tab:orange', 'tab:gray'],
                            figsize=(5, 6),
                            level=7,
                            count=3,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True,
                            sample_names=['L2S382', 'L4S112'])

plt.tight_layout()
```

[[examples/images/Dokdo-API/taxa_abundance_bar_plot-9A.png]]










## taxa_abundance_box_plot <a name="taxa_abundance_box_plot"></a>

```
taxa_abundance_box_plot(taxa, hue=None, hue_order=None, add_datapoints=False, level=1, by=None, ax=None, figsize=None, count=0, exclude_samples=None, include_samples=None, exclude_taxa=None, sort_by_names=False, sample_names=None, csv_file=None, size=5, pseudocount=False, taxa_names=None, brief_xlabels=False, show_means=False, meanprops=None, **kwargs)
    This method creates a taxa abundance box plot.
    
    Parameters
    ----------
    taxa : str
        Path to the visualization file from the 'qiime taxa barplot'.
    hue : str, optional
        Grouping variable that will produce boxes with different colors.
    hue_order : list, optional
        Specify the order of categorical levels of the 'hue' semantic.
    add_datapoints : bool, default: False
        Show datapoints on top of the boxes.
    level : int, default: 1
        Taxonomic level at which the features should be collapsed.
    by : list, optional
        Column name(s) to be used for sorting the samples. Using 'index' will 
        sort the samples by their name, in addition to other column name(s) 
        that may have been provided. If multiple items are provided, sorting 
        will occur by the order of the items.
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
    kwargs : key, value mappings
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example. I will show all the taxa at the phylum level (i.e. `level=2`).

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 7))
```

[[examples/images/Dokdo-API/taxa_abundance_box_plot-1A.png]]

You can control how many taxa to display with `count`. Also, make the x-axis tick labels pretty with `brief_xlabels`.

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 7),
                            brief_xlabels=True,
                            count=4)
```

[[examples/images/Dokdo-API/taxa_abundance_box_plot-2A.png]]

You can manually change x-axis tick labels.

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 7),
                            count=4,
                            xticklabels=['A', 'B', 'C', 'D'])
```

[[examples/images/Dokdo-API/taxa_abundance_box_plot-3A.png]]

You can also group the boxes by a metadata column with `hue`. For this plot, I will draw the y-axis in log scale with `ylog`. To do this, I actually need to adjust the y-axis limits with `ymin` and `ymax`, and also add a pseudocount of 1 to remove 0s with `pseudocount` (because 0s cannot be shown in log scale).

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 7),
                            hue='body-site',
                            size=3,
                            count=4,
                            ylog=True,
                            pseudocount=True,
                            ymin=0.05,
                            ymax=200,
                            show_legend=True)
```

[[examples/images/Dokdo-API/taxa_abundance_box_plot-4A.png]]

Finally, you can select specific taxa to display with `taxa_names`.

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 7),
                            hue='body-site',
                            size=3,
                            taxa_names=['k__Bacteria;p__Firmicutes', 'k__Bacteria;p__Proteobacteria'],
                            ylog=True,
                            pseudocount=True,
                            ymin=0.05,
                            ymax=200,
                            show_legend=True)
```

[[examples/images/Dokdo-API/taxa_abundance_box_plot-5A.png]]










## ancom_volcano_plot <a name="ancom_volcano_plot"></a>

```
ancom_volcano_plot(ancom, ax=None, figsize=None, **kwargs)
    This method creates an ANCOM volcano plot.
    
    Parameters
    ----------
    ancom : str
        Path to the visualization file from the 'qiime composition ancom' 
        command.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    kwargs : key, value mappings
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example.

```
api.ancom_volcano_plot('moving-pictures-tutorial/ancom-subject.qzv',
                       figsize=(8, 5))
```

[[examples/images/Dokdo-API/ancom_volcano_plot-1.png]]










# Other Plotting Methods <a name="Other-Plotting-Methods"></a>

## beta_2d_plot_gallery <a name="beta_2d_plot_gallery"></a>

```
beta_2d_plot_gallery(ordination, metadata, prefix, targets=None, nrows=3, ncols=4, figsize=None, **kwargs)
    This method extends the 'beta_2d_plot' method and allows the user to 
    automatically create multiple figures of 2D beta diversity plot. This 
    method is useful when there are multiple variables to be tested.
    
    Parameters
    ----------
    ordination : str or qiime2.sdk.result.Artifact
        Artifact file or object from ordination.
    metadata : str or qiime2.metadata.metadata.Metadata
        Metadata file or object.
    prefix : str
        File prefix.
    targets: list, optional
        List of targeted columns. Otherwise, use all columns in the metadata.
    nrows : int, default: 3
        Number of rows of the subplot grid.
    ncols : int, default: 4
        Number of rows of the subplot grid.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
```

Below is a simple example. Since there are only eight variables in the metadata, we will reuse these variables multiple times in order to pretend a situation where there are a large number of variables to be tested.

```
targets = [
    'barcode-sequence',
    'body-site',
    'year',
    'month',
    'day',
    'subject',
    'reported-antibiotic-usage',
    'days-since-experiment-start',
]

targets = targets * 4

api.beta_2d_plot_gallery('moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza',
                         'moving-pictures-tutorial/sample-metadata.tsv',
                         targets,
                         'dokdo-api-outputs/beta_2d_plot_gallery',
                         figsize=(16, 12))
```

To give:

```
Figure saved to: dokdo-api-outputs/beta_2d_plot_gallery-0.png
Figure saved to: dokdo-api-outputs/beta_2d_plot_gallery-1.png
Figure saved to: dokdo-api-outputs/beta_2d_plot_gallery-2.png
```

Open `beta_2d_plot_gallery-0.png`:

[[images/Dokdo-API/beta_2d_plot_gallery-0.png]]

Open `beta_2d_plot_gallery-1.png`:

[[images/Dokdo-API/beta_2d_plot_gallery-1.png]]

Open `beta_2d_plot_gallery-2.png`:

[[images/Dokdo-API/beta_2d_plot_gallery-2.png]]










## addsig <a name="addsig"></a>

```
addsig(x1, x2, y, t='', h=1.0, lw=1.0, lc='black', tc='black')
    This method adds a signifiance annotation between two groups in a box plot.
    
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
```

Below is a simple example.

```
api.alpha_diversity_plot('moving-pictures-tutorial/faith-pd-group-significance.qzv',
                         'body-site',
                         figsize=(8, 5),
                         ymin=0,
                         ymax=25)

api.addsig(0, 1, 20, t='***')
api.addsig(1, 2, 22, t='ns')
```

[[examples/images/Dokdo-API/addsig-1.png]]