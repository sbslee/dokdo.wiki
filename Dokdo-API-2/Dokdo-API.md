# Table of Contents

* [Introduction](#Introduction)
* [Tips](#Tips)
    * [Controlling Figure Aesthetics](#Controlling-Figure-Aesthetics)
* [General Methods](#General-Methods)
    * [get_mf](#get_mf)
    * [ordinate](#ordinate)
* [Plotting Methods](#Plotting-Methods)
    * [read_quality_plot](#read_quality_plot)
    * [denoising_stats_plot](#denoising_stats_plot)
    * [alpha_rarefaction_plot](#alpha_rarefaction_plot)
    * [alpha_diversity_plot](#alpha_diversity_plot)
    * [beta_2d_plot](#beta_2d_plot)
    * [beta_2d_plot_gallery](#beta_2d_plot_gallery)
    * [beta_3d_plot](#beta_3d_plot)
    * [distance_matrix_plot](#distance_matrix_plot)
    * [taxa_abundance_bar_plot](#taxa_abundance_bar_plot)
    * [taxa_abundance_box_plot](#taxa_abundance_box_plot)
    * [ancom_volcano_plot](#ancom_volcano_plot)

# Introduction <a name="Introduction"></a>

This section describes the Dokdo API, which is designed to be used with Jupyter Notebook in Python. Make sure your notebook is open within a conda environment with QIIME 2.

At the beginning of your notebook, enter the following:


```python
import sys
sys.path.append('/Users/seungbeenlee/Desktop/dokdo')
import api
```

If you are planning to make plots with the Dokdo API, add:


```python
import matplotlib.pyplot as plt
%matplotlib inline
```

You should have the `matplotlib` package already installed in your environment because it is included in QIIME 2. With the magic function `%matplotlib inline`, the output of plotting methods will be displayed inline within Jupyter Notebook.

# Tips <a name="Tips"></a>

## Controlling Figure Aesthetics <a name="Controlling-Figure-Aesthetics"></a>

At this point, you are ready to make some pretty plots. Below I will show an example plot using the `denoising_stats_plot` method.


```python
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(7, 5))
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13aa1b278>




![png](output_9_1.png)


To make plots even more attractive, you can change the figure style.


```python
import seaborn as sns

with sns.axes_style('darkgrid'):
    api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                             'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                             'transect-name',
                             figsize=(7, 5))
```


![png](output_11_0.png)


Similar to `matplotlib`, the `seaborn` package should have been already installed with QIIME 2. I heavily use `seaborn` in Dokdo for plotting, and personally plots look way better with extra styling.


If you are coming from the world of the R software, you may find the `ggplot` style more soothing for your eyes.


```python
import matplotlib.pyplot as plt

with plt.style.context('ggplot'):
    api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                             'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                             'transect-name',
                             figsize=(7, 5))
```


![png](output_13_0.png)


Note that in both cases, the styling is set locally. If you are planning to make many plots and if you want to set the style for all of them (i.e. globally), use the following:


```python
import seaborn as sns
sns.set()

# import matplotlib.pyplot as plt
# plt.style.use('ggplot')
```

Finally, if you want to turn off the styling at any point after setting it globally, use the following:


```python
# import matplotlib
# matplotlib.rc_file_defaults()
```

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
        metadata : str or qiime2.metadata.metadata.Metadata
            Metadata file or object.
        
        Returns
        -------
        pandas.DataFrame
            DataFrame object containing metadata.
    


This is a simple example.


```python
mf = api.get_mf('moving-pictures-tutorial/sample-metadata.tsv')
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
    


Below is a simple examples. Note that the default distance metric used is 'jaccard'.


```python
pcoa = api.ordinate('moving-pictures-tutorial/table.qza')
api.beta_2d_plot(pcoa,
                 metadata='moving-pictures-tutorial/sample-metadata.tsv',
                 hue='body-site',
                 show_legend=True)
```

    /opt/anaconda3/envs/qiime2-2020.8/lib/python3.6/site-packages/sklearn/metrics/pairwise.py:1761: DataConversionWarning: Data was converted to boolean for metric jaccard
      warnings.warn(msg, DataConversionWarning)





    <matplotlib.axes._subplots.AxesSubplot at 0x13ac53080>




![png](output_26_2.png)


You can choose a subset of samples. 


```python
pcoa = api.ordinate('moving-pictures-tutorial/table.qza',
                    metadata='moving-pictures-tutorial/sample-metadata.tsv',
                    where="[body-site] IN ('gut', 'left palm')")
api.beta_2d_plot(pcoa,
                 metadata='moving-pictures-tutorial/sample-metadata.tsv',
                 hue='body-site',
                 show_legend=True)
```

    /opt/anaconda3/envs/qiime2-2020.8/lib/python3.6/site-packages/sklearn/metrics/pairwise.py:1761: DataConversionWarning: Data was converted to boolean for metric jaccard
      warnings.warn(msg, DataConversionWarning)





    <matplotlib.axes._subplots.AxesSubplot at 0x13a99dc88>




![png](output_28_2.png)


# Plotting Methods <a name="Plotting-Methods"></a>

## read_quality_plot <a name="read_quality_plot"></a>


```python
help(api.read_quality_plot)
```

    Help on function read_quality_plot in module api:
    
    read_quality_plot(demux, strand='forward', ax=None, figsize=None)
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
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
    


Below is a simple example.


```python
fig, [ax1, ax2] = plt.subplots(1, 2, figsize=(10, 6))

api.read_quality_plot('atacama-soil-microbiome-tutorial/demux-subsample.qzv', 'forward', ax=ax1)
api.read_quality_plot('atacama-soil-microbiome-tutorial/demux-subsample.qzv', 'reverse', ax=ax2)
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13a7c87f0>




![png](output_33_1.png)


## denoising_stats_plot <a name="denoising_stats_plot"></a>


```python
help(api.denoising_stats_plot)
```

    Help on function denoising_stats_plot in module api:
    
    denoising_stats_plot(stats, metadata, where, ax=None, figsize=None, log_scale=False, ylimits=None, order=None, hide_nsizes=False)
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
        log_scale : bool, default: False
            Draw the y-axis in log scale.
        ylimits : list, optional
            Y-axis limits. Format: [float, float].
        order : list, optional
            Order to plot the categorical levels in.
        hide_nsizes : bool, default: False
            Hide sample size from x-axis labels.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
    


Below is a simple example.


```python
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(7, 5))
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13cb3a8d0>




![png](output_37_1.png)


You can draw the y-axis in log scale instead.


```python
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(7, 5),
                         log_scale=True)
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13cb142b0>




![png](output_39_1.png)


You can change the y-axis limits.


```python
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(7, 5),
                         log_scale=True,
                         ylimits=[1E1, 1E4])
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13cddb080>




![png](output_41_1.png)


You can specify the order of x-axis labels.


```python
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(7, 5),
                         log_scale=True,
                         ylimits=[1E1, 1E4],
                         order=['Yungay', 'Baquedano'])
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13cbaf278>




![png](output_43_1.png)


You can hide the sample sizes.


```python
api.denoising_stats_plot('atacama-soil-microbiome-tutorial/denoising-stats.qza',
                         'atacama-soil-microbiome-tutorial/sample-metadata.tsv',
                         'transect-name',
                         figsize=(7, 5),
                         log_scale=True,
                         ylimits=[1E1, 1E4],
                         order=['Yungay', 'Baquedano'],
                         hide_nsizes=True)
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13d311e80>




![png](output_45_1.png)


## alpha_rarefaction_plot <a name="alpha_rarefaction_plot"></a>


```python
help(api.alpha_rarefaction_plot)
```

    Help on function alpha_rarefaction_plot in module api:
    
    alpha_rarefaction_plot(rarefaction, hue='sample-id', metric='shannon', ax=None, figsize=None, show_legend=False, legend_loc='best', legend_ncol=1, hue_order=None, **kwargs)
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
        hue_order : list, optional
            Specify the order of categorical levels of the 'hue' semantic.
        kwargs : dict, optional
            Other keyword arguments passed down to matplotlib.axes.Axes.scatter.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
    


Below is a simple example.


```python
api.alpha_rarefaction_plot('moving-pictures-tutorial/alpha-rarefaction.qzv',
                           figsize=(9, 7),
                           show_legend=True,
                           legend_ncol=5)
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13d7cab00>




![png](output_49_1.png)


We can use observed ASV frequencies as the y-axis instead of Shannon Index with `metric='observed_features'`.


```python
api.alpha_rarefaction_plot('moving-pictures-tutorial/alpha-rarefaction.qzv',
                           metric='observed_features',
                           figsize=(9, 7))
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13da52b00>




![png](output_51_1.png)


We can also group the samples by body-site.


```python
api.alpha_rarefaction_plot('moving-pictures-tutorial/alpha-rarefaction.qzv',
                           hue='body-site',
                           metric='observed_features',
                           figsize=(9, 7),
                           show_legend=True)
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13dd7ae80>




![png](output_53_1.png)


If you used the QIIME 2 API to perform alpha rarefaction, you can directly supply the Visualization object (`rarefaction`) as shown below. Click [here](QIIME-2-CLI#alpha-rarefaction-) to learn how to create such Visualization objects.


```python
from qiime2 import Visualization

rarefaction = Visualization.load('moving-pictures-tutorial/alpha-rarefaction.qzv')

api.alpha_rarefaction_plot(rarefaction,
                           hue='body-site',
                           metric='observed_features',
                           figsize=(9, 7),
                           show_legend=True)
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13e07d240>




![png](output_55_1.png)


## alpha_diversity_plot


```python
help(api.alpha_diversity_plot)
```

    Help on function alpha_diversity_plot in module api:
    
    alpha_diversity_plot(significance, where, ax=None, figsize=None, add_swarmplot=False, order=None)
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
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
    


Below is a simple example.


```python
api.alpha_diversity_plot('moving-pictures-tutorial/faith-pd-group-significance.qzv',
                         'body-site',
                         figsize=(8, 5))
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13dda9198>




![png](output_59_1.png)


You can specify the order of x-axis labels.


```python
api.alpha_diversity_plot('moving-pictures-tutorial/faith-pd-group-significance.qzv',
                         'body-site',
                         figsize=(8, 5),
                         order=['left palm', 'right palm', 'gut', 'tongue'])
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13e1a65f8>




![png](output_61_1.png)


## beta_2d_plot <a name="beta_2d_plot"></a>


```python
help(api.beta_2d_plot)
```

    Help on function beta_2d_plot in module api:
    
    beta_2d_plot(ordination, metadata=None, hue=None, size=None, style=None, s=80, alpha=None, ax=None, figsize=None, show_legend=False, legend_loc='best', title=None, hue_order=None, style_order=None, legend_ncol=1, legend_type='brief', **kwargs)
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
        title : str, optional
            Plot title.
        hue_order : list, optional
            Specify the order of categorical levels of the 'hue' semantic.
        style_order : list, optional
            Specify the order of categorical levels of the 'style' semantic.
        legend_ncol : int, default: 1
            The number of columns that the legend has.
        legend_type : str, default: 'brief'
            Legend type as in seaborn.scatterplot ('brief' or 'full').
        kwargs : dict, optional
            Other keyword arguments passed down to matplotlib.axes.Axes.scatter.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
    


Below is a simple example.


```python
api.beta_2d_plot('moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza',
                 'moving-pictures-tutorial/sample-metadata.tsv',
                 hue='body-site',
                 figsize=(8, 8),
                 show_legend=True,
                 legend_loc='upper left')
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13e25eba8>




![png](output_65_1.png)


We can simultaneously group the data points by `body-site` and `subject`.


```python
api.beta_2d_plot('moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza',
                 'moving-pictures-tutorial/sample-metadata.tsv',
                 hue='body-site',
                 style='subject',
                 figsize=(8, 8),
                 show_legend=True,
                 legend_loc='upper left')
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13e249470>




![png](output_67_1.png)


We can add one more grouping by `days-since-experiment-start`.


```python
api.beta_2d_plot('moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza',
                 'moving-pictures-tutorial/sample-metadata.tsv',
                 hue='body-site',
                 style='subject',
                 size='days-since-experiment-start',
                 figsize=(8, 8),
                 show_legend=True,
                 legend_loc='upper left')
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13ddb50f0>




![png](output_69_1.png)


If you used the QIIME 2 API to perform ordination, you can directly supply the Artifact object (`pcoa`) as shown below. Click [here](QIIME-2-API#visualize-ordination-) to learn how to create such Artifact objects.


```python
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




    <matplotlib.axes._subplots.AxesSubplot at 0x13e399e48>




![png](output_71_1.png)


## beta_2d_plot_gallery <a name="beta_2d_plot_gallery"></a>


```python
help(api.beta_2d_plot_gallery)
```

    Help on function beta_2d_plot_gallery in module api:
    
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
    


Below is a simple example. Since there are only eight variables in the metadata, we will reuse these variables multiple times in order to pretend a situation where there are a large number of variables to be tested.


```python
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
                         'dokdo-api-outputs/beta_2d_plot_gallery',
                         targets,
                         figsize=(16, 12))
```

    Figure saved to: dokdo-api-outputs/beta_2d_plot_gallery-0.png
    Figure saved to: dokdo-api-outputs/beta_2d_plot_gallery-1.png
    Figure saved to: dokdo-api-outputs/beta_2d_plot_gallery-2.png



![png](output_75_1.png)



![png](output_75_2.png)



![png](output_75_3.png)


To give:

```
Figure saved to: dokdo-api-outputs/beta_2d_plot_gallery-0.png
Figure saved to: dokdo-api-outputs/beta_2d_plot_gallery-1.png
Figure saved to: dokdo-api-outputs/beta_2d_plot_gallery-2.png
```

## beta_3d_plot <a name="beta_3d_plot"></a>


```python
help(api.beta_3d_plot)
```

    Help on function beta_3d_plot in module api:
    
    beta_3d_plot(ordination, metadata, hue=None, azim=-60, elev=30, s=80, ax=None, figsize=None, show_legend=False, legend_loc='best', hue_order=None, **kwargs)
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
        kwargs : dict, optional
            Other keyword arguments passed down to matplotlib.axes.Axes.scatter.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
    


Below is a simple example.


```python
api.beta_3d_plot('moving-pictures-tutorial/unweighted_unifrac_pcoa_results.qza',
                 'moving-pictures-tutorial/sample-metadata.tsv',
                 'body-site',
                 figsize=(8, 8),
                 show_legend=True,
                 azim=60)
```




    <matplotlib.axes._subplots.Axes3DSubplot at 0x14025c240>




![png](output_80_1.png)


## distance_matrix_plot <a name="distance_matrix_plot"></a>


```python
help(api.distance_matrix_plot)
```

    Help on function distance_matrix_plot in module api:
    
    distance_matrix_plot(distance_matrix, bins=100, pairs=None, ax=None, figsize=None)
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
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
    


Below is a simple example.


```python
api.distance_matrix_plot('moving-pictures-tutorial/unweighted_unifrac_distance_matrix.qza',
                         figsize=(6, 4))
```




    <matplotlib.axes._subplots.AxesSubplot at 0x13dd6ceb8>




![png](output_84_1.png)


We can display the distance between any two samples on top of the histogram using `pairs`. 


```python
api.distance_matrix_plot('moving-pictures-tutorial/unweighted_unifrac_distance_matrix.qza',
                         figsize=(6, 4),
                         pairs=[['L1S8', 'L1S57'], ['L2S175', 'L2S204']])
```




    <matplotlib.axes._subplots.AxesSubplot at 0x140f54748>




![png](output_86_1.png)


If you used the QIIME 2 API to perform distance matrix computation, you can directly supply the Artifact object (`distance_matrix`) as shown below. Click [here](QIIME-2-API#compute-distance-matrix-) to learn how to create such Artifact objects.


```python
from qiime2 import Artifact

distance_matrix = Artifact.load('moving-pictures-tutorial/jaccard_distance_matrix.qza')

api.distance_matrix_plot(distance_matrix,
                         figsize=(6, 4),
                         pairs=[['L1S8', 'L1S57'], ['L2S175', 'L2S204']])
```




    <matplotlib.axes._subplots.AxesSubplot at 0x1410b85f8>




![png](output_88_1.png)


## taxa_abundance_bar_plot <a name="taxa_abundance_bar_plot"></a>


```python
help(api.taxa_abundance_bar_plot)
```

    Help on function taxa_abundance_bar_plot in module api:
    
    taxa_abundance_bar_plot(taxa, metadata=None, level=1, by=[], ax=None, figsize=None, width=0.8, count=0, exclude_samples=None, include_samples=None, exclude_taxa=[], show_legend=False, legend_short=False, legend_loc='best', sort_by_names=False, colors=[], hide_xlabels=False, hide_ylabels=False, label_columns=[], orders={}, sample_names=[], csv_file=None, xlabels=None, taxa_names=None, title=None, sort_by_mean1=True, sort_by_mean2=True, **kwargs)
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
        sort_by_names : bool
            If true, sort the columns (i.e. species) to be displayed by name.
        colors : list
            The bar colors.
        hide_xlabels : bool, default: False
            Hide all the x-axis labels.
        hide_ylabels : bool, default: False
            Hide all the y-axis labels.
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
        title : str, optional
            Plot title.
        sort_by_mean1 : bool, default: True
            Sort taxa by their mean abundance before sample filtration.
        sort_by_mean2 : bool, default: True
            Sort taxa by their mean abundance after sample filtration.
        kwargs : dict, optional
            Additional keyword arguments are documented in DataFrame.plot.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
    


Below is a simple example.


```python
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            figsize=(10, 5),
                            show_legend=True,
                            legend_loc='upper right')
```




    <matplotlib.axes._subplots.AxesSubplot at 0x1412afc18>




![png](output_92_1.png)


We can increase the taxonomic rank to species by setting `level=7`.


```python
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            figsize=(10, 5),
                            level=7)
```




    <matplotlib.axes._subplots.AxesSubplot at 0x1410a3160>




![png](output_94_1.png)


We can only display the top eight most abundant species with `count=8`.


```python
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            figsize=(10, 5),
                            level=7,
                            count=8,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True)
```




    <matplotlib.axes._subplots.AxesSubplot at 0x1480852b0>




![png](output_96_1.png)


To sort the samples by body-site, use `by=['body-site']`.


```python
api.taxa_abundance_bar_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            by=['body-site'],
                            figsize=(10, 5),
                            level=7,
                            count=8,
                            show_legend=True,
                            legend_loc='upper right',
                            legend_short=True)
```




    <matplotlib.axes._subplots.AxesSubplot at 0x148b59f98>




![png](output_98_1.png)


We can change the x-axis labels to include sample metadata with the `label_columns` option.


```python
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




    <matplotlib.axes._subplots.AxesSubplot at 0x148c92cf8>




![png](output_100_1.png)


If you want to sort the samples in a certain order instead of ordering numerically or alphabetically, use the `orders` option.


```python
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




    <matplotlib.axes._subplots.AxesSubplot at 0x149e5f630>




![png](output_102_1.png)


We can only display the 'gut' and 'tongue' samples with `exclude_samples={'body-site': ['gut', 'tongue']}`.


```python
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




    <matplotlib.axes._subplots.AxesSubplot at 0x14a390b70>




![png](output_104_1.png)


We can also control the bar colors with the `colors` option.


```python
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




    <matplotlib.axes._subplots.AxesSubplot at 0x14a3e7a90>




![png](output_106_1.png)


If you only want to include specific samples, use the `sample_names` option.


```python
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




    <matplotlib.axes._subplots.AxesSubplot at 0x14a675198>




![png](output_108_1.png)


You can change the x-labels.


```python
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




    <matplotlib.axes._subplots.AxesSubplot at 0x14ad2f668>




![png](output_110_1.png)


## taxa_abundance_box_plot <a name="taxa_abundance_box_plot"></a>


```python
help(api.taxa_abundance_box_plot)
```

    Help on function taxa_abundance_box_plot in module api:
    
    taxa_abundance_box_plot(taxa, level=1, by=[], ax=None, figsize=None, width=0.8, count=0, exclude_samples=None, include_samples=None, exclude_taxa=[], show_legend=False, legend_short=False, legend_loc='best', sort_by_names=False, colors=[], hide_xlabels=False, hide_ylabels=False, label_columns=[], orders={}, sample_names=[], csv_file=None, size=5, xlabels=None, log_scale=False, taxa_names=None, ylimits=None, title=None)
        This method creates a taxa abundance box plot.
        
        The y-axis can be drawn at log scale with the 'log_scale' option, in 
        which case a pseudocount of 1 will be added to remove 0 values.
        
        Parameters
        ----------
        taxa : str
            Path to the visualization file from the 'qiime taxa barplot'.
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
        sort_by_names : bool
            If true, sort the columns (i.e. species) to be displayed by name.
        colors : list
            The bar colors.
        hide_xlabels : bool, default: False
            Hide all the x-axis labels.
        hide_ylabels : bool, default: False
            Hide all the y-axis labels.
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
        size : float, default: 5.0
            Radius of the markers, in points.
        xlabels : list, optional
            List of the x-axis labels.
        log_scale : bool, default: False
            Draw the y-axis in log scale.
        taxa_names : list, optional
            List of taxa names to be displayed.
        ylimits : list, optional
            Y-axis limits. Format: [float, float].
        title : str, optional
            Plot title.
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
    


Below is a simple example.


```python
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5),
                            size=3)
```




    <matplotlib.axes._subplots.AxesSubplot at 0x14aca6c88>




![png](output_114_1.png)


You can control how many taxa to display.


```python
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5),
                            size=3,
                            count=8)
```




    <matplotlib.axes._subplots.AxesSubplot at 0x14b0bbba8>




![png](output_116_1.png)


You can change the x-labels.


```python
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5),
                            size=3,
                            count=8,
                            xlabels=['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'])
```




    <matplotlib.axes._subplots.AxesSubplot at 0x14b2e2240>




![png](output_118_1.png)


You can change the y-axis limits.


```python
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5),
                            size=3,
                            count=8,
                            xlabels=['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'],
                            ylimits=[0, 100])
```




    <matplotlib.axes._subplots.AxesSubplot at 0x14b61bcf8>




![png](output_120_1.png)


You can draw the y-axis in log scale instead.


```python
api.taxa_abundance_box_plot('moving-pictures-tutorial/taxa-bar-plots.qzv',
                            level=2,
                            figsize=(10, 5),
                            size=3,
                            count=8,
                            xlabels=['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'],
                            log_scale=True,
                            ylimits=[0.009, 120])
```




    <matplotlib.axes._subplots.AxesSubplot at 0x14b739940>




![png](output_122_1.png)


## ancom_volcano_plot


```python
help(api.ancom_volcano_plot)
```

    Help on function ancom_volcano_plot in module api:
    
    ancom_volcano_plot(ancom, ax=None, figsize=None)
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
        
        Returns
        -------
        matplotlib.axes.Axes
            Returns the Axes object with the plot drawn onto it.
    


Below is a simple example.


```python
api.ancom_volcano_plot('moving-pictures-tutorial/ancom-subject.qzv',
                       figsize=(8, 5))
```




    <matplotlib.axes._subplots.AxesSubplot at 0x14bb2d860>




![png](output_126_1.png)



```python

```
