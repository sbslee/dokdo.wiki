# Table of Contents

* [Introduction](#Introduction)
* [Tips](#Tips)
    * [Controlling Figure Aesthetics](#Controlling-Figure-Aesthetics)
    * [Controlling Figure Properties](#Controlling-Figure-Properties)
    * [Controlling Figure Legend](#Controlling-Figure-Legend)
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










# Tips <a name="Tips"></a>

## Controlling Figure Aesthetics <a name="Controlling-Figure-Aesthetics"></a>

At this point, you are ready to make some pretty plots. Below I will show an example plot using the `denoising_stats_plot` method.

```
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(10, 7))
```

[[images/Dokdo-API/Controlling-Figure-Aesthetics-1.png]]

To make plots even more attractive, you can change the figure style.

```
import seaborn as sns

with sns.axes_style('darkgrid'):
    api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                             'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                             'transect-name',
                             figsize=(10, 7))
```

[[images/Dokdo-API/Controlling-Figure-Aesthetics-2.png]]

Similar to `matplotlib`, the `seaborn` package should have been already installed with QIIME 2. I heavily use `seaborn` in Dokdo for plotting, and personally plots look way better with extra styling.


If you are coming from the world of the R software, you may find the `ggplot` style more soothing for your eyes.

```
import matplotlib.pyplot as plt

with plt.style.context('ggplot'):
    api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                             'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                             'transect-name',
                             figsize=(10, 7))
```

[[images/Dokdo-API/Controlling-Figure-Aesthetics-3.png]]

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










## Controlling Figure Properties <a name="Controlling-Figure-Properties"></a>

For each main plotting method (e.g. `denoising_stats_plot`), in addition to the keyword arguments that are described in the method's docstring, you can also provide other keyword arguments that are accepted by the private method `_artist` as shown below.

```
_artist(ax, title=None, hide_xlabel=False, hide_ylabel=False, hide_xticks=False, hide_yticks=False, hide_xticklabels=False, hide_yticklabels=False, xmin=None, xmax=None, ymin=None, ymax=None, xlog=False, ylog=False, **kwargs)
    This method controls various properties of a figure.
    
    Parameters
    ----------
    ax : matplotlib.axes.Axes
        Axes object to draw the plot onto.
    title : str, optional
        Sets the figure title.
    hide_xlabel : bool, default: False
        Hides the x-axis label.
    hide_ylabel : bool, default: False
        Hides the y-axis label.
    hide_xticks : bool, default: False
        Hides ticks and tick labels for the x-axis.
    hide_yticks : bool, default: False
        Hides ticks and tick labels for the y-axis.
    hide_xticklabels : bool, default: False
        Hides tick labels for the x-axis.
    hide_yticklabels : bool, default: False
        Hides tick labels for the y-axis.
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
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

For example, you can add a plot title and draw the y-axis in log scale.

```
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(10, 7),
                         title='FIGURE TITLE',
                         ylog=True,
                         ymin=0.5E1,
                         ymax=1.5E5)
```

[[images/Dokdo-API/Controlling-Figure-Properties-1.png]]










## Controlling Figure Legend <a name="Controlling-Figure-Legend"></a>

You can control various aspects of a figure legend with the following options:
* `show_legend` (default: False) : Show the legend.
* `legend_loc` (default: 'best') : Legend location specified as in the `matplotlib.pyplot.legend()` [method](https://matplotlib.org/3.3.2/api/_as_gen/matplotlib.pyplot.legend.html).
* `legend_ncol` (default: 1) : Number of columns in the legend.
* `legend_labels` : List of texts to display in the legend.
* `legend_only` (default: False) : Plot the legend only.

### Plotting Legend Separately <a name="Plotting-Legend-Separately"></a>

For some figures, you may want to plot the graph and the legend separately. For example, box charts created by the `taxa_abundance_bar_plot` method, by default, display the whole taxa names as shown below, which can be quite long and disrupting.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=7,
                            count=8,
                            figsize=(14, 5),
                            show_legend=True)
```

[[images/Dokdo-API/Controlling-Figure-Legend-1.png]]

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

[[images/Dokdo-API/Controlling-Figure-Legend-2.png]]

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

[[images/Dokdo-API/Controlling-Figure-Legend-A3.png]]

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

[[images/Dokdo-API/Controlling-Figure-Legend-A4.png]]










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
    kwargs : dict, optional
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example.


```
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(10, 6))

api.read_quality_plot('atacama-soil-microbiome-tutorial/demux-subsample.qzv', 'forward', ax=ax1)
api.read_quality_plot('atacama-soil-microbiome-tutorial/demux-subsample.qzv', 'reverse', ax=ax2)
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
    kwargs : dict, optional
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
                         figsize=(7, 5))
```

[[images/Dokdo-API/denoising_stats_plot-1.png]]


You can draw the y-axis in log scale instead.

```
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(7, 5),
                         log_scale=True)
```

[[images/Dokdo-API/denoising_stats_plot-2.png]]

You can change the y-axis limits.

```
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(7, 5),
                         log_scale=True,
                         ylimits=[1E1, 1E4])
```

[[images/Dokdo-API/denoising_stats_plot-3.png]]

You can specify the order of x-axis labels.

```
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(7, 5),
                         log_scale=True,
                         ylimits=[1E1, 1E4],
                         order=['Yungay', 'Baquedano'])
```

[[images/Dokdo-API/denoising_stats_plot-4.png]]

You can hide the sample sizes.

```
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(7, 5),
                         log_scale=True,
                         ylimits=[1E1, 1E4],
                         order=['Yungay', 'Baquedano'],
                         hide_nsizes=True)
```

[[images/Dokdo-API/denoising_stats_plot-5.png]]










## alpha_rarefaction_plot <a name="alpha_rarefaction_plot"></a>

```
alpha_rarefaction_plot(rarefaction, hue='sample-id', metric='shannon', ax=None, figsize=None, show_legend=False, legend_loc='best', legend_ncol=1, legend_only=False, hue_order=None, **kwargs)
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
    show_legend : bool, default: False
        Show the legend.
    legend_loc : str, default: 'best'
        Legend location specified as in matplotlib.pyplot.legend.
    legend_ncol : int, default: 1
        The number of columns that the legend has.
    legend_only : bool, default: False
        Plot the legend only.
    hue_order : list, optional
        Specify the order of categorical levels of the 'hue' semantic.
    kwargs : dict, optional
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
    kwargs : dict, optional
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
beta_2d_plot(ordination, metadata=None, hue=None, size=None, style=None, s=80, alpha=None, ax=None, figsize=None, show_legend=False, legend_loc='best', hue_order=None, style_order=None, legend_ncol=1, legend_type='brief', **kwargs)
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
    show_legend : bool, default: False
        Show the legend.
    legend_loc : str, default: 'best'
        Legend location specified as in matplotlib.pyplot.legend.
    hue_order : list, optional
        Specify the order of categorical levels of the 'hue' semantic.
    style_order : list, optional
        Specify the order of categorical levels of the 'style' semantic.
    legend_ncol : int, default: 1
        The number of columns that the legend has.
    legend_type : str, default: 'brief'
        Legend type as in seaborn.scatterplot ('brief' or 'full').
    kwargs : dict, optional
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
beta_3d_plot(ordination, metadata, hue=None, azim=-60, elev=30, s=80, ax=None, figsize=None, show_legend=False, legend_loc='best', hue_order=None, legend_ncol=1, **kwargs)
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
    show_legend : bool, default: False
        Show the legend.
    legend_loc : str, default: 'best'
        Legend location specified as in matplotlib.pyplot.legend.
    hue_order : list, optional
        Specify the order of categorical levels of the 'hue' semantic.
    legend_ncol : int, default: 1
        The number of columns that the legend has.
    kwargs : dict, optional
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
    kwargs : dict, optional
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
taxa_abundance_bar_plot(taxa, metadata=None, level=1, by=[], ax=None, figsize=None, width=0.8, count=0, exclude_samples=None, include_samples=None, exclude_taxa=[], show_legend=False, legend_short=False, legend_loc='best', legend_labels=None, legend_only=False, sort_by_names=False, colors=[], label_columns=[], orders={}, sample_names=[], csv_file=None, xlabels=None, taxa_names=None, sort_by_mean1=True, sort_by_mean2=True, **kwargs)
    This method creates a taxa abundance plot.
    
    Although the input visualization file should contain medatadata already, 
    you can replace it with new metadata by using the 'metadata' option.
    
    Parameters
    ----------
    taxa : str
        Path to the visualization file from the 'qiime taxa barplot'.
    metadata : str or qiime2.metadata.metadata.Metadata
        Metadata file or object.
    level : int
        Taxonomic level at which the features should be collapsed.
    by : list of str
        Column name(s) to be used for sorting the samples. Using 'index' will 
        sort the samples by their name, in addition to other column name(s) 
        that may have been provided. If multiple items are provided, sorting 
        will occur by the order of the items.
    ax : matplotlib.axes.Axes, optional
        Axes object to draw the plot onto, otherwise uses the current Axes.
    figsize : tuple, optional
        Width, height in inches. Format: (float, float).
    width : float
        The width of the bars.
    count : int, default: 0
        The number of taxa to display. When 0, display all.
    exclude_samples : dict, optional
        Filtering logic used for sample exclusion.
        Format: {'col': ['item', ...], ...}.
    include_samples : dict, optional
        Filtering logic used for sample inclusion.
        Format: {'col': ['item', ...], ...}.
    exclude_taxa : list
        The taxa names to be excluded when matched. Case insenstivie.
    show_legend : bool, default: False
        Show the legend.
    legend_short : bool
        If true, only display the smallest taxa rank in the legend.
    legend_loc : str, default: 'best'
        Legend location specified as in matplotlib.pyplot.legend.
    legend_labels : list, optional
        Legend texts.
    legend_only : bool, default: False
        Plot the legend only.
    sort_by_names : bool
        If true, sort the columns (i.e. species) to be displayed by name.
    colors : list
        The bar colors.
    label_columns : list
        The column names to be used as the x-axis labels.
    orders : dict
        Dictionary of {column1: [element1, element2, ...], column2: 
        [element1, element2...], ...} to indicate the order of items. Used to 
        sort the sampels by the user-specified order instead of ordering 
        numerically or alphabetically.
    sample_names : list
        List of sample IDs to be included.
    csv_file : str
        Path of the .csv file to output the dataframe to.
    xlabels : list, optional
        List of the x-axis labels.
    taxa_names : list, optional
        List of taxa names to be displayed.
    sort_by_mean1 : bool, default: True
        Sort taxa by their mean abundance before sample filtration.
    sort_by_mean2 : bool, default: True
        Sort taxa by their mean abundance after sample filtration.
    kwargs : dict, optional
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            figsize=(10, 5),
                            show_legend=True,
                            legend_loc='upper right')
```

[[images/Dokdo-API/taxa_abundance_bar_plot-A1.png]]

We can increase the taxonomic rank to species by setting `level=7`.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            figsize=(10, 5),
                            level=7)
```

[[images/Dokdo-API/taxa_abundance_bar_plot-A2.png]]

There are too many bacteria to display. We can only show the top eight most abundant species with count=8. Also, since the species names are long, we will plot the figure and the legend separately.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            figsize=(10, 5),
                            level=7,
                            count=8)
```

[[images/Dokdo-API/taxa_abundance_bar_plot-A3.png]]

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=7,
                            count=8,
                            legend_only=True)
```

[[images/Dokdo-API/taxa_abundance_bar_plot-A4.png]]

If you wish to combine the figure and the legend in one plot, use the following.

```
fig, [ax1, ax2] = plt.subplots(2, 1, figsize=(12, 10))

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

[[images/Dokdo-API/taxa_abundance_bar_plot-A5.png]]

Alternatively, we can shorten the texts in a legend with `legend_short=True`.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            figsize=(10, 5),
                            level=7,
                            count=8,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True)
```

[[images/Dokdo-API/taxa_abundance_bar_plot-A6.png]]

To sort the samples by body-site, use `by=['body-site']`.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            by=['body-site'],
                            figsize=(10, 5),
                            level=7,
                            count=8,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True)
```

[[images/Dokdo-API/taxa_abundance_bar_plot-A7.png]]

We can change the x-axis labels to include sample metadata with the `label_columns` option.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            label_columns=['body-site', 'sample-id'],
                            by=['body-site'],
                            width=0.9,
                            figsize=(10, 5),
                            level=7,
                            count=8,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True)
```

[[images/Dokdo-API/taxa_abundance_bar_plot-A8.png]]

If you want to sort the samples in a certain order instead of ordering numerically or alphabetically, use the `orders` option.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            label_columns=['body-site', 'sample-id'],
                            by=['body-site'],
                            width=0.9,
                            figsize=(10, 5),
                            level=7,
                            count=8,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True,
                            orders={'body-site': ['tongue', 'gut', 'left palm', 'right palm']})
```

[[images/Dokdo-API/taxa_abundance_bar_plot-A9.png]]

We can only display the 'gut' and 'tongue' samples with `exclude_samples={'body-site': ['gut', 'tongue']}`.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            exclude_samples={'body-site': ['gut', 'tongue']},
                            label_columns=['body-site', 'sample-id'],
                            by=['body-site'],
                            width=0.9,
                            figsize=(10, 5),
                            level=7,
                            count=8,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True)
```

[[images/Dokdo-API/taxa_abundance_bar_plot-A10.png]]

We can also control the bar colors with the `colors` option.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            colors=['tab:blue', 'tab:orange', 'tab:gray'],
                            exclude_samples={'body-site': ['gut', 'tongue']},
                            label_columns=['body-site', 'sample-id'],
                            by=['body-site'],
                            width=0.9,
                            figsize=(10, 5),
                            level=7,
                            count=3,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True)
```

[[images/Dokdo-API/taxa_abundance_bar_plot-A11.png]]

If you only want to include specific samples, use the `sample_names` option.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            colors=['tab:blue', 'tab:orange', 'tab:gray'],
                            exclude_samples={'body-site': ['gut', 'tongue']},
                            label_columns=['body-site', 'sample-id'],
                            by=['body-site'],
                            width=0.9,
                            figsize=(10, 5),
                            level=7,
                            count=3,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True,
                            sample_names=['L2S382', 'L4S112'])
```

[[images/Dokdo-API/taxa_abundance_bar_plot-A12.png]]

You can change the x-labels.

```
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            colors=['tab:blue', 'tab:orange', 'tab:gray'],
                            exclude_samples={'body-site': ['gut', 'tongue']},
                            label_columns=['body-site', 'sample-id'],
                            by=['body-site'],
                            width=0.9,
                            figsize=(10, 5),
                            level=7,
                            count=3,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True,
                            sample_names=['L2S382', 'L4S112'],
                            xlabels=['A', 'B'])
```

[[images/Dokdo-API/taxa_abundance_bar_plot-A13.png]]










## taxa_abundance_box_plot <a name="taxa_abundance_box_plot"></a>

```
taxa_abundance_box_plot(taxa, hue=None, hue_order=None, add_datapoints=False, level=1, by=[], ax=None, figsize=None, count=0, exclude_samples=None, include_samples=None, exclude_taxa=[], sort_by_names=False, sample_names=[], csv_file=None, size=5, xlabels=None, pseudocount=False, taxa_names=None, brief_xlabels=False, show_legend=False, legend_loc='best', show_means=False, meanprops=None, **kwargs)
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
    level : int
        Taxonomic level at which the features should be collapsed.
    by : list of str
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
    exclude_taxa : list
        The taxa names to be excluded when matched. Case insenstivie.
    sort_by_names : bool
        If true, sort the columns (i.e. species) to be displayed by name.
    sample_names : list
        List of sample IDs to be included.
    csv_file : str
        Path of the .csv file to output the dataframe to.
    size : float, default: 5.0
        Radius of the markers, in points.
    xlabels : list, optional
        List of the x-axis labels.
    pseudocount : bool, default: False
        Add pseudocount to remove zeros.
    taxa_names : list, optional
        List of taxa names to be displayed.
    brief_xlabels : bool, default: False
        If true, only display the smallest taxa rank in the x-axis labels.
    show_legend : bool, default: False
        Show the legend.
    legend_loc : str, default: 'best'
        Legend location specified as in matplotlib.pyplot.legend.
    show_means : bool, default: False
        Add means to the boxes.
    meanprops : dict, optional
        The meanprops argument as in matplotlib.pyplot.boxplot.
    kwargs : dict, optional
        Other keyword arguments passed down to _artist.
    
    Returns
    -------
    matplotlib.axes.Axes
        Returns the Axes object with the plot drawn onto it.
```

Below is a simple example.

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5))
```

[[images/Dokdo-API/taxa_abundance_box_plot-A1.png]]

You can control how many taxa to display.

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5),
                            count=8)
```

[[images/Dokdo-API/taxa_abundance_box_plot-A2.png]]

You can change the x-labels.

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5),
                            count=8,
                            xlabels=['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'])
```

[[images/Dokdo-API/taxa_abundance_box_plot-A3.png]]

You can change the y-axis limits.

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5),
                            size=3,
                            count=8,
                            xlabels=['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'],
                            ylimits=[-10, 100])
```

[[images/Dokdo-API/taxa_abundance_box_plot-A4.png]]

You can draw the y-axis in log scale instead.

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5),
                            size=3,
                            count=8,
                            xlabels=['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'],
                            log_scale=True,
                            ylimits=[0.009, 120])
```

[[images/Dokdo-API/taxa_abundance_box_plot-A5.png]]

You can add the datapoints.

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5),
                            add_datapoints=True,
                            size=3,
                            count=8,
                            xlabels=['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'],
                            log_scale=True,
                            ylimits=[0.009, 120])
```

[[images/Dokdo-API/taxa_abundance_box_plot-A6.png]]

You can add the means.

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5),
                            add_datapoints=True,
                            size=3,
                            count=8,
                            show_means=True,
                            xlabels=['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'],
                            log_scale=True,
                            ylimits=[0.009, 120])
```

[[images/Dokdo-API/taxa_abundance_box_plot-A7.png]]

You can group the boxes by a metadata column.

```
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5),
                            hue='body-site',
                            size=3,
                            count=4,
                            log_scale=True,
                            show_legend=True,
                            ylimits=[0.009, 120])
```

[[images/Dokdo-API/taxa_abundance_box_plot-8.png]]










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
    kwargs : dict, optional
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

[[images/Dokdo-API/ancom_volcano_plot-A1.png]]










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
                         figsize=(8, 5))
api.addsig(0, 1, 20, t='***')
```

[[images/Dokdo-API/addsig-1.png]]