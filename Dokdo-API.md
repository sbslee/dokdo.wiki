# Table of Contents

* [Introduction](#Introduction)
* [Setup](#Setup)
* [alpha_diversity_plot](#alpha_diversity_plot)

# Introduction

This section describes Dokdo API, which is designed to be used with Jupyter Notebook.

# Setup <a name="Setup"></a>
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

# alpha_diversity_plot <a name="alpha_diversity_plot"></a>

```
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
```