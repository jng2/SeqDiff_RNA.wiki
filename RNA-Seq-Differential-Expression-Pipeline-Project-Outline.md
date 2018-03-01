**Goal:**

Build a pipeline for differential gene expression analysis of _Drosophila melanogaster_ RNA-Seq data with documentation for the Cavanaugh lab, which lacks the programming experience to analyze the data.

**Input:**

Paired-end RNA-seq FASTQ files. Data found at: /homes/hwheeler/Data/Cavanaugh_Lab/

**Output:**

Statistical test results from differential expression analysis and explanation of what they mean.

**Background**
* read paper provided by Dr. Wheeler
* insert background on Dr. Cavanaugh's study
* insert background on differential expression analysis

**Pipeline Outline**
1. Clean .fastq files and do further quality control on the data.
![](https://www.ebi.ac.uk/training/online/sites/ebi.ac.uk.training.online/files/resize/user/18/Figure20-700x602.png)
2. 


**Schedule**

| Week | Notable Happenings | Jeff | Paulina | Ian |
| --- | --- | --- | --- | --- |
| Feb 27 & Mar 1 |meet with Dr. Cavanaugh 1pm Feb 28 and repository check Mar 1 | work on wiki, read Li et al paper, learn about Bioconductor | work on wiki, read Li et al paper, learn about Bioconductor | work on wiki, read Li et al paper, learn about Bioconductor |
| Mar 6 & 8 | spring break | make initial ppt | make initial ppt | make initial ppt |
| Mar 13 & 15 | initial group presentation Mar 15 | pipeline to clean fastq data | pipeline to clean fastq data | pipeline to clean fastq data |
| Mar 20 & 22 | repository check Mar 20 | | | |
| Mar 27 & 29 | progress presentation Mar 29 | | | |
| Apr 3 & 5 | repository check Apr 5 | | | |
| Apr 10 & 12 | rough draft application note Apr 10 and progress presentation Apr 12 | | | |
| Apr 17 & 19 | repository check Apr 19 | | | |
| Apr 24 & 26 | final presentation, final code, final application note | | | |



**Notes from Meeting with Dr. Cavanaugh**
* Background
    * Circadian rhythm coordinates behaviors and biological pathways to maximize evolutionary fitness
    * In humans, social jet lag (going to sleep later on weekends), shift work disorder
        * Epidemiological negative associations in humans: heart disease, obesity, etc.
    * Is there something inherently harmful about change in patterns of exposure to light, hard to tell in humans due to confounding factors, so use fruit flies as model
        * Fruit flies are a good model because there are commonalities between fruit fly and human "body clock" function
* Experimental Procedure
    * 2 week
        * Control: 24 hour day (12 hours of light, 12 hours of darkness)
        * Jet Lag: 28 hour day (14 hours of light, 14 hours of darkness)
    * 3 week 
        * Control: 24 hour day
        * Jet Lag: 28 hour day
* Experimental Results  
    * Premature death in the Jet Lag groups, specifically beginning at the 3 week time point
    * Sequencing was done by Novagene
*Experimental Notes
    * male and females grouped together because jet lag thought to affect males and females the same way
    * pooled RNA of multiple individuals in each fastq file
    * interested in genes as opposed to splice variants (maybe group splice variants together)
* Testing the assumption that circadian rhythm impacts what genes are expressed
* Previous analysis performed using Galaxy
    * RNAstar used to align
    * Used most recent build of _D. melanogaster_ genome, DM6
    * Did not find genes with significant differential expression, we need to look into statistical significance
* Hopes to find that stress pathways will be upregulated
* Novagene (sequencing company) did some quality control, but we should do our own quality control as well
    * Variability in first 7-10 base pairs of sequence is always present
    * _D. melanogaster_ genome has a GC bias
    * Sequence duplication present: could hypothetically be due to ribosomal RNA contamination in sample, but unlikely
    * Some k-mers show up more than expected
* Generally wants to find a few specific genes to follow up on with qPCR analysis 
* Output
    * excel sheet with gene name, fold change, up or down regulation, p-value, statistic, read number, waldman statistic, cg #
    * flybase has genetic information, information in header should be included in excel sheet for each gene
* Future direction
    * find a functional category (eg. stress response) that differentially expressed genes fall into and follow up with future experimentation focused on these genes