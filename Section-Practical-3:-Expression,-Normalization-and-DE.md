Once we have the mapping done using `Hisat2`, the next steps are to estimate expression, normalization, and run the differential expression analysis. During this section, we will perform the abovementioned analysis with the objective to identify genes that are regulated on the Pax6b mutant pancreatic cells.  
  
# Step 1. Estimate expression per-gene  
In simple words, in this analysis, we will count the number of reads aligning to each gene without keeping track of isoform expression. To do so, we will use the bioinformatics tool `htseq-count`  
  
## Preparing the BAM files for expression estimation
    * Go to **GENOMIC FILE MANIPULATION** -->  **SAM/BAM** --> **Samtools sort**   
    * Running parameters:  
        * BAM File --> **Multiple Datasets** --> Select all the BAM files  
        * Primary sort key --> **coordinate**
        * Let all other options as default
        * Click on execute   

<img src=https://user-images.githubusercontent.com/106590793/173156157-d49b17d6-8217-40c2-ae69-daba94dbe5c1.png width="80%" height="80%">   
   
    * You will get one output (sorted BAM) by BAM file

    **REMEMBER TO CHANGE THE NAME OF THE OUTPUT TO SOMETHING LIKE HISAT2_MUT1_sorted**  
   
   
  
## Running `htseq-count`  
    * Go to **RNA-Seq** --> **htseq-count**  
    * Set the following parameters:  
        * Aligned SAM/BAM File: **Select all sorted bam** it will runs on batch mode
        * GFF File: Select the zebrafish annotation in GTF file "Zebrafish_Annotation"  
        * Mode: **Union**  
        * Stranded: No  
        * Minimun Aligment quality: 10  
        * Feature type: exon  > This means that among all features present in the GTF annotation, we will use only exons for the count
        * ID Attribute: gene_id  > The count will be reported by _gene_  
        * Set advanced options: **Default options**  
        * Click on Execute  
  
  
<img src=https://user-images.githubusercontent.com/106590793/173159276-0c4e05c0-e9d3-425c-b60b-d80284cd3ca2.png width="80%" height="80%">  
  

# Step 1. Perform normalization and Differential Gene expression with `DESeq2`  

 * Go to **RNA-Seq** --> **DESeq2**  
    * Set the following parameters:   
        * **Select dataset per level**  
        * Factor:  
           * 1:Factor
              * Specify a factor name: **MUT**   
              * Factor level  
                  * 1: Factor Level  
                  - Specify a factor level, typical values could be 'tumor', 'normal', 'treated' or 'control' --> **WT**  
                  - Count files: Select all 3 replicates for WT condition  
           * 2:Factor
              * Specify a factor name: **MUT**   
              * Factor level  
                  * 1: Factor Level  
                  - Specify a factor level, typical values could be 'tumor', 'normal', 'treated' or 'control' --> **MUT**  
                  - Count files: Select all 3 replicates for MUT condition   
         * (Optional) provide a tabular file with additional batch factors to include in the model --> **Nothing Selected**  
         * Files have header? --> **Yes**  
         * Choice of Input data --> **Count data** 
         * Advanced Options --> "Click on the eye icon"  
               * Method for estimateSizeFactors: **postcounts**  
               * Fit type: **parametric**  
               * Turn off outliers replacement (only affects with >6 replicates): **NO**  
               * Turn off outliers filtering (only affects with >2 replicates): **YES**  
               * Turn off independent filtering: **NO**
          * Advanced Options --> "Output potions"  
               * Output SelectorClick the boxes:
                   Generate plots for visualizing the analysis results  
                   Output sample size factors  
                   Output normalised counts  
                   Output VST normalized table  
          * Alpha value for MA-plot: 0.05
    * Click Execute   
   
   
## DE Outputs  
According to the set parameters, we will get 5 outputs:
1. result file  
2. DESeq2 plots   
3. Size Factors   
4. Normalized counts file   
5. VST-Normalized counts   




   
     
    





         
