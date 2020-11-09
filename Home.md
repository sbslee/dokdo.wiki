# Table of Contents
* [Introduction](#Introduction)
* [Main Pages](#Main-Pages)
* [Requirements](#Requirements)
    * [Dokdo Installation](#Dokdo-Installation)
    * [QIIME 2 Environment](#QIIME-2-Environment)
* [Package Purpose](#Package-Purpose)
* [Package Name](#Package-Name)
* [Replicating the Examples](#Replicating-the-Examples)










# Introduction <a name="Introduction"></a>

Welcome to the Wiki page for Dokdo!

Dokdo is a lightweight Python package for microbiome sequencing analysis, which can be used as a command line tool and as a Python module. Dokdo is designed to be used with [QIIME 2](https://qiime2.org/), a powerful community-developed platform for microbiome bioinformatics.

Similar to QIIME 2, Dokdo can also be used with both command line interface (CLI) and application programming interface (API). Visit the 'Dokdo CLI' and 'Dokdo API' pages in the sidebar for more details. You can also click the 'QIIME 2 CLI' and 'QIIME 2 API' pages for my explanation of the commonly used QIIME 2 utilities. The 'Useful Information' page contains some of the most basic concepts in microbiome bioinformatics, which could be informative for beginners. Finally, click the 'Common Issues' page for common technical issues related to QIIME 2 and their solutions.










# Main Pages <a name="Main-Pages"></a>

* [Useful Information](Useful-Information)

* [Dokdo CLI](Dokdo-CLI)

* [Dokdo API](Dokdo-API)

* [QIIME 2 CLI](QIIME-2-CLI)

* [QIIME 2 API](QIIME-2-API)

* [Common Issues](Common-Issues)










# Requirements <a name="Requirements"></a>

## Dokdo Installation <a name="Dokdo-Installation"></a>

No installation is necessary. Simply clone the Dokdo repository and off you go!

```
$ git clone https://github.com/sbslee/dokdo
```

## QIIME 2 Environment <a name="QIIME-2-Environment"></a>

Since Dokdo is built with the QIIME 2 API, it must be run in an environment where QIIME 2 is already installed. If you are using the [Anaconda](https://www.anaconda.com/) distribution, for example, activate your conda environment with QIIME 2 before using Dokdo. This can be done in Terminal with the following command.

```
$ conda activate <environment_name>
```

Alternatively, you can use [Anaconda Navigator](https://docs.anaconda.com/anaconda/navigator/) which is the desktop graphical user interface (GUI) for Anaconda: `Anaconda Navigator` > `Environments` > `<environment_name>` > `Open with Jupyter Notebook`.










# Package Purpose <a name="Package-Purpose"></a>

QIIME 2 is one of the most well-documented and easy-to-use tools I have worked with. I also love the QIIME 2 community which is supportive and respectful to one another. For these reasons, there is no doubt that QIIME 2 is superb for beginners to get started with microbiome bioinformatics.

That being said, I wrote the Dokdo package for advanced QIIME 2 users to:

1. Make publication-quality figures in [Jupyter Notebook](https://jupyter.org/) using the output files from QIIME 2<sup>*</sup>.
2. Perform secondary analyses that are not supported by QIIME 2 or its existing plugins.
3. Create input files for QIIME 2 (e.g. a manifest file or a sample-metadata file).
4. Create convenience or pipeline commands that combine several QIIME 2 methods.

<sup>*</sup>Note that QIIME 2 already provides ways to create high-quality figures with visualization data files (.qzv files). Those files are excellent at allowing the user to interactively explore the data; however, they are not optimized for presentation (e.g. PowerPoint or publication) due to the lack of options to control various aspects of a figure (size, legend, title, labels, etc.). Moreover, once created, those visualization files cannot be modified to, for example, make a subset of the samples (e.g. a taxonomic bar plot). Therefore, the user would have to go way back to perform sample filtration, redo the analysis, and create a new visualization file again, which can be burdensome and time-consuming. Finally, some visualization files simply do not support the user to download a given figure, only allowing the user to interactively explore the data (e.g. an alpha rarefaction plot). With the Dokdo API, the user can directly manipulate a given visualization file to make necessary figures.










# Package Name <a name="Package-Name"></a>

If you have never heard of the word 'Dokdo', it is the name of a beautiful small [island](https://dokdo.mofa.go.kr/eng/) of South Korea, located in East Sea. For some reason, I have always liked the word 'Dokdo', and I decided to use it to name the package because I got lazy.










# Replicating the Examples <a name="Replicating-the-Examples"></a>

If you wish to replicate the examples in this page, simply clone the Wiki repository. There, you will find the codes (e.g. Jupyter Notebook) and the datasets that were used to create the examples. Note that the datasets were downloaded from publicly available QIIME 2 tutorials, including [Moving Pictures](https://docs.qiime2.org/2020.8/tutorials/moving-pictures/) and [Atacama soil microbiome](https://docs.qiime2.org/2020.8/tutorials/atacama-soils/).

```
$ git clone https://github.com/sbslee/dokdo.wiki
```









