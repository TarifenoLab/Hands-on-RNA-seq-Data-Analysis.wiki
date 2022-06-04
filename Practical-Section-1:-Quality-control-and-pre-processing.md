# Explore the RNA-seq Raw Data
To start to understand the data we will explore the quality of sequencing. This procedure must be done before any further analysis and it is known as **_Reads Pre-Procesing_**

## Quality control  
In this analysis, we will use the programs `FastQC` and `Trimmomatic` the following links will drive you to the program pages. The secret to success in bioinformatics is that review the manual and fully understand what is the program doing, this will help you to be independent in your analysis and also (very important) understand the results.

> [Link to FastQC manual](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) _(ShortCut: Check sections Documentation and Example Reports)_

> [Link to Trimmomatics manual XD](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) _(ShortCut: Check first 4 pages)_  

Step 1. To **perform a quality check** and **get the quality report** run `FastQC` as follows:
* Go to the Tools Menu (Left side of your screen) and select  
    * GENOMIC FILE MANIPULATION --> FASTQ Quality Control --> **FastQC** Read Quality reports  

* Select the button **“multiple datasets”**, then click on **"browse"** and select all the data sets then press **"OK"**. By doing this, we will run the analysis on batch mode, which means that all files will be analyzed separately and give separate outputs.  

* Scroll down leaving all other options as default and click on the button **"Execute"**  

* Calculating the QC report can take some minutes, the results will appear on your history.  

* For each file, we will have two reports:  
   * `RawData`: This is are the raw quality metrics. 
   * `WebPage`: This is the report to visualize the metrics calculated on the RawData.  

Step 2. We will **review the report** for one replicate of the <u>WT condition</u>  and the <u>MUT condition</u>  

* Just remember that you have two files by sample (R1 and R2). To do so, just click on the **"Eye icon"**  

<img src=https://user-images.githubusercontent.com/106590793/172006570-5382cd65-03a8-4821-846e-d3003ee7de35.png width="80%" height="80%">  


* The report will score the quality either as a PASS (OK), WARNING (Maybe wrong, please check), or Fail (wrong).  Depending on the aspect evaluated, based on the report, we will decide about the pre-processing approach to remove bad quality data improving the performance of the further analysis. It is important to notice that this QC report is done for different NGS approaches, so, some of the aspects evaluated here might not be applicable or important for RNA-seq data. In this sense, we will focus on the following aspects:  
 
    * Basic Statistics  
    * Per base sequence quality  
    * Per sequence quality scores  
    * Per base sequence content  
    * Per base N content  
    * Sequence Length Distribution
    * Sequence Duplication Levels  
    * Overrepresented sequences
    * Adapter Content  

<img src=https://user-images.githubusercontent.com/106590793/172013531-03b22fef-d75f-413c-9895-70324426cbc6.png width="30%" height="30%"> 


* To interpret your results, go back to the `FastQC` manual (shortCut: check the "Analysis Module" section)
> [Link to FastQC manual](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/)  
<br />  
 
<br />  
 
***
 
### ACTIVITY Section 1: Analyzing QC reports and planning pre-processing approach
<u>Instructions</u>
1. Makes Groups of 3 persons`
2. Discuss with your group the 3 aspects that will be designed by the Professor
3. You will have 15-20 minutes to elaborate a 3 slides presentation (one by aspect) <u>explaining the results</u> and <u>proposing the pre-processing approach</u>
4. Add your slides to the collaborative ppt hoster [here](https://docs.google.com/presentation/d/1SPCjats9Cz0karByyBI8Qu5Z1TY5d1apuWvrJSX_mj0/edit?usp=sharing), this collaborative presentation will be used for the final discussion.  

***


<br />   

<br />   

## Pre-Processing Sequences

In this step and just for simplicity, we will just focus on removing bad quality nucleotide and adaptors ddddd
