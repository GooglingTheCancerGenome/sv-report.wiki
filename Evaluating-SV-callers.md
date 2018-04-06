# Datasets
##  Ground truth

To quantify the ability of each caller to detect SVs, we use multiple ground truth datasets. These are collections of SVs that have been validated with multiple sequencing technologies and through comparison with indipendent datasets. Here is a tentative list:
1. The pilot genome NA12878 from [Genome in a Bottle (GiaB) Consortium](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4896128/)
   - 30x downsampled paired end BAM file [RMNISTHS_30xdownsample.bam](http://bit.ly/2DCuMYt)
   - Deletion and insertion sets from the analysis with [svclassify](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-016-2366-2), source: svclassify [Supplemental Data](http://bit.ly/2E9uNUL):
     - Deletions: 'Personalis_1000_Genomes_deduplicated_deletions.bed'
     - Insertions: 'Spiral_Genetics_insertions.bed'
   - Gold standard deletion and insertion set available as [Supplemental material](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3077050/bin/NIHMS254846-supplement-7.xls) of [Mills et al., 2011](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3077050/#SD6)
2. The COLO829 dataset of the Hartwig Medical Foundation
   - samples from [Craig et al., 2016](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4837349/)
3. The OC26 dataset (Kloosterman group)

### Genome in a Bottle: NA12878/NA24385 tumor-like mixture

[Description](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/use_cases/mixtures/UMCUTRECHT_NA12878_NA24385_mixture_10052016/README-NA12878_NA24385_mixture.txt)

[SV VCF and BED files](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/use_cases/mixtures/UMCUTRECHT_NA12878_NA24385_mixture_10052016/)

Internal dataset for Tumor and Normal BAM files (17% clipped reads).

# VCF comparison

## mergeVCF
[mergeVCF](https://github.com/lsantuari/mergevcf) can be used to merge VCF files. The output is a VCF file interleaved with informations on records.

## SURVIVOR merge
[SURVIVOR](https://github.com/fritzsedlazeck/SURVIVOR) has a merge tool that can be used for merging VCF files  
   
