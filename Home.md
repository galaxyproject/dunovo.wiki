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

This step has generated two datasets: one for forward and one for reverse reads in [FASTA](https://en.wikipedia.org/wiki/FASTA_format) format. The downstream tools require [fastq](https://en.wikipedia.org/wiki/FASTQ_format) format. To address this we convert FASTA into fastq using **Combine FASTA and QUAL** from `NGS: QC and manipulation`. In this case the quality values are filled in with the maximum allowed value of 93, which is fine as we will not rely on quality scores in the rest of the analysis. 

### Calling variants

Calling variants involves the following steps:

#### Align against genome with **BWA** and **BWA-MEM**
Here we use two mappers for added reliability. Importantly, when running each of the mappers properly assign readgroups for that this information can be used in the downstream analysis (do this by clicking on `Set read groups information` dropdown). For example, for **BWA-MEM** you would set it like this (for **BWA** you would use `bwa` as the readgroup ID):

![](https://galaxyproject.org/duplex/rg-bwa-mem.png)
#### Merging 
Since we have used two mappers - we have two BAM datasets. Yet because we have set readgroups we can now merge them into a single BAM dataset. This is because the individual reads will be labelled with readgroups (you will see how it will help later). To merge we use **MergeSamFiles** from `NGS: Picard`.

#### Left Aligning indels
To normalize the positional distribution of indels we use **Left Align** utility (`NGS: Variant Analysis`) from [FreeBayes](https://github.com/ekg/freebayes#indels) package. This is necessary to avoid erroneous polymorphisms flanking regions with indels (e.g., in low complexity loci). 

#### Tabulating differences
To identify sites containing variants we use **Naive Variant Caller** (`NGS: Variant Analysis`) which produces a simple count of differences given coverage and base quality per site.  



