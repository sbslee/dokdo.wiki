# Introduction
This section describes Dokdo API, which is designed to be used with Jupyter Notebook.

# Setup
At the beginning of your Jupyter Notebook, enter the following:

```
import sys
sys.path.append("/path/to/dokdo")
import api
```

If you are planning to make plots with Dokdo API, add:

```
import matplotlib.pyplot as plt
%matplotlib inline
```

# Dokdo API

The following documentation can be created by entering ```help(api)``` within Jupyter Notebook.

```
Help on module api:

NAME
    api

FUNCTIONS
    alpha_diversity_plot(significance, where, ax=None)
        This method creates an alpha diversity plot.
        
        Parameters
        ----------
        significance : str
            Path to the visualization file from the 'qiime diversity 
            alpha-group-significance' command.
        where : str
            Column name to be used for the x-axis.
        ax : matplotlib Axes, optional
            Axes object to draw the plot onto, otherwise uses the current Axes.
        
        Example
        -------
        api.alpha_diversity_plot('shannon_group-significance.qzv', 'Site')
    
    alpha_rarefaction_plot(rarefaction, where, metric='shannon', ax=None)
        This method creates an alpha rarefaction plot.
        
        Parameters
        ----------
        rarefaction : str
            Path to the visualization file from the 'qiime diversity 
            alpha-rarefaction' command.
        where : str
            Column name of the sample metadata.
        metric : str, optional [default: 'shannon']
            Desired diversity metric to be displayed (either 'observed_features', 
            'faith_pd' or 'shannon').
        ax : matplotlib Axes, optional
            Axes object to draw the plot onto, otherwise uses the current Axes.
        
        Example
        -------
        api.alpha_rarefaction_plot('alpha-rarefaction.qzv', 'Site', 
                                   metric='observed_features')
    
    ancom_volcano_plot(ancom, ax=None)
        This method creates an ANCOM volcano plot.
        
        Parameters
        ----------
        ancom : str
            Path to the visualization file from the 'qiime composition ancom' 
            command.
        ax : matplotlib Axes, optional
            Axes object to draw the plot onto, otherwise uses the current Axes.
        
        Example
        -------
        api.ancom_volcano_plot('ancom-Site.qzv')
    
    read_quality_plot(demux, strand='forward', ax=None)
        This method creates a read quality plot.
        
        Parameters
        ----------
        demux : str
            Path to the visualization file from the 'qiime demux summarize' 
            command.
        strand : str, optional [default: 'forward']
            Read strand to be displayed (either 'forward' or 'reverse').
        ax : matplotlib Axes, optional
            Axes object to draw the plot onto, otherwise uses the current Axes.
        
        Example
        -------
        api.read_quality_plot('demux.qzv', 'reverse')
    
    taxa_abundance_plot(taxa, level=1, by=[], ax=None)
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
        ax : matplotlib Axes, optional
            Axes object to draw the plot onto, otherwise uses the current Axes.
        
        Example
        -------
        api.taxa_abundance_plot('taxa-bar-plots.qzv', level=3,
                                by=['Site', 'index'])

FILE
    /Users/seungbeenlee/Desktop/dokdo/api.py
```