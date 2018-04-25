## How to use STAR

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4631051/

Alternate Protocol 9: Mapping RNA-seq reads and running Cufflinks to assemble and quantify transcripts for un-stranded RNA-seq data Cufflinks (Trapnell et al 2010) is a popular software package for assembly and quantification of transcript using RNA-seq data. In this protocol STAR outputs BAM file with coordinate-sorted alignments, which is then used by Cufflinks to assemble and quantify novel transcript structures. This Protocol works with un-stranded RNA-seq data. For stranded RNA-seq data see the Alternate Protocol 7.

Necessary Resources Hardware Same as in the Basic Protocol.

Software Same as in the Alternate Protocol 7.

Input files Same as in the Basic Protocol.

Generating the coordinate-sorted BAM file and running Cufflinks transcript assembly and quantification



Make a run directory and switch to it:
```
mkdir ~/star/alt_cuff-unstr cd ~/star/alt_cuff-unstr 2. Map the FASTQ files located in the ~/star/directory (see Input Files) outputting coordinate-sorted BAM:
```

~/star/code/STAR-STAR_2.4.0k/bin/Linux_x86_64/STAR
--runThreadN 12 --genomeDir ~/star/genome/ 
--sjdbGTFfile ~/star/Homo_sapiens.GRCh38.79.gtf --sjdbOverhang 100 
--readFilesIn ~/star/ENCFF001RFH.fastq.gz ~/star/ENCFF001RFG.fastq.gz --readFilesCommand zcat 
--outSAMtype BAM SortedByCoordinate Unsorted 
--outSAMstrandField intronMotif --outSAMstrandField intronMotif option adds an XS attribute to the spliced alignments in the BAM file, which is required by Cufflinks for unstranded RNA-seq data.

In the same directory run the basic Cufflinks command:
```
~/star/code/cufflinks-2.2.1.Linux_x86_64/cufflinks -p 12 Aligned.sortedByCoord.out.bam -p 12 defines the number of threads used by Cufflinks.
```

Cufflinks output files are described in Alternative Protocol 7.


## Bioconductor Installation 
Bioconductor: Run these lines in R
```
source("http://bioconductor.org/workflows.R")
workflowInstall("rnaseqGene")
```
## R Packages Necessary for Bioconductor Alignment

[dplyr](https://cran.r-project.org/web/packages/dplyr/index.html)
tool for working with data frame like objects, both in and out of memory

[ggplot2](https://cran.r-project.org/web/packages/ggplot2/index.html)
tool for creating data visualizations using the grammar of graphics

## Bioconductor Necessary Software Packages
source(“https://bioconductor.org/biocLite.R”)
````
biocLite(c(“Rsamtools”, “DESeq2”, “GenomicFeatures”,"BiocParallel","GenomicRanges","GenomicAlignments"))
````
[Rsamtools](https://bioconductor.org/packages/3.6/bioc/html/Rsamtools.html)
provides facilities for parsing samtools BAM (binary) files representing aligned sequences

[DESeq2](https://bioconductor.org/packages/3.6/bioc/html/DESeq2.html)
performs differential gene expression analysis based on the negative binomial distribution

[GenomicFeatures](https://bioconductor.org/packages/3.6/bioc/html/GenomicFeatures.html)
provides tools for making and manipulating transcript centric annotations

[BiocParallel](https://www.bioconductor.org/packages/release/bioc/html/BiocParallel.html)
provides modified versions and novel implementations of functions for parallel evaluation of Bioconductor objects

[GenomicRanges](https://www.bioconductor.org/packages/release/bioc/html/GenomicRanges.html)
representation and manipulation of genomic intervals defined along a genome

[GenomicAlignments](https://www.bioconductor.org/packages/release/bioc/html/GenomicAlignments.html)
representation and manipulation of short genomic alignments

## Bioconductor Metadata Input File Format

It is important that the Metadata is formatted properly in order for Bioconductor to run properly. Here is an [example of the proper format](https://github.com/jng2/SeqDiff_RNA/blob/master/metadata.txt):
````
File,Time,Group,Run
C_3W_A_USR16088998L_HHFWCBBXX_L5_1,3W,Control,C_3W_A_USR16088998L_HHFWCBBXX_L5_1
````
In this example, the file name is C_3W_A_USR16088998L_HHFWCBBXX_L5_1, it is from the 3 week time point, in the control group, and run is the file name repeated.

## Bioconductor Alignment
[DESeq2](https://bioconductor.org/packages/3.6/bioc/html/DESeq2.html) is a Bioconductor package that performs differential gene expression analysis based on the negaitve binomial distribution. In this pipeline, the DESeq2 is used to determine which genes are differenitally expressed between pipelines using [_SummarizedExperiment_](http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html#summarizedexperiment-input) input.

## Obtaining FlyBase data with Bioconductor MyGene

[MyGene](https://bioconductor.org/packages/release/bioc/html/mygene.html) is a Bioconductor package that allows users to query and retrieve gene annotation data from a variety of online databases. This pipeline uses it to obtain the gene symbol and gene type of a the differentially expressed genes determined by DeSeq2. This information is then added to the Bioconductor final csv output. 
