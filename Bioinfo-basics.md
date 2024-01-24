# Bioinformatics generic workflow 
<img width="833" alt="Screenshot 2024-01-22 at 11 24 55 PM" src="https://github.com/bcb420-2024/Koh_Windsor/assets/97509680/7ff77361-db18-49e7-9b97-9cfe8cea8251">  

## Library Prep (For RNASeq)
1. Cellular extraction of RNA 
2. Enrichment to extract mRNA (usually) only through, for example, poly-A enrichment (suitable for eukaryotes only)
3. Repair degraded mRNA if possible
4. Convert mRNA to DNA. DNA will be of different lengths, therefore: 
5. DNA fragmentation to uniform sizes, so each are equally likely to be sequenced
6. Adaptor ligation to fragments to allow fragments to be sequenced
7. Bridge PCR formation (this forms clusters) 
8. Illumina sequencing: nucleotides have fluorescent tags 

The output of these are reads in FASTQ format.

## Alignment
* Alignment of the reads to the human genome is done on mature mRNA, post-splicing. Therefore, when aligning back to reference genome, a software that accounts for splice sites (splice-aware) must be used, like STAR or TopHat.
* FPKM (fragments per kilobase of transcript per million mapped reads) is used to reduce reads to transcripts, and is good for calculating fold-changes of expression levels. 
* FPKM accounts for, and normalises the differences in total number of reads between samples (more reads in total -> more reads of that gene), as well as the different lengths of each gene (larger length -> more reads of that gene).

The output of these are SAM/BAM files.

## Analysis
<img width="664" alt="Screenshot 2024-01-23 at 11 27 47 AM" src="https://github.com/bcb420-2024/Koh_Windsor/assets/97509680/c1cedee3-dc13-4de2-ab97-a3c4a6e9c11d">

* Going to Geo Browser, hierarchical clustering, then visualisation using a heatmap allows for identification of genes with similar expression profiles.
* In general, significant differential expression is mathematically determined for genes that have low variance within groups and large differences between groups.
* Having noisy samples and thus multiple testing (to obtain averages) also require statistical correction (since if an experiment is repeated enough, anything can happen!). 
* This correction can be done using Bonferroni multiple adjustment, which divides the original statistical significance by the number of observations (p=0.05 for 1 obs, p=0.005 for 10 obs...), but this is highly conservative, and only shows those with drastically significant differences.
* Alternatively, we can control the False Discovery Rate by accepting a certain number of false positives. This requires the hypotheses to be independent.

## License
[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)