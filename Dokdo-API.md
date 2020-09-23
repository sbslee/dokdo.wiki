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
    
    read_quality_plot(demux, strand, ax=None)
        This method creates a read quality plot.
        
        Parameters
        ----------
        demux : str
            Path to the visualization file from the 'qiime demux summarize' 
            command.
        strand : str
            Read strand to be displayed (either 'forward' or 'reverse').
        ax : matplotlib Axes, optional
            Axes object to draw the plot onto, otherwise uses the current Axes.
        
        Example
        -------
        api.read_quality_plot('demux.qzv', 'reverse')

FILE
    /Users/seungbeenlee/Desktop/dokdo/api.py
```