# Table of Contents
* [Introduction](#Introduction)
* [Getting Started](#Getting-Started)
* [Package Purpose](#Package-Purpose)
* [Replicating the Examples](#Replicating-the-Examples)










# Introduction <a name="Introduction"></a>

Welcome to the Wiki page for Dokdo! Dokdo is a super lightweight Python package for microbiome sequencing analysis, which can be used as a command line tool and as a Python module. Dokdo is designed to be used with [QIIME 2](https://qiime2.org/), a powerful community-developed platform for microbiome bioinformatics. Similar to QIIME 2, Dokdo can  be used with both command line interface (CLI) and application programming interface (API). Visit the [Dokdo CLI](Dokdo-CLI) and [Dokdo API](Dokdo-API) pages in the sidebar for more details. You can also click the [QIIME 2 CLI](QIIME-2-CLI) and [QIIME 2 API](QIIME-2-API) pages for my explanation of commonly used QIIME 2 utilities. The [Useful Information](Useful-Information) page contains some of the most basic concepts in microbiome bioinformatics, which could be informative for beginners. Finally, the [Pipeline](Pipeline) page layouts a sequence of Dokdo and QIIME 2 actions that I use to process and analyze data from the 16S rRNA amplicon sequencing.










# Getting Started <a name="Getting-Started"></a>

To install Dokdo, enter the following in your terminal:

```
$ git clone https://github.com/sbslee/dokdo
$ cd dokdo
$ pip install .
```

Dokdo is built with the QIIME 2 API, so it must be run in an environment where QIIME 2 is already installed. For example, if you use the [Anaconda](https://www.anaconda.com/) distribution, activate your conda environment with QIIME 2 before using Dokdo. This can be done in Terminal with the following:

```
$ conda activate <your_environment_name>
```

Alternatively, you can use [Anaconda Navigator](https://docs.anaconda.com/anaconda/navigator/) which is the desktop graphical user interface (GUI) for Anaconda: Anaconda Navigator > Environments > Your Environment Name > Open with Jupyter Notebook.










# Package Purpose <a name="Package-Purpose"></a>

QIIME 2 is one of the most well-documented and easy-to-use tools I have ever worked with. There is no doubt that QIIME 2 is superb for beginners to get started with microbiome bioinformatics. I also love the QIIME 2 community which is supportive and respectful to one another. If you haven't visited [QIIME 2 Forum](https://forum.qiime2.org/) yet, I strongly invite you to go there and explore the endless abyss of microbiome-analysis knowledge! You will also find me and my posts there. That being said, I wrote the Dokdo package to:

1. **Dynamically create publication-quality figures with [Jupyter Notebook](https://jupyter.org/) using output files/instances from QIIME 2 (Dokdo API).** QIIME 2 already provides high-quality, interactive figures via Visualizations (e.g. `.qzv` files) and [QIIME 2 View](https://view.qiime2.org/). Visualizations are excellent at allowing users to interactively explore the data; however, they are not optimized for presentation (e.g. PowerPoint or publication) due to the lack of options to control various aspects of a figure (size, legend, labels, etc.). Moreover, once created, those visualizations cannot be modified, for example, to make a subset of the samples (e.g. a taxonomic bar plot). Therefore, the user would have to go way back to perform sample filtration, redo the analysis, and create a new visualization again, which can be burdensome and time-consuming. Finally, some visualizations simply do not support the user to download a given figure (e.g. an alpha rarefaction plot). With the Dokdo API, the user can directly manipulate a given visualization to make necessary figures. At this point, let me be very clear: I’m not saying QIIME 2 Visualizations should be able to do all the things I mentioned above. I would say it’s actually better QIIME 2 doesn’t do those because then its code can stay simple and focused on the method’s core functionality. That's what programs like Dokdo are for!

2. **Create convenience or pipeline commands that combine several QIIME 2 methods (Dokdo CLI).** For example, the `make_manifest` command in the Dokdo CLI automatically creates a manifest file that can be used by QIIME 2 from a directory containing FASTQ files. Another example is the `summarize` command which extracts summary statistics from a feature table so the user does not have to create a Visualization file just to get simple statistics.










# Replicating the Examples <a name="Replicating-the-Examples"></a>

If you wish to replicate the examples, simply clone the Wiki repository where you will find all the code and datasets.

```
$ git clone https://github.com/sbslee/dokdo.wiki
```

Note that some of the datasets were downloaded from publicly available QIIME 2 tutorials, including [Moving Pictures](https://docs.qiime2.org/2020.8/tutorials/moving-pictures/) and [Atacama soil microbiome](https://docs.qiime2.org/2020.8/tutorials/atacama-soils/).
