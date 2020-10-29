# Table of Contents

* [Introduction](#Introduction)
* [Grouped Box Chart for Taxa Abundance](#Grouped-Box-Chart-for-Taxa-Abundance)










# Introduction <a name="Introduction"></a>

The main purpose of this section is to showcase the awesome data visualization potentials of Dokdo.










# Grouped Box Chart for Taxa Abundance <a name="Grouped-Box-Chart-for-Taxa-Abundance"></a>

```
import matplotlib.gridspec as gridspec

qzv_file = 'moving-pictures-tutorial/taxa-bar-plots.qzv'

kwargs = {
    'level': 7,
    'ylimits': [0.0002, 200],
    'log_scale': True,
}

f = plt.figure(figsize=(15, 9))
gs0 = gridspec.GridSpec(1, 3)

gs1 = gridspec.GridSpecFromSubplotSpec(1, 3, subplot_spec=gs0[0], wspace=0)
gs2 = gridspec.GridSpecFromSubplotSpec(1, 3, subplot_spec=gs0[1], wspace=0)
gs3 = gridspec.GridSpecFromSubplotSpec(1, 3, subplot_spec=gs0[2], wspace=0)

ax1 = f.add_subplot(gs1[0])
ax2 = f.add_subplot(gs1[1])
ax3 = f.add_subplot(gs1[2])
ax4 = f.add_subplot(gs2[0])
ax5 = f.add_subplot(gs2[1])
ax6 = f.add_subplot(gs2[2])
ax7 = f.add_subplot(gs3[0])
ax8 = f.add_subplot(gs3[1])
ax9 = f.add_subplot(gs3[2])

taxon = 'k__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Pasteurellales;f__Pasteurellaceae;g__Haemophilus;s__parainfluenzae'

api.taxa_abundance_box_plot(qzv_file, ax=ax1, **kwargs, taxa_names=[taxon], include_samples={'body-site': ['gut']}, xlabels=['gut'])
api.taxa_abundance_box_plot(qzv_file, ax=ax2, **kwargs, taxa_names=[taxon], include_samples={'body-site': ['tongue']}, xlabels=['tongue'], hide_ylabels=True, title='Haemophilus parainfluenzae')
api.taxa_abundance_box_plot(qzv_file, ax=ax3, **kwargs, taxa_names=[taxon], include_samples={'body-site': ['left palm']}, xlabels=['left palm'], hide_ylabels=True)

taxon = 'k__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Pseudomonadales;f__Pseudomonadaceae;g__Pseudomonas;s__veronii'

api.taxa_abundance_box_plot(qzv_file, ax=ax4, **kwargs, taxa_names=[taxon], include_samples={'body-site': ['gut']}, xlabels=['gut'], hide_ylabels=True)
api.taxa_abundance_box_plot(qzv_file, ax=ax5, **kwargs, taxa_names=[taxon], include_samples={'body-site': ['tongue']}, xlabels=['tongue'], hide_ylabels=True, title='Pseudomonas veronii')
api.taxa_abundance_box_plot(qzv_file, ax=ax6, **kwargs, taxa_names=[taxon], include_samples={'body-site': ['left palm']}, xlabels=['left palm'], hide_ylabels=True)

taxon = 'k__Bacteria;p__Bacteroidetes;c__Bacteroidia;o__Bacteroidales;f__Prevotellaceae;g__Prevotella;s__melaninogenica'

api.taxa_abundance_box_plot(qzv_file, ax=ax7, **kwargs, taxa_names=[taxon], include_samples={'body-site': ['gut']}, xlabels=['gut'], hide_ylabels=True)
api.taxa_abundance_box_plot(qzv_file, ax=ax8, **kwargs, taxa_names=[taxon], include_samples={'body-site': ['tongue']}, xlabels=['tongue'], hide_ylabels=True, title='Prevotella melaninogenica')
api.taxa_abundance_box_plot(qzv_file, ax=ax9, **kwargs, taxa_names=[taxon], include_samples={'body-site': ['left palm']}, xlabels=['left palm'], hide_ylabels=True)
```

[[images/Graph-Gallery/taxa_abundance_box_plot-1.png]]
