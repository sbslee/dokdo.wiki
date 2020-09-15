This sections describes how to create a read quality plot, like the one shown below.

[[images/read-quality.png]]

First, create the visualization file.

```
qiime demux summarize \
--i-data paired-end-demux.qza \
--o-visualization demux.qzv
```

Finally, make the alpha diversity plot with your choice of method.

```
# Method 1: Online with QIIME2 View
https://view.qiime2.org/

# Method 2: Jupyter Notebook with QIIME2
Visualization.load('demux.qzv')

# Method 3: Jupyter Notebook with dokdo
jejudo.plot_read_quality(i_zip='demux.qzv', p_forward=True)

# Method 4: Command Line with dokdo
python3 dokdo/wando.py --command plot-read-quality \
--i-path demux.qzv \
--p_forward \
--o-path [output PNG/PDF file]
```
