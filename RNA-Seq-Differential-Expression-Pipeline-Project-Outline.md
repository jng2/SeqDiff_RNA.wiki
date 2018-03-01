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

**Packages**
* QC done using Fastqc and cutadapt
* We plan on using Bioconductor to aid in the data analysis
* For alignment, we may use STAR:
https://academic.oup.com/bioinformatics/article/29/1/15/272537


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
| Mar 20 & 22 | repository check Mar 20 | Align sequences, optimize pipeline | Align sequences, optimize pipeline  | Optimize Pipeline  |
| Mar 27 & 29 | progress presentation Mar 29 | Optimize further  | Begin analysis if possible | Optimize further |
| Apr 3 & 5 | repository check Apr 5 | Analyze data | Analyze data|Analyze data |
| Apr 10 & 12 | rough draft application note Apr 10 and progress presentation Apr 12 | Look up information in Fly Base |Look up information in Fly Base |Look up information in Fly Base |
| Apr 17 & 19 | repository check Apr 19 | Make publication quality figures|Begin writing final application note | Begin writing final application note|
| Apr 24 & 26 | final presentation, final code, final application note | Prep presentation and application note |Prep presentation and application note  |Prep presentation and application note  |