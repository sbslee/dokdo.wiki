# Table of Contents
* [RuntimeError by Click Only in SGE](#RuntimeError-by-Click-Only-in-SGE)

# RuntimeError by Click Only in SGE <a name="RuntimeError-by-Click-Only-in-SGE"></a>

If you run QIIME 2 in a non-USA server -- like I do in South Korea -- there is a high chance you will encounter `RuntimeError` by the [Click](https://click.palletsprojects.com/en/7.x/) package when you try to submit a job to the SGE with `qsub`. Note that the issue only appears if you are running QIIME 2 commands in SGE instead of the interactive shell. The issue can be overcome by adding `export LC_ALL=en_US.utf-8` and `export LANG=en_US.utf-8` in your script.

```
$ cat classify.sh
#!/bin/bash

export LC_ALL=en_US.utf-8
export LANG=en_US.utf-8

qiime feature-classifier classify-sklearn \
--i-classifier /home/sbslee/microbiome/qiime2/classifiers/silva-138-99-nb-classifier.qza \
--i-reads filtered-rep-seqs.qza \
--p-n-jobs 20 \
--o-classification taxonomy.qza
```

Click [here](https://forum.qiime2.org/t/runtimeerror-click-will-abort-further-execution-because-python-3-was-configured-to-use-ascii-as-encoding-for-the-environment/7460) to see a relevant post in the QIIME 2 Forum.