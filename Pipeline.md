# DADA2
## fq2asv

```
Rscript fq2asv.R fastq_dir output_dir tirmF trimR
```

## asv2tax

```
Rscript asv2tax.R asv_file taxa_file species_file output_file
```

# QIIME2
## Make a Manifest File
```
python3 wando.py --command MakeManifest \
--input-path [FASTQ directory] \
--output-path [manifest file]
```