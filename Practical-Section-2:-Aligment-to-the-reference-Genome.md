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
      

![step2 2](https://user-images.githubusercontent.com/106590793/172071796-32425380-4ab3-4cf1-9b3c-89c9e14d35fe.png)  
    
   
### HISAT2 Output  
We will get 2 output files, one file with the mapped reads in **BAM format** and one file summarizing the mapping results.  
At this point, your history will get a little bit messy because the output names are not really "friendly" ... like this one --> "HISAT2 on data 89, data 88, and data 96: aligned reads (BAM)" 😏😏  
To organize your output and avoid to do mistakes in further analysis, we will modify the name of our mapping files. To do so, follow the instructions below:  
* Find on your history the first HISAT2 BAM file ( e.i. HISAT2 on data 101, data 100, and data 96: aligned reads (BAM))
* Make sure you know to which sample corresponds the data number (e.i. the data 101, data 100 correspond to WT1_R1 and WT1_R2)  
* Click on the **"pencil icon"**  
* On the first Box "Name" write HISAT2 and the name of the sample (e.i. "HISAT2_WT1")  
* Do the same for the summary files  
    

     
<img src=https://user-images.githubusercontent.com/106590793/172072931-ae79ab88-b93c-4e06-95ea-ceb1cd99890c.png width="100%" height="100%">
  
       
## Mapping Quality Control   

As we did for the pre-processing, we will also do quality control for our mapping. This step is important as will help you to deeply explore your data. Indeed, we will check for features like:  
* Any contamination not identified by the Fastq Q  
* 3' Bias  
* How sequencing coverage is related to transcript discovery  
* PCR bias  

### Exploring mapping statistics  
* The mapping summary obtained by HISAT2 will provide information about alignment statistics such as overall alignment rate, the proportion of discordant and concordant pairs, and unique reads. The summary report looks like the one below...Did yours look the same? 👀  
  
![step2 4](https://user-images.githubusercontent.com/106590793/172075277-010ec51f-03dd-4a6b-b863-88c32572169b.png)  
  
  
### Exploring  3' Bias  
* This quality check will explore read coverage within the transcripts and plot the results scaling transcript length from 0 to 100. As we discussed in the theoretical section, 3' bias is often present in libraries prepared from degraded RNA.
* To calculate follow the instructions below:  
    * In the Tools menu (left side) search the program ***Body Coverage (BAM)**  
         * **GENOMICS TOOLKITS** --> **RSeQC** --> ***Body Coverage (BAM)**  
    * Run each sample separately, or combine mutiple samples into one plot  
         * Combine mutiple samples into one plot



  
 
### ACTIVITY 1 Section 2: Analyzing QC reports and planning pre-processing approach
<u>Instructions</u>
1. Makes Groups of 3 persons`
2. Discuss with your group the 3 aspects that will be designed by the Professor
3. You will have 15-20 minutes to elaborate a 3 slides presentation (one by aspect) <u>explaining the results</u> and <u>proposing the pre-processing approach</u>
4. Add your slides to the collaborative ppt hoster [here](https://docs.google.com/presentation/d/1SPCjats9Cz0karByyBI8Qu5Z1TY5d1apuWvrJSX_mj0/edit?usp=sharing), this collaborative presentation will be used for the final discussion.  

***

*


<br />  

