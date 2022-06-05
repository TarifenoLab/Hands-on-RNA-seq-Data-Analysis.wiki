In the RNA-seq analysis, it is fundamental to know from which gene is coming to every sequence of our data. To enlighten this question, we will perform the Alignment of our reads to the zebrafish reference genome.  

## Spliced mapping  

An important characteristic of the eukaryotic transcripts is that most of them are spliced, for that reason, during the alignment to the genome we have to consider that some of our reads will span introns. Due to this condition, we will classify reads in two categories:  

* Reads aligning mature exons - Those ones align perfectly to the reference genome (called non-spliced reads).  
* Reads spanning splicing junctions - Those ones will align with "gaps" to the reference genome (called spliced reads).  

![step2 1](https://user-images.githubusercontent.com/106590793/172069876-bde39bb3-bb7e-4058-a697-615e18b7cf2c.png)  

  
Programs that perform read **_spliced alignments_** (called spliced mappers/aligners) have been developed in order to efficiently map to reference genome reads derivating from matures mRNAs.  In this activity, we will use the program `HISAT2` which is a spliced mapper known for its precision and speed.  
  
> I strongly recommend that you visit the page and review the manual of HISAT2 to understand how this program works. Click [here](http://daehwankimlab.github.io/hisat2/manual/) to get into the website.  
  
### Mapping reads with HISAT2  
* Look on the Tools menu (left side of your screen) 
    * **GENOMICS ANALYSIS** -->  **RNS-Seq** --> **HISAT2**  
* Select the following options:
    * Source for the reference genome  
       * Use a genome from history (Yes, is in your history...you imported it on Day 1)
    * Select the reference genome  
       * Browse the file "Zebrafish_genome" (It should be automatically selected 🙃🙃)   
    * Is this a single or paired library   
       * Paired-end  
    * FASTA/Q file #1  
       * Select the pre-processed R1 fastq files (e.i. Trimmomatics on MUT1_R1 (R1 paired)  
    *  FASTA/Q file #2  
       * Select the pre-processed R1 fastq files (e.i. Trimmomatics on MUT1_R2 (R2 paired)  
    * Specify strand information  
       * Unstranded  
    * Paired-end options  
       * Use default values   
    * Click the eye icon of **Summary Options**  
       * select **"yes"** to both options
* Click on **Execute**  





   

  






