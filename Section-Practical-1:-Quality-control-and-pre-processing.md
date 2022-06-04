# Explore the RNA-seq Raw Data
To start to understand the data we will explore the quality of sequencing. This procedure must be done before any further analysis and it is known as **_Reads Pre-Procesing_**

## Quality control  
In this analysis, we will use the programs `FastQC` and `Trimmomatic` the following links will drive you to the program pages. The secret to success on bioinformatics is that review the manual and fully understand what is the program doing, this will help you to be independent in your analysis and also (very important) understand the results.

> [Link to FastQC manual](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) _(ShortCut: Check sections Documentation and Example Reports)_

> [Link to Trimmomatics manual XD](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) _(ShortCut: Check first 4 pages)_  

Step 1. To perform a quality check and get the quality report run `FastQC` as follows:
* Go to the Tools Menu (Left side of your screen) and select  
    * GENOMIC FILE MANIPULATION --> FASTQ Quality Control --> **FastQC** Read Quality reports  

* Select the button **“multiple datasets”**, then click on **"browse"** and select all the data sets then press **"OK"**. By doing this, we will run the analysis on batch mode, which means that all files will be analyzed separately and give separate outputs.  

* Scroll down leaving all other options as default and click on the button **"Execute"**  

* Calculating the QC report can take some minutes, the results will appear on your history.  

* For each file, we will have two reports:  
   * `RawData`: This is are the raw quality metrics. 
   * `WebPage`: This is the report to visualize the metrics calculated on the RawData.  

* We will review one report for <u>WT condition</u>  and one report for <u>MUT condition</u>. To do so, just click on the **"Eye icon"**  

<img src=https://user-images.githubusercontent.com/106590793/172006570-5382cd65-03a8-4821-846e-d3003ee7de35.png width="80%" height="80%">

