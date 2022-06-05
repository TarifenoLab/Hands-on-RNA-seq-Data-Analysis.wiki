In the RNA-seq analysis, it is fundamental to know from which gene is coming to every sequence of our data. To enlighten this question, we will perform the Alignment of our reads to the zebrafish reference genome.  

## Spliced mapping  

An important characteristic of the eukaryotic transcripts is that most of them are spliced, for that reason, during the alignment to the genome we have to consider that some of our reads will span introns. Due to this condition, we will classify reads in two categories:  

* Reads aligning mature exons - Those ones align perfectly to the reference genome (called non-spliced reads).  
* Reads spanning splicing junctions - Those ones will align with "gaps" to the reference genome (called spliced reads).  


 
<img scr=https://user-images.githubusercontent.com/106590793/172069843-4725c6bd-5e6e-45da-9af3-ebac1f66129b.png >

