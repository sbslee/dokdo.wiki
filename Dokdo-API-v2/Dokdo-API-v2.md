```python
import sys
sys.path.append('/Users/seungbeenlee/Desktop/dokdo')
import api
```


```python
import matplotlib.pyplot as plt
%matplotlib inline
```

# taxa_abundance_plot


```python
help(api.taxa_abundance_plot)
```

    Help on function taxa_abundance_plot in module api:
    
    taxa_abundance_plot(taxa, level=1, by=[], figsize=None, ax=None, width=0.8, count=0, exclude_samples={}, exclude_taxa=[], show_legend=False, legend_short=False, legend_loc='best', csv_file=None, sort_by_names=False, colors=[], hide_labels=False, label_columns=[])
        This method creates a taxa abundance plot.
        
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
        figsize : tuple of float, optional
            Width, height in inches.
        ax : matplotlib Axes, optional
            Axes object to draw the plot onto, otherwise uses the current Axes.
        width : float
            The width of the bars.
        count : int, default: 0
            The number of taxa to display. When 0, display all.
        exclude_samples : dict
            Dictionary of column name(s) to list(s) of column value(s) to use to 
            exclude samples.
        exclude_taxa : list
            The taxa names to be excluded when matched. Case insenstivie.
        show_legend : bool, default: False
            Show the legend.
        legend_short : bool
            If true, only display the smallest taxa rank in the legend.
        legend_loc : str
            The location of the legend. Valid options include 'upper right', 
            'upper left', etc. See the 'matplotlib.pyplot.legend' method for 
            the complete list of options.
        csv_file : str, optional
            The path to the csv file.
        sort_by_names : bool
            If true, sort the columns (i.e. species) to be displayed by name.
        colors : list
            The bar colors.
        hide_labels : bool, default: False
            Hide all the x-axis labels.
        label_columns : list
            The column names to be used as the x-axis labels.
    


Below is the simplest example.


```python
api.taxa_abundance_plot('taxa-bar-plots.qzv',
                        figsize=(10, 5),
                        show_legend=True,
                        legend_loc='upper right')
```


![png](Dokdo-API-v2/output_5_0.png)


We can increase the taxonomic rank to species by setting `level=7`.


```python
api.taxa_abundance_plot('taxa-bar-plots.qzv',
                        figsize=(10, 5),
                        level=7)
```


![png](Dokdo-API-v2/output_7_0.png)


We can only display the top eight most abundant species with `count=8`.


```python
api.taxa_abundance_plot('taxa-bar-plots.qzv',
                        figsize=(10, 5),
                        level=7,
                        count=8,
                        show_legend=True,
                        legend_loc='upper right',
                        legend_short=True)
```


![png](Dokdo-API-v2/output_9_0.png)


To sort the samples by body-site, use `by=['body-site']`.


```python
api.taxa_abundance_plot('taxa-bar-plots.qzv',
                        by=['body-site'],
                        figsize=(10, 5),
                        level=7,
                        count=8,
                        show_legend=True,
                        legend_loc='upper right',
                        legend_short=True)
```


![png](Dokdo-API-v2/output_11_0.png)


We can replace the x-axis labels with the `label_columns` option.


```python
api.taxa_abundance_plot('taxa-bar-plots.qzv',
                        label_columns=['body-site'],
                        by=['body-site'],
                        width=0.9,
                        figsize=(10, 5),
                        level=7,
                        count=8,
                        show_legend=True,
                        legend_loc='upper right',
                        legend_short=True)
```


![png](Dokdo-API-v2/output_13_0.png)


We can only display the N and T samples with `exclude_samples={'body-site': ['gut', 'tongue']}`.


```python
api.taxa_abundance_plot('taxa-bar-plots.qzv',
                        exclude_samples={'body-site': ['gut', 'tongue']},
                        label_columns=['body-site'],
                        by=['body-site'],
                        width=0.9,
                        figsize=(10, 5),
                        level=7,
                        count=8,
                        show_legend=True,
                        legend_loc='upper right',
                        legend_short=True)
```


![png](Dokdo-API-v2/output_15_0.png)


We can also control the bar colors with the `colors` option.


```python
api.taxa_abundance_plot('taxa-bar-plots.qzv',
                        colors=['tab:blue', 'tab:orange', 'tab:gray'],
                        exclude_samples={'body-site': ['gut', 'tongue']},
                        label_columns=['body-site'],
                        by=['body-site'],
                        width=0.9,
                        figsize=(10, 5),
                        level=7,
                        count=3,
                        show_legend=True,
                        legend_loc='upper right',
                        legend_short=True)
```


![png](Dokdo-API-v2/output_17_0.png)

