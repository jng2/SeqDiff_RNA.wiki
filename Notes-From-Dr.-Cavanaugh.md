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