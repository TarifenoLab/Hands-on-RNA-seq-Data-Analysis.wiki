Once we have the mapping done using `Hisat2`, the next steps are to estimate expression, normalization, and run the differential expression analysis. During this section, we will perform the above mention analysis with the objective to identify genes that are regulated on the Pax6b mutant pancreatic cells.  
  
# Step 1. Estimate expression per-gene  
In simple words, in this analysis, we will count the number of reads aligning to each gene without keeping track of isoform expression. To do so, we will use the bioinformatics tool `htseq-count`  
  
## Preparing the BAM files for expression estimation
    * Got to **GENOMIC FILE MANIPULATION** -->  **SAM/BAM** --> **Samtools sort**   
    * Running parameters:  
        * BAM File --> **Multiple Datasets** --> Select all the BAM files  
        * Primary sort key --> **coordinate**
        * Let all other options as default
    
       

HISAT2_MUT1_sorted
## Running `htseq-count`
