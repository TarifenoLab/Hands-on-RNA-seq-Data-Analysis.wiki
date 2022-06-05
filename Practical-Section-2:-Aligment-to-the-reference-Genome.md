In the RNA-seq analysis, it is fundamental to know from which gene is coming to every sequence of our data. To enlighten this question, we will perform the Alignment of our reads to the zebrafish reference genome.  

## Spliced mapping  

An important characteristic of the eukaryotic transcripts is that most of them are spliced, for that reason, during the alignment to the genome we have to consider that some of our reads will span introns. Due to this condition, we will classify reads in two categories:  

* Reads aligning mature exons - Those ones align perfectly to the reference genome (called non-spliced reads).  
* Reads spanning splicing junctions - Those ones will align with "gaps" to the reference genome (called spliced reads).  

![step2 1](https://user-images.githubusercontent.com/106590793/172069876-bde39bb3-bb7e-4058-a697-615e18b7cf2c.png)  

  
Programs that perform read spliced alignments (called spliced mappers/aligners) have been developed in order to efficiently map to reference genome reads derivating from transcripts such as matures mRNAs.


