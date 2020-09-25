# Table of Contents
* [Introduction](#Introduction)
* [Adapters and Primers](#Adapters-and-Primers)
* [Bray-Curtis Dissimilarity](#braycurtis)

# Introduction <a name="Introduction"></a>

sdfsd



# Adapters and Primers <a name="Adapters-and-Primers"></a>

Take the primer pair shown below as an example. The top one is called 341F and the bottom, 805R. Together, they are used to amplify the 16S V3-V4 region.

```
5'-TCGTCGGCAGCGTC AGATGTGTATAAGAGACAG CCTACGGGNGGCWGCAG-3'
5'-GTCTCGTGGGCTCGG AGATGTGTATAAGAGACAG GACTACHVGGGTATCTAATCC-3'
```

For better display, I divided each primer into three segments. The last segment is the locus-specific sequence (i.e. the 16S V3-V4 region in this case). The second segment is the Nextera Tn5 binding site; it serves as the transposase recognition sequence, namely 19-bp Mosaic End (ME). Lastly, the first segment is the Nextera N/S5xx or N7xx primer entry point. It's essentially an overhang adapter sequence, which is used as the binding site for Nextera (XT) N/S5xx and N7xx Index primers, as shown below (note the overlaps).

```
5'-AATGATACGGCGACCACCGAGATCTACAC [8-bp i5 index] TCGTCGGCAGCGTC-3'
5'-CAAGCAGAAGACGGCATACGAGAT [8-bp i7 index] GTCTCGTGGGCTCGG-3'
```

For each primer, the first segment is Illumina P5 or P7 adapter that binds to the flowcell. The middle segment is sample-specific index. The last segment was already explained above.

# Bray-Curtis Dissimilarity <a name="braycurtis"></a>
The Bray-Curtis dissimilarity is one of the most popular techniques for quantifying the difference between samples. As much tempting as it sounds, it is not a distance metrics, hence the word "dissimilarity" in the name. This is because it does not satisfy the triangle inequality axiom.


