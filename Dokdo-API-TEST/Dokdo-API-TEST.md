# Table of Contents

* [Introduction](#Introduction)
* [Tips](#Tips)
    * [Setting Figure Properties](#Setting-Figure-Properties)
        * [Aesthetics](#Aesthetics)
        * [Plot Size](#Plot-Size)
        * [Title, Axis, Legend](#Title,-Axis,-Legend)
    * [Plotting Legend Separately](#Plotting-Legend-Separately)
    * [Plotting QIIME 2 Objects](#Plotting-QIIME-2-Objects)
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
    * [addsig](#addsig)
    * [addpairs](#addpairs)

# Introduction <a name="Introduction"></a>

This page describes the Dokdo API, which is designed to be used with Jupyter Notebook in Python. Make sure your notebook is open within an environment where QIIME 2 is installed. **This page assumes you are using the latest Dokdo version 1.1.0. If you are using an older version, please consider updating.**

At the beginning of your notebook, enter the following to import the Dokdo API.


```python
import sys
sys.path.append('/Users/seungbeenlee/Desktop/dokdo') # You should change this.
import api
```

Add the following to make figures. You should have the `matplotlib` package already installed in your environment because it is included in QIIME 2 installation. With the magic function `%matplotlib inline`, the output of plotting methods will be displayed inline within Jupyter Notebook.


```python
import matplotlib.pyplot as plt
%matplotlib inline
```

# Tips <a name="Tips"></a>

## Setting Figure Properties <a name="Setting-Figure-Properties"></a>

In this section, you'll learn how to control various properties of a figure using the `denoising_stats_plot()` method as an example. This method creates a grouped box chart using denoising statistics from the DADA 2 algorithm.


Let's start with a toy example. The figure below does not have a legend, which is bad, but let's not worry about that now.


```python
qza_file = 'data/atacama-soil-microbiome-tutorial/denoising-stats.qza'
metadata_file = 'data/atacama-soil-microbiome-tutorial/sample-metadata.tsv'

api.denoising_stats_plot(qza_file, metadata_file, 'transect-name')

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-1C.png')
```


![png](output_8_0.png)


### Aesthetics <a name="Aesthetics"></a>

We can change the figure style. I personally like the `seaborn` package's default style.


```python
import seaborn as sns

with sns.axes_style('darkgrid'):
    api.denoising_stats_plot(qza_file, metadata_file, 'transect-name')

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-2C.png')
```


![png](output_11_0.png)


If you're coming from the world of R software, you may find the `ggplot` style more soothing for your eyes.


```python
import matplotlib.pyplot as plt

with plt.style.context('ggplot'):
    api.denoising_stats_plot(qza_file, metadata_file, 'transect-name')

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-3C.png')
```


![png](output_13_0.png)


Note that in both cases, the styling is set locally. If you are planning to make many plots and if you want to set the style for all of them (i.e. globally), use the following:


```python
import seaborn as sns
sns.set()

# import matplotlib.pyplot as plt
# plt.style.use('ggplot')
```

Finally, we can turn off the styling at any point after setting it globally.


```python
# import matplotlib
# matplotlib.rc_file_defaults()
```

### Plot Size <a name="Plot-Size"></a>

There are various ways you can control the figure size. The easiest way is to use the `figsize` argument in a plotting method call, as shown below.


```python
api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', figsize=(9, 3))

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-4C.png')
```


![png](output_20_0.png)


If you plan to draw more than one plot in the same figure, you can specify the figure size using the `figsize` argument in the following way.


```python
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(9, 3))

api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', ax=ax1)
api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', ax=ax2)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-5C.png')
```


![png](output_22_0.png)


You can also set the figure width/height ratios using `width_ratios` and `height_ratios` from `gridspec_kw`.


```python
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(9, 3), gridspec_kw={'width_ratios': [8, 2]})

api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', ax=ax1)
api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', ax=ax2)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-6C.png')
```


![png](output_24_0.png)


Alternatively, you can combine plot spaces to control the width/height ratios using `gridspec`.


```python
import matplotlib.gridspec as gridspec

fig, axes  = plt.subplots(2, 2, figsize=(9, 5))

api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', ax=axes[0][0])
api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', ax=axes[1][0])

gs = axes[0, 1].get_gridspec()

for ax in axes[0:2, 1]:
    ax.remove()
    
axbig = fig.add_subplot(gs[0:2, 1])
api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', ax=axbig)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-7C.png')
```


![png](output_26_0.png)


### Title, Axis, Legend <a name="Title,-Axis,-Legend"></a>

Each plotting method takes a dictionary argument called `artist_kwargs` as input that is passed down to the private method `_artist()` as shown below. For example, the `show_legend` argument is set as `False` by default, which means if you want to include a figure legend, you should include `artist_kwargs=dict(show_legend=False)` in the method call. Note that different methods can have a different set of default keyword arguments (e.g. `xlabel` is different between the `denoising_stats_plot()` and `read_quality_plot()` methods).


```python
help(api._artist)
```

    Help on function _artist in module api:
    
    _artist(ax, title=None, xlabel=None, ylabel=None, zlabel=None, hide_xtexts=False, hide_ytexts=False, hide_ztexts=False, hide_xlabel=False, hide_ylabel=False, hide_zlabel=False, hide_xticks=False, hide_yticks=False, hide_zticks=False, hide_xticklabels=False, hide_yticklabels=False, hide_zticklabels=False, xticks=None, yticks=None, xticklabels=None, yticklabels=None, xrot=None, xha=None, xmin=None, xmax=None, ymin=None, ymax=None, xlog=False, ylog=False, show_legend=False, legend_loc='best', legend_ncol=1, legend_labels=None, legend_short=False, remove_duplicates=False, legend_only=False)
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
    


Below are some simple examples.


```python
qza_file = 'data/atacama-soil-microbiome-tutorial/denoising-stats.qza'
metadata_file = 'data/atacama-soil-microbiome-tutorial/sample-metadata.tsv'

fig, [[ax1, ax2], [ax3, ax4]] = plt.subplots(2, 2, figsize=(10, 8))

artist_kwargs1 = dict(title='My title')
artist_kwargs2 = dict(title='ylog=True', ylog=True, ymin=0.5E1, ymax=1.5E5)
artist_kwargs3 = dict(title='legend_ncol=2', show_legend=True, legend_ncol=2)
artist_kwargs4 = dict(title='hide_yticks=True', hide_yticks=True)

api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', ax=ax1, artist_kwargs=artist_kwargs1)
api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', ax=ax2, artist_kwargs=artist_kwargs2)
api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', ax=ax3, artist_kwargs=artist_kwargs3)
api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', ax=ax4, artist_kwargs=artist_kwargs4)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Setting-Figure-Properties-8C.png')
```


![png](output_31_0.png)


## Plotting Legend Separately <a name="Plotting-Legend-Separately"></a>

In some situations, we may wish to plot the graph and the legend separately. For example, the `taxa_abundance_bar_plot()` method by default displays the whole taxa name, which can be quite long and disrupting as shown below.


```python
qzv_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'
api.taxa_abundance_bar_plot(qzv_file, level=2, count=8, figsize=(9, 5), artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/Plotting-Legend-Separately-1C.png')
```


![png](output_34_0.png)


We can ameliorate the issue by plotting the legend separately with `legend_only=True` (note that in this particular case, there is also the `short_legend=True` option which makes a pretty legend for the taxaonomy bar plot).


```python
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(11, 5), gridspec_kw={'width_ratios': [9, 1]})

api.taxa_abundance_bar_plot(qzv_file, ax=ax1, level=2, count=8)
api.taxa_abundance_bar_plot(qzv_file, ax=ax2, level=2, count=8, artist_kwargs=dict(legend_loc='upper left', legend_only=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/Plotting-Legend-Separately-2C.png')
```


![png](output_36_0.png)


## Plotting QIIME 2 Objects <a name="Plotting-QIIME-2-Objects"></a>

Thus far, for plotting purposes, we have only used files created by the QIIME 2 CLI (i.e. `.qza` and `.qzv` files). However, we can also plot objects created by the QIIME 2 API.

For example, we can directly plot the Artifact object from the `diversity.visualizers.alpha_rarefaction()` method (i.e. QIIME 2 API).


```python
from qiime2 import Artifact
from qiime2 import Metadata
from qiime2.plugins import diversity

table = Artifact.load('data/moving-pictures-tutorial/table.qza')
phylogeny = Artifact.load('data/moving-pictures-tutorial/rooted-tree.qza')
metadata = Metadata.load('data/moving-pictures-tutorial/sample-metadata.tsv')

rarefaction_result = diversity.visualizers.alpha_rarefaction(table=table, metadata=metadata, phylogeny=phylogeny, max_depth=4000)
rarefaction = rarefaction_result.visualization

api.alpha_rarefaction_plot(rarefaction)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Plotting-QIIME-2-Objects-1C.png')
```


![png](output_39_0.png)


As expected, above gives the same result as using the Visualization file created by the `qiime diversity alpha-rarefaction` command (QIIME 2 CLI).


```python
qzv_file = 'data/moving-pictures-tutorial/alpha-rarefaction.qzv'

api.alpha_rarefaction_plot(qzv_file)

plt.tight_layout()
plt.savefig('images/Dokdo-API/Plotting-QIIME-2-Objects-2C.png')
```


![png](output_41_0.png)


# General Methods <a name="General-Methods"></a>

## get_mf <a name="get_mf"></a>


```python
help(api.get_mf)
```

    Help on function get_mf in module api:
    
    get_mf(metadata)
        This method automatically detects the type of input metadata and converts 
        it to DataFrame object.
        
        Parameters
        ----------
        metadata : str or qiime2.Metadata
            Metadata file or object.
        
        Returns
        -------
        pandas.DataFrame
            DataFrame object containing metadata.
    


This is a simple example.


```python
mf = api.get_mf('data/moving-pictures-tutorial/sample-metadata.tsv')
mf.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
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


```python
help(api.ordinate)
```

    Help on function ordinate in module api:
    
    ordinate(table, metadata=None, where=None, metric='jaccard', phylogeny=None)
        This method wraps multiple QIIME 2 methods to perform ordination and 
        returns Artifact object containing PCoA results.
        
        Under the hood, this method filters the samples (if requested), performs 
        rarefying to the sample with the minimum read depth, computes distance 
        matrix, and then runs PCoA.
        
        Parameters
        ----------
        table : str
            Table file.
        metadata : str or qiime2.Metadata, optional
            Metadata file or object.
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
        qiime2.Artifact
            Artifact object containing PCoA results.
        
        See Also
        --------
        beta_2d_plot
        beta_3d_plot
        
        Notes
        -----
        The resulting Artifact object can be directly used for plotting by the 
        beta_2d_plot() method.
    


Below is a simple example. Note that the default distance metric used is `jaccard`. The resulting object `pcoa` can be directly used for plotting by the `beta_2d_plot` method as shown below.


```python
qza_file = 'data/moving-pictures-tutorial/table.qza'
metadata_file = 'data/moving-pictures-tutorial/sample-metadata.tsv'

pcoa = api.ordinate(qza_file)
api.beta_2d_plot(pcoa, metadata=metadata_file, hue='body-site', artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/ordinate-1C.png')
```

    /opt/anaconda3/envs/qiime2-2020.8/lib/python3.6/site-packages/sklearn/metrics/pairwise.py:1761: DataConversionWarning: Data was converted to boolean for metric jaccard
      warnings.warn(msg, DataConversionWarning)



![png](output_50_1.png)


You can choose a subset of samples.


```python
pcoa = api.ordinate(qza_file, metadata=metadata_file, where="[body-site] IN ('gut', 'left palm')")
api.beta_2d_plot(pcoa, metadata=metadata_file, hue='body-site', artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/ordinate-2C.png')
```

    /opt/anaconda3/envs/qiime2-2020.8/lib/python3.6/site-packages/sklearn/metrics/pairwise.py:1761: DataConversionWarning: Data was converted to boolean for metric jaccard
      warnings.warn(msg, DataConversionWarning)



![png](output_52_1.png)


# Main Plotting Methods <a name="Main-Plotting-Methods"></a>

## read_quality_plot <a name="read_quality_plot"></a>


```python
help(api.read_quality_plot)
```

    Help on function read_quality_plot in module api:
    
    read_quality_plot(demux, strand='forward', ax=None, figsize=None, artist_kwargs=None)
        This method creates a read quality plot.
        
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
            Returns the Axes object with the plot drawn onto it.
        
        Notes
        -----
        Example usage of the q2-demux plugin:
            CLI -> $ qiime demux summarize [OPTIONS]
            API -> from qiime2.plugins.demux.visualizers import summarize
    


Below is a simple example.


```python
qzv_file = 'data/atacama-soil-microbiome-tutorial/demux-subsample.qzv'

fig, [ax1, ax2] = plt.subplots(1, 2)

artist_kwargs1 = dict(title='Forward read')
artist_kwargs2 = dict(title='Reverse read', hide_ylabel=True, hide_yticklabels=True)

api.read_quality_plot(qzv_file, strand='forward', ax=ax1, artist_kwargs=artist_kwargs1)
api.read_quality_plot(qzv_file, strand='reverse', ax=ax2, artist_kwargs=artist_kwargs2)

plt.tight_layout()
plt.savefig('images/Dokdo-API/read_quality_plot-1C.png')
```


![png](output_57_0.png)


## denoising_stats_plot <a name="denoising_stats_plot"></a>


```python
help(api.denoising_stats_plot)
```

    Help on function denoising_stats_plot in module api:
    
    denoising_stats_plot(stats, metadata, where, ax=None, figsize=None, pseudocount=False, order=None, hide_nsizes=False, artist_kwargs=None)
        This method creates a grouped box chart using denoising statistics from 
        the DADA 2 algorithm.
        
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
            Returns the Axes object with the plot drawn onto it.
        
        Notes
        -----
        Example usage of the q2-dada2 plugin:
            CLI -> qiime dada2 denoise-paired [OPTIONS]
            API -> from qiime2.plugins.dada2.methods import denoise_paired
    


Below is a simple example.


```python
qza_file = 'data/atacama-soil-microbiome-tutorial/denoising-stats.qza'
metadata_file = 'data/atacama-soil-microbiome-tutorial/sample-metadata.tsv'

api.denoising_stats_plot(qza_file, metadata_file, 'transect-name', artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/denoising_stats_plot-1C.png')
```


![png](output_61_0.png)


## alpha_rarefaction_plot <a name="alpha_rarefaction_plot"></a>


```python
help(api.alpha_rarefaction_plot)
```

    Help on function alpha_rarefaction_plot in module api:
    
    alpha_rarefaction_plot(rarefaction, hue='sample-id', metric='shannon', ax=None, figsize=None, hue_order=None, artist_kwargs=None)
        This method creates an alpha rarefaction plot.
        
        Parameters
        ----------
        rarefaction : str or qiime2.Visualization
            Visualization file or object from the q2-diversity plugin.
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
        artist_kwargs : dict, optional
            Keyword arguments passed down to the _artist() method.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
        
        Notes
        -----
        Example usage of the q2-diversity plugin:
            CLI -> qiime diversity alpha-rarefaction [OPTIONS]
            API -> from qiime2.plugins.diversity.visualizers import alpha_rarefaction
    


Below is a simple example.


```python
qzv_file = 'data/moving-pictures-tutorial/alpha-rarefaction.qzv'
artist_kwargs = dict(show_legend=True, legend_ncol=5)

api.alpha_rarefaction_plot(qzv_file, figsize=(8, 5), artist_kwargs=artist_kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/alpha_rarefaction_plot-1C.png')
```


![png](output_65_0.png)


We can group the samples by body-site.


```python
artist_kwargs = dict(show_legend=True)

api.alpha_rarefaction_plot(qzv_file, hue='body-site', metric='observed_features', figsize=(8, 5), artist_kwargs=artist_kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/alpha_rarefaction_plot-2C.png')
```


![png](output_67_0.png)


## alpha_diversity_plot


```python
help(api.alpha_diversity_plot)
```

    Help on function alpha_diversity_plot in module api:
    
    alpha_diversity_plot(significance, where, ax=None, figsize=None, add_swarmplot=False, order=None, artist_kwargs=None)
        This method creates an alpha diversity plot.
        
        Parameters
        ----------
        significance : str or qiime2.Visualization
            Visualization file or object from the q2-diversity plugin.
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
        artist_kwargs : dict, optional
            Keyword arguments passed down to the _artist() method.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
        
        Notes
        -----
        Example usage of the q2-diversity plugin:
            CLI -> qiime diversity alpha-group-significance [OPTIONS]
            API -> from qiime2.plugins.diversity.visualizers import alpha_group_significance
    


Below is a simple example.


```python
qzv_file = 'data/moving-pictures-tutorial/faith-pd-group-significance.qzv'

api.alpha_diversity_plot(qzv_file, 'body-site')

plt.tight_layout()
plt.savefig('images/Dokdo-API/alpha_diversity_plot-1C.png')
```


![png](output_71_0.png)


## beta_2d_plot <a name="beta_2d_plot"></a>


```python
help(api.beta_2d_plot)
```

    Help on function beta_2d_plot in module api:
    
    beta_2d_plot(ordination, metadata=None, hue=None, size=None, style=None, s=80, alpha=None, ax=None, figsize=None, hue_order=None, style_order=None, legend_type='brief', artist_kwargs=None)
        This method creates a 2D beta diversity plot.
        
        Parameters
        ----------
        ordination : str or qiime2.Artifact
            Artifact file or object from the q2-diversity plugin.
        metadata : str or qiime2.Metadata, optional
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
        artist_kwargs : dict, optional
            Keyword arguments passed down to the _artist() method.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
        
        See Also
        --------
        ordinate
        beta_3d_plot
        
        Notes
        -----
        Example usage of the q2-diversity plugin:
            CLI -> qiime diversity pcoa [OPTIONS]
            API -> from qiime2.plugins.diversity.methods import pcoa
    


Below is a simple example.


```python
qza_file = 'data/moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza'

api.beta_2d_plot(qza_file)

plt.tight_layout()
plt.savefig('images/Dokdo-API/beta_2d_plot-1C.png')
```


![png](output_75_0.png)


We can color the datapoints with `hue`. We can also change the style of datapoints with `style`. If the variable of interest is numeric, we can use `size` to control the size of datapoints. Finally, we can combine all those groupings.


```python
metadata_file = 'data/moving-pictures-tutorial/sample-metadata.tsv'

fig, [[ax1, ax2], [ax3, ax4]] = plt.subplots(2, 2, figsize=(8, 8))

artist_kwargs1 = dict(show_legend=True, title="hue='body-site'")
artist_kwargs2 = dict(show_legend=True, title="style='subject'")
artist_kwargs3 = dict(show_legend=True, title="size='days-since-experiment-start'")
artist_kwargs4 = dict(title="Combined groupings")

api.beta_2d_plot(qza_file, metadata_file, ax=ax1, hue='body-site', artist_kwargs=artist_kwargs1)
api.beta_2d_plot(qza_file, metadata_file, ax=ax2, style='subject', artist_kwargs=artist_kwargs2)
api.beta_2d_plot(qza_file, metadata_file, ax=ax3, size='days-since-experiment-start', artist_kwargs=artist_kwargs3)
api.beta_2d_plot(qza_file, metadata_file, ax=ax4, hue='body-site', style='subject', size='days-since-experiment-start', artist_kwargs=artist_kwargs4)

plt.tight_layout()
plt.savefig('images/Dokdo-API/beta_2d_plot-2C.png')
```


![png](output_77_0.png)


## beta_3d_plot <a name="beta_3d_plot"></a>


```python
help(api.beta_3d_plot)
```

    Help on function beta_3d_plot in module api:
    
    beta_3d_plot(ordination, metadata, hue=None, azim=-60, elev=30, s=80, ax=None, figsize=None, hue_order=None, artist_kwargs=None)
        This method creates a 3D beta diversity plot.
        
        Parameters
        ----------
        ordination : str or qiime2.Artifact
            Artifact file or object from the q2-diversity plugin.
        metadata : str or qiime2.Metadata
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
        artist_kwargs : dict, optional
            Keyword arguments passed down to the _artist() method.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
        
        See Also
        --------
        ordinate
        beta_2d_plot
        
        Notes
        -----
        Example usage of the q2-diversity plugin:
            CLI -> qiime diversity pcoa [OPTIONS]
            API -> from qiime2.plugins.diversity.methods import pcoa
    


Below is a simple example.


```python
qza_file = 'data/moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza'
metadata_file = 'data/moving-pictures-tutorial/sample-metadata.tsv'

api.beta_3d_plot(qza_file, metadata_file, 'body-site', figsize=(6, 6), artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/beta_3d_plot-1C.png')
```


![png](output_81_0.png)


We can control the camera angle with `elev` and `azim`.


```python
fig = plt.figure(figsize=(12, 6))

ax1 = fig.add_subplot(1, 2, 1, projection='3d')
ax2 = fig.add_subplot(1, 2, 2, projection='3d')

api.beta_3d_plot(qza_file, metadata_file, ax=ax1, hue='body-site', elev=15)
api.beta_3d_plot(qza_file, metadata_file, ax=ax2, hue='body-site', azim=70)

plt.tight_layout()
plt.savefig('images/Dokdo-API/beta_3d_plot-2C.png')
```


![png](output_83_0.png)


## distance_matrix_plot <a name="distance_matrix_plot"></a>


```python
help(api.distance_matrix_plot)
```

    Help on function distance_matrix_plot in module api:
    
    distance_matrix_plot(distance_matrix, bins=100, pairs=None, ax=None, figsize=None, artist_kwargs=None)
        This method creates a histogram from a distance matrix.
        
        Parameters
        ----------
        distance_matrix : str or qiime2.Artifact
            Artifact file or object from the q2-diversity-lib plugin.
        bins : int, optional
            Number of bins to be displayed.
        pairs : list, optional
            List of sample pairs to be shown in red vertical lines.
        ax : matplotlib.axes.Axes, optional
            Axes object to draw the plot onto, otherwise uses the current Axes.
        figsize : tuple, optional
            Width, height in inches. Format: (float, float).
        artist_kwargs : dict, optional
            Keyword arguments passed down to the _artist() method.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
        
        Notes
        -----
        Example usage of the q2-diversity-lib plugin:
            CLI -> qiime diversity-lib jaccard [OPTIONS]
            API -> from qiime2.plugins.diversity_lib.methods import jaccard
    


Below is a simple example.


```python
qza_file = 'data/moving-pictures-tutorial/unweighted_unifrac_distance_matrix.qza'

api.distance_matrix_plot(qza_file)

plt.tight_layout()
plt.savefig('images/Dokdo-API/distance_matrix_plot-1C.png')
```


![png](output_87_0.png)


We can indicate the distance between any two samples on top of the histogram using `pairs`.


```python
api.distance_matrix_plot(qza_file, pairs=[['L1S8', 'L1S57'], ['L2S175', 'L2S204']])

plt.tight_layout()
plt.savefig('images/Dokdo-API/distance_matrix_plot-2C.png')
```


![png](output_89_0.png)


## taxa_abundance_bar_plot <a name="taxa_abundance_bar_plot"></a>


```python
help(api.taxa_abundance_bar_plot)
```

    Help on function taxa_abundance_bar_plot in module api:
    
    taxa_abundance_bar_plot(taxa, metadata=None, level=1, by=None, ax=None, figsize=None, width=0.8, count=0, exclude_samples=None, include_samples=None, exclude_taxa=None, sort_by_names=False, colors=None, label_columns=None, orders=None, sample_names=None, csv_file=None, taxa_names=None, sort_by_mean1=True, sort_by_mean2=True, sort_by_mean3=True, show_others=True, artist_kwargs=None)
        This method creates a taxa abundance plot.
        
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
            Sort taxa by their mean relative abundance before sample filtration.
        sort_by_mean2 : bool, default: True
            Sort taxa by their mean relative abundance after sample filtration by 
            'include_samples' or 'exclude_samples'.
        sort_by_mean3 : bool, default: True
            Sort taxa by their mean relative abundance after sample filtration by 
            'sample_names'.
        show_others : bool, default: True
            Include the 'Others' category.
        artist_kwargs : dict, optional
            Keyword arguments passed down to the _artist() method.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
        
        See Also
        --------
        taxa_abundance_box_plot
        
        Notes
        -----
        Example usage of the q2-taxa plugin:
            CLI -> qiime taxa barplot [OPTIONS]
            API -> from qiime2.plugins.taxa.visualizers import barplot
    


Below is a simple example showing taxonomic abundance at the kingdom level (i.e. `level=1`), which is the default taxonomic rank.


```python
qzv_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'

api.taxa_abundance_bar_plot(qzv_file, figsize=(10, 7), artist_kwargs=dict(show_legend=True))

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-1C.png')
```


![png](output_93_0.png)


We can change the taxonomic rank from kingdom to species by setting `level=7`. Note that I removed `show_legend=True` because otherwise there will be too many taxa to display on the legend.


```python
api.taxa_abundance_bar_plot(qzv_file, figsize=(10, 7), level=7)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-2C.png')
```


![png](output_95_0.png)


We can only show the top seven most abundant species plus 'Others' with `count=8`.


```python
artist_kwargs = dict(show_legend=True, legend_loc='upper left', legend_short=True)
api.taxa_abundance_bar_plot(qzv_file, figsize=(10, 7), level=7, count=8, artist_kwargs=artist_kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-3C.png')
```


![png](output_97_0.png)


We can plot the figure and the legend separately.


```python
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(12, 7), gridspec_kw={'width_ratios': [9, 1]})

artist_kwargs = dict(legend_only=True, legend_loc='upper left', legend_short=True)

api.taxa_abundance_bar_plot(qzv_file, ax=ax1, level=7, count=8)
api.taxa_abundance_bar_plot(qzv_file, ax=ax2, level=7, count=8, artist_kwargs=artist_kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-4C.png')
```


![png](output_99_0.png)


We can sort the samples by the body-site column in metadata with `by=['body-site']`. To check whether the sorting worked properly, we can change the x-axis tick labels to include each sample's body-site with `label_columns`.


```python
artist_kwargs = dict(show_legend=True, legend_loc='upper left', legend_short=True)
api.taxa_abundance_bar_plot(qzv_file,
                            by=['body-site'],
                            label_columns=['body-site', 'sample-id'],
                            figsize=(10, 7),
                            level=7,
                            count=8,
                            artist_kwargs=artist_kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-5C.png')
```


![png](output_101_0.png)


If you want to sort the samples in a certain order instead of ordering numerically or alphabetically, use the `orders` option.


```python
artist_kwargs = dict(show_legend=True, legend_loc='upper left', legend_short=True)

api.taxa_abundance_bar_plot(qzv_file,
                            by=['body-site'],
                            label_columns=['body-site', 'sample-id'],
                            figsize=(10, 7),
                            level=7,
                            count=8,
                            orders={'body-site': ['left palm', 'tongue', 'gut', 'right palm']},
                            artist_kwargs=artist_kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-6C.png')
```


![png](output_103_0.png)


We can only display the 'gut' and 'tongue' samples with `include_samples`.


```python
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(9, 7), gridspec_kw={'width_ratios': [9, 1]})

kwargs = dict(include_samples={'body-site': ['gut', 'tongue']},
              by=['body-site'],
              label_columns=['body-site', 'sample-id'],
              level=7,
              count=8)

artist_kwargs = dict(legend_only=True, legend_loc='upper left', legend_short=True)

api.taxa_abundance_bar_plot(qzv_file, ax=ax1, **kwargs)
api.taxa_abundance_bar_plot(qzv_file, ax=ax2, artist_kwargs=artist_kwargs, **kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-7C.png')
```


![png](output_105_0.png)


We can make multiple bar charts grouped by body-site. When making a grouped bar chart, it's important to include `sort_by_mean2=False` in order to have the same bar colors for the same taxa across different groups.


```python
fig, [ax1, ax2, ax3, ax4, ax5] = plt.subplots(1, 5, figsize=(16, 7), gridspec_kw={'width_ratios': [2, 2, 2, 2, 1]})

kwargs = {'level': 7, 'count': 8, 'sort_by_mean2': False}

artist_kwargs1 = dict(title='gut')
artist_kwargs2 = dict(title='left palm', hide_ylabel=True, hide_yticks=True)
artist_kwargs3 = dict(title='right palm', hide_ylabel=True, hide_yticks=True)
artist_kwargs4 = dict(title='tongue', hide_ylabel=True, hide_yticks=True)
artist_kwargs5 = dict(legend_only=True, legend_loc='upper left', legend_short=True)

api.taxa_abundance_bar_plot(qzv_file, ax=ax1, artist_kwargs=artist_kwargs1, include_samples={'body-site': ['gut']}, **kwargs)
api.taxa_abundance_bar_plot(qzv_file, ax=ax2, artist_kwargs=artist_kwargs2, include_samples={'body-site': ['left palm']}, **kwargs)
api.taxa_abundance_bar_plot(qzv_file, ax=ax3, artist_kwargs=artist_kwargs3, include_samples={'body-site': ['right palm']}, **kwargs)
api.taxa_abundance_bar_plot(qzv_file, ax=ax4, artist_kwargs=artist_kwargs4, include_samples={'body-site': ['tongue']}, **kwargs)
api.taxa_abundance_bar_plot(qzv_file, ax=ax5, artist_kwargs=artist_kwargs5, **kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-8C.png')
```


![png](output_107_0.png)


We can select specific samples with `sample_names`. We can also manually set the x-axis tick labels with `xticklabels`. Finally, you can pick specific colors for the bars.


```python
fig, [ax1, ax2, ax3] = plt.subplots(1, 3, figsize=(10, 5))

kwargs = dict(level=7, count=3, sample_names=['L2S382', 'L4S112'])

artist_kwargs1 = dict(show_legend=True, legend_short=True, legend_loc='upper right', title="sample_names=['L2S382', 'L4S112']")
artist_kwargs2 = dict(show_legend=True, legend_short=True, legend_loc='upper right', title="xticklabels=['A', 'B']", xticklabels=['A', 'B'])
artist_kwargs3 = dict(show_legend=True, legend_short=True, legend_loc='upper right', title="colors=['tab:blue', 'tab:orange', 'tab:gray']")

api.taxa_abundance_bar_plot(qzv_file, ax=ax1, artist_kwargs=artist_kwargs1, **kwargs)
api.taxa_abundance_bar_plot(qzv_file, ax=ax2, artist_kwargs=artist_kwargs2, **kwargs)
api.taxa_abundance_bar_plot(qzv_file, ax=ax3, artist_kwargs=artist_kwargs3, colors=['tab:blue', 'tab:orange', 'tab:gray'], **kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_bar_plot-9C.png')
```


![png](output_109_0.png)


## taxa_abundance_box_plot <a name="taxa_abundance_box_plot"></a>


```python
help(api.taxa_abundance_box_plot)
```

    Help on function taxa_abundance_box_plot in module api:
    
    taxa_abundance_box_plot(taxa, hue=None, hue_order=None, add_datapoints=False, level=1, by=None, ax=None, figsize=None, count=0, exclude_samples=None, include_samples=None, exclude_taxa=None, sort_by_names=False, sample_names=None, csv_file=None, size=5, pseudocount=False, taxa_names=None, brief_xlabels=False, show_means=False, meanprops=None, show_others=True, sort_by_mean=True, artist_kwargs=None)
        This method creates a taxa abundance box plot.
        
        Parameters
        ----------
        taxa : str or qiime2.Visualization
            Visualization file or object from the q2-taxa plugin.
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
        show_others : bool, default: True
            Include the 'Others' category.
        sort_by_mean : bool, default: True
            Sort taxa by their mean relative abundance after sample filtration.
        artist_kwargs : dict, optional
            Keyword arguments passed down to the _artist() method.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
        
        See Also
        --------
        taxa_abundance_bar_plot
        addpairs
        
        Notes
        -----
        Example usage of the q2-taxa plugin:
            CLI -> qiime taxa barplot [OPTIONS]
            API -> from qiime2.plugins.taxa.visualizers import barplot
    


Below is a simple example showing taxonomic abundance at the phylum level (i.e. `level=2`).


```python
qzv_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'

api.taxa_abundance_box_plot(qzv_file, level=2)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_box_plot-1C.png')
```


![png](output_113_0.png)


We can control how many taxa to display with `count`. Also, we can make the x-axis tick labels pretty with `brief_xlabels`. We can manually set the x-axis tick labels with `xticklabels`. Lastly, we can select specific taxa to display with `taxa_names`.


```python
fig, [[ax1, ax2], [ax3, ax4]] = plt.subplots(2, 2, figsize=(10, 10))

kwargs = {'level' : 2}

artist_kwargs1 = dict(title='count=4')
artist_kwargs2 = dict(title='brief_xlabels=True')
artist_kwargs3 = dict(xticklabels=['A', 'B', 'C', 'D'], title="xticklabels=['A', 'B', 'C', 'D']")
artist_kwargs4 = dict(title="taxa_names=[...]")

api.taxa_abundance_box_plot(qzv_file, ax=ax1, count=4, artist_kwargs=artist_kwargs1, **kwargs)
api.taxa_abundance_box_plot(qzv_file, ax=ax2, count=4, brief_xlabels=True, artist_kwargs=artist_kwargs2, **kwargs)
api.taxa_abundance_box_plot(qzv_file, ax=ax3, count=4, artist_kwargs=artist_kwargs3, **kwargs)
api.taxa_abundance_box_plot(qzv_file, ax=ax4, taxa_names=['k__Bacteria;p__Firmicutes', 'k__Bacteria;p__Proteobacteria'], artist_kwargs=artist_kwargs4, **kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_box_plot-2C.png')
```


![png](output_115_0.png)


We can group the boxes by a metadata column with `hue`. For this plot, we will draw the y-axis in log scale with `ylog`. To do this, we actually need to adjust the y-axis limits with `ymin` and `ymax`, and also add a pseudocount of 1 to remove 0s with `pseudocount` (because 0s cannot be shown in log scale). We will also add data points with `add_datapoints=True`.


```python
artist_kwargs = dict(ylog=True, ymin=0.05, ymax=200, show_legend=True)

api.taxa_abundance_box_plot(qzv_file,
                            level=2,
                            figsize=(10, 7),
                            hue='body-site',
                            size=3,
                            count=4,
                            pseudocount=True,
                            add_datapoints=True,
                            artist_kwargs=artist_kwargs)

plt.tight_layout()
plt.savefig('images/Dokdo-API/taxa_abundance_box_plot-3C.png')
```


![png](output_117_0.png)


## ancom_volcano_plot <a name="ancom_volcano_plot"></a>


```python
help(api.ancom_volcano_plot)
```

    Help on function ancom_volcano_plot in module api:
    
    ancom_volcano_plot(ancom, ax=None, figsize=None, artist_kwargs=None)
        This method creates an ANCOM volcano plot.
        
        Parameters
        ----------
        ancom : str
            Visualization file or object from the q2-composition plugin.
        ax : matplotlib.axes.Axes, optional
            Axes object to draw the plot onto, otherwise uses the current Axes.
        figsize : tuple, optional
            Width, height in inches. Format: (float, float).
        artist_kwargs : dict, optional
            Keyword arguments passed down to the _artist() method.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
        
        Notes
        -----
        Example usage of the q2-composition plugin:
            CLI -> qiime composition ancom [OPTIONS]
            API -> from qiime2.plugins.composition.visualizers import ancom
    


Below is a simple example.


```python
api.ancom_volcano_plot('data/moving-pictures-tutorial/ancom-subject.qzv', figsize=(8, 5))

plt.tight_layout()
plt.savefig('images/Dokdo-API/ancom_volcano_plot-1C.png')
```


![png](output_121_0.png)


# Other Plotting Methods <a name="Other-Plotting-Methods"></a>

## addsig <a name="addsig"></a>


```python
help(api.addsig)
```

    Help on function addsig in module api:
    
    addsig(x1, x2, y, t='', h=1.0, lw=1.0, lc='black', tc='black', ax=None, figsize=None)
        This method adds signifiance annotation between two groups in a box plot.
        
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
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
    


Below is a simple example.


```python
ax = api.alpha_diversity_plot('data/moving-pictures-tutorial/faith-pd-group-significance.qzv',
                              'body-site',
                              figsize=(8, 5),
                              artist_kwargs=dict(ymin=0, ymax=25))

api.addsig(0, 1, 20, t='***', ax=ax)
api.addsig(1, 2, 22, t='ns', ax=ax)

plt.tight_layout()
plt.savefig('images/Dokdo-API/addsig-1C.png')
```


![png](output_126_0.png)


## addpairs <a name="addpairs"></a>


```python
help(api.addpairs)
```

    Help on function addpairs in module api:
    
    addpairs(taxon, csv_file, subject, category, group1, group2, p1=-0.2, p2=0.2, ax=None, figsize=None)
        This method adds lines between two groups in a plot generated by the 
        taxa_abundance_box_plot() method.
        
        This method also prints the p-value for Wilcoxon signed-rank test.
        
        Parameters
        ----------
        taxon : str
            Target taxon name.
        csv_file : str
            Path to csv file.
        subject : str
            Column name to indicate pair information.
        category : str
            Column name to be studied.
        group1 : str
            First group in the category column.
        group2 : str
            Second group in the category column.
        p1 : float, default: -0.2
            Start position of the lines.
        p2 : float, default: 0.2
            End position of the lines.
        ax : matplotlib.axes.Axes, optional
            Axes object to draw the plot onto, otherwise uses the current Axes.
        figsize : tuple, optional
            Width, height in inches. Format: (float, float).
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
        
        See Also
        --------
        taxa_abundance_box_plot
    


Below is a simple example where we pretend we only have the samples shown below. We are interested in comparing the relative abundance of Preteobacteria between the left palm and the right palm. We also want to perofrm the comparison in the context of days-since-experiment-start (i.e. paired comparison).


```python
from qiime2 import Metadata

metadata = Metadata.load('data/moving-pictures-tutorial/sample-metadata.tsv')
sample_names = ['L2S240', 'L3S242', 'L2S155', 'L4S63', 'L2S175', 'L3S313', 'L2S204', 'L4S112', 'L2S222', 'L4S137']
metadata = metadata.filter_ids(sample_names)
mf = api.get_mf(metadata)
mf
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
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
    <tr>
      <th>L2S175</th>
      <td>AGCTATCCACGA</td>
      <td>left palm</td>
      <td>2009.0</td>
      <td>2.0</td>
      <td>17.0</td>
      <td>subject-1</td>
      <td>No</td>
      <td>112.0</td>
    </tr>
    <tr>
      <th>L2S204</th>
      <td>ATGCAGCTCAGT</td>
      <td>left palm</td>
      <td>2009.0</td>
      <td>3.0</td>
      <td>17.0</td>
      <td>subject-1</td>
      <td>No</td>
      <td>140.0</td>
    </tr>
    <tr>
      <th>L2S222</th>
      <td>CACGTGACATGT</td>
      <td>left palm</td>
      <td>2009.0</td>
      <td>4.0</td>
      <td>14.0</td>
      <td>subject-1</td>
      <td>No</td>
      <td>168.0</td>
    </tr>
    <tr>
      <th>L3S242</th>
      <td>ACAGTTGCGCGA</td>
      <td>right palm</td>
      <td>2008.0</td>
      <td>10.0</td>
      <td>28.0</td>
      <td>subject-1</td>
      <td>Yes</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>L3S313</th>
      <td>AGTGTCACGGTG</td>
      <td>right palm</td>
      <td>2009.0</td>
      <td>2.0</td>
      <td>17.0</td>
      <td>subject-1</td>
      <td>No</td>
      <td>112.0</td>
    </tr>
    <tr>
      <th>L2S240</th>
      <td>CATATCGCAGTT</td>
      <td>left palm</td>
      <td>2008.0</td>
      <td>10.0</td>
      <td>28.0</td>
      <td>subject-2</td>
      <td>Yes</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>L4S63</th>
      <td>CTCGTGGAGTAG</td>
      <td>right palm</td>
      <td>2009.0</td>
      <td>1.0</td>
      <td>20.0</td>
      <td>subject-2</td>
      <td>No</td>
      <td>84.0</td>
    </tr>
    <tr>
      <th>L4S112</th>
      <td>GCGTTACACACA</td>
      <td>right palm</td>
      <td>2009.0</td>
      <td>3.0</td>
      <td>17.0</td>
      <td>subject-2</td>
      <td>No</td>
      <td>140.0</td>
    </tr>
    <tr>
      <th>L4S137</th>
      <td>GAACTGTATCTC</td>
      <td>right palm</td>
      <td>2009.0</td>
      <td>4.0</td>
      <td>14.0</td>
      <td>subject-2</td>
      <td>No</td>
      <td>168.0</td>
    </tr>
  </tbody>
</table>
</div>




```python
qzv_file = 'data/moving-pictures-tutorial/taxa-bar-plots.qzv'


ax = api.taxa_abundance_box_plot(qzv_file,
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
api.addpairs('k__Bacteria;p__Proteobacteria', 'output/Dokdo-API/addpairs.csv', 'days-since-experiment-start', 'body-site', 'left palm', 'right palm', ax=ax)
api.addsig(-0.2, 0.2, 65, t='p-value = 0.0625', ax=ax)
plt.savefig('images/Dokdo-API/addpairs-1C.png')
```

    0.0625



![png](output_131_1.png)



```python

```
