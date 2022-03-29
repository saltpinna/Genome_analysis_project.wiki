### **Project goals**

This project aims to examine how the bacterium E. faecium can survive in human serum and what genetic factors are involved in this. Another goal is to find out more about the virulence of the bacterium and what genes are up- or down-regulated during this process. 


### **Analyses and workflow**

The main steps of the analysis are presented in the flowchart below:

![image](https://user-images.githubusercontent.com/98013379/160544027-c13ed931-03ea-4cef-b0f0-092d7ff056c0.png)


1. **_Read quality control and genome assembly_**: The long reads from the PacBio sequencing are assembled

   Software: Canu

   Input data: PacBio FASTQ files

   Output data: Assembly

   Estimated time: 4,5 h


2. **_Assembly quality evaluation_**

   Software: Quast

   Input data: Assembly

   Output data: Summary report with quality score for the genome assembly

   Estimated time: 15 min


3. **_Structural and functional annotation_**: We get information about the structure and function of different parts of the genome by annotation

   Software: Prokka

   Input data: Assembly

   Output data: Structural and functional information

   Estimated time: 5 min


4. **_Synteny comparison_**: The assembled genome is compared to a closely related reference genome to evaluate the quality of the assembly

   Software: Nucleotide BLAST

   Input data: Nucleotide sequence of assembly & reference genome

   Output data: Alignment score

   Estimated time: 15 min


5. **_Differential Expression Analysis_**: 

   **A**: **Mapping of RNA sequence data to the assembled genome**

   Software: BWA

   Input data: Assembly & RNA sequence data (paired end reads)

   Output data: Alignment file

   Estimated time: 30 min


   **B**: **Analysis of up- and down regulated proteins by measuring gene expression**

   Software: Htseq

   Input data: Alignment file

   Output data: Information on what genes are down- and up regulated

   Estimated time: 2-7 h


   **C**: **Comparison of fold change and plotting of result**

   Software: Deseq2

   Input data: Information on what genes are down- and up regulated

   Output data: Plot

   Estimated time: Variable



If time allows, additional analyses will be performed:
* Genome assembly with Illumina and Nanopore reads in Spades
* Additional assembly evaluation using MUMmerplot & BCFtools


### Time Frame

Checkpoints:


19/4: Genome assembly & genome annotation finished

27/4: Comparative genomics finished (Synteny)

11/5: Differential expression analysis finished (RNA mapping + fold change comparison + plots)


All analyses should be finished running by 11/5, so that there is enough time to analyze the results and prepare for the final presentation. 


### Data management and storage

● What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)

● How will you organize your data? (see “Project Org
anization”)