# Running _Du Novo_ interactively from Galaxy

## ABL1 example

This page explains how to perform discovery of low frequency variants from duplex sequencing data. As an example dataset we use the _ABL1_ dataset published by Schmitt et al. ([2012](http://www.nature.com/nmeth/journal/v12/n5/full/nmeth.3351.html)). Specifically we use the dataset with an accession number [SRR1799908](http://www.ncbi.nlm.nih.gov/sra/?term=SRR1799908). 

### Getting data in and assessing quality

We uploaded data directly from SRA as shown in [this screencast](https://vimeo.com/121187220). This created two datasets in our galaxy history: one for forward reads and one for reverse. We then evaluated the quality of the data by running FastQC on both datasets (forward and reverse) to obtain the following plots:

A. Forward | B. Reverse
:--|:---
![](https://galaxyproject.org/duplex/abl1-f-qc.png) | ![](https://galaxyproject.org/duplex/abl1-r-qc.png)

One can see that these data are of excellent quality and no additional processing is required before we can start the actual analysis. 

### Generating Duplex Consensus Sequences (DCS)

From tool section `NGS: Du Novo` we ran:
 * **Make families** (`Tag length = 12`; `Invariant sequence length = 5`)
 * **Align families**
 * **Make consensus reads** (`Minimum reads per family = 3`; `Minimum base quality = 20`)





