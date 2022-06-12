So far, we have got the table with our differential expressed genes and also we could explore several global analyses like the MA-plot, PCA, and Heatmap.
However, even if we have now a global idea about what is going on with the data...we have no clue about the biological meaning of these results. So, let´s jump on the "making biological sense of your data" session! 🤓🤓🤓  
   
First, let´s make your result table more friendly!  
  
The results table from DESeq2 has more than 32.000 lines!!!!. This is basically the number of genes that pass the initial filters and were statistically tested...Of course, and as well bioinformaticians that we are, we will not go and look at the table line-by-line.  

# Customizing Results table:  

## Extract Gene name from BioMart hub at Ensembl WebSite
To have a better idea about the genes modulated, we will incorporate the gene name into the result table. To do so, we need to get a database where we have the Ensembl ID + Gene names. 

To do so, we will use the Hub tool called BioMart, which allows crossing different databases in order to have the most complete annotation possible.

* Go to https://www.ensembl.org/biomart/martview/b4bbeb94c2b3bafeeead79eca27cf925  
* CHOOSE DATABASE --> **Ensembl Genes 106** 
* CHOOSE DATASET -->  Zebrafish genes (GRCz11)  
* Now, in the menu at the left select Filters, and attributes  
    * Click in **Filters** --> GENE --> Input external references ID list --> Gene stable ID 
  
<img src=https://user-images.githubusercontent.com/106590793/173190025-d81fabb3-81f6-4123-b437-471d2f8ff86f.png width="80%" height="80%">  
  
* Click in **Attributes** --> GENE --> **Select Gene stable ID** and **Gene name**  
* Click in Results  
* To Export the results, select: Export all Results to --> **File** --> **TSV** --> Click in **Unique results only**  (save the file in your computer, we will imported to Galaxy)  
  
  
<img src=https://user-images.githubusercontent.com/106590793/173190534-485df1d9-7482-42d5-9170-a04a53fe5615.png width="80%" height="80%"> 

  
## Importing Gene Names to Galaxy  
  
* Go to Galaxy and click on Upload Data  
    * Choose local files --> browse to the file we have downloaded using biomart  (Set as name: Gene Names) --> Start 

## Incorporate Gene Names into your table  
* Go to the tools menu in Galaxy  
    * GENERAL TEXT TOOLS --> Join, Subtract, and Group --> **Join two Datasets**  
    * Join: Select table extracted "Gene_Names"
    * Using column: **Column:1**  
    * with: Select **DESeq2 result file**  
    * and column: **Column:1**  
    * Keep all the rest of options in "NO"  
    * Click Execute  
  
* Once the output is ready in you history, you can rename it (e.i. DE_table)  

## Get your differential expressed genes and add the normalized count
* Go to GENERAL TEXT TOOLS --> Filter and Sort --> **Filter**   
    * Filter --> DE_Table  
    * With following condition --> c9 < 0.05 (column 9 correspond to the p-adj value)  
    * Number of header lines to skip  0  
* Execute  
* Change the name of your table to DE_Genes  
  
* Go to the tools menu in Galaxy  
    * GENERAL TEXT TOOLS --> Join, Subtract, and Group --> **Join two Datasets**  
    * Join: Select table extracted "DE_Genes"
    * Using column: **Column:1**  
    * with: Select **Normalized counts**  
    * and column: **Column:1**  
    * Keep all the rest of options in "NO"  
    * Click Execute  

* Change the name of your table to DE_Genes_final table and download the file to your computer  
* Open excel in your computer and perform the following actions:
    * Click on Open a file and look for the table  
        * file origin --> 20127: US-ASCII  --> Next 
        * Select Delimiters --> Tab --> Next  
        * Adavanced... --> Advanced Text Import Settings 
            * Decimal Separator -->  . (change for a dot)  
            * Thousands separator --> , (change for a comma) --> OK --> Finish
* With this the decimal will be imported correctly  

<img src=https://user-images.githubusercontent.com/106590793/173195302-4a686d8e-f725-4ccf-95bb-90a114211e1b.png width="80%" height="80%">  
  
  
* Remove C and J columns in the excel file
* Add a header line following:
    * Column A --> Ensembl ID  
    * Column B --> Gene Name  
    * Column C --> Base mean  
    * Column D --> Log2FC  
    * Column E --> StdErr  
    * Column F --> Wald-Stats  
    * Column G --> P-values  
    * Column H --> P-adj  
    * Column I --> WT1  
    * Column J --> WT2  
    * Column K --> WT3  
    * Column L --> MUT1  
    * Column M --> MUT2  
    * Column N --> MUT3  
  
* Save the table as excel file  
  
  

<img src=https://user-images.githubusercontent.com/106590793/173195721-ee355be8-caa7-4f29-84d0-6eb01bd56696.png width="80%" height="80%">  
  
  
  
* Based on the column Log2FC sort genes from largest to Smallest  
* Copy the positive and Paste it into a new sheet called Upregulated  
* Do the same for the negative values, this time the new sheet is called Downregulated  
**Now you have divided your DE genes by Up and Downregulated**  

> How many Up-regulated genes do we have?  
> How many Down-regulated genes do we have?  
> Identify the Top 10 Upregulated and Downregulated genes

## GO analysis of the top 10 genes regulated  
  




# Gene Enrichment Analysis  

  
* Upload a table that has the ZFIN






    






   
  
