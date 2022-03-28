### **Project goals**

This project aims to examine how the bacterium E. faecium can survive in human serum and what genetic factors are involved in this. Another goal is to find out more about the virulence of the bacterium and what genes are up- or down-regulated during this process. 


### **Analyses and workflow**

The main steps of the analysis are presented in the flowchart below:
![image](https://user-images.githubusercontent.com/98013379/160411174-ad96ab88-1e9f-4a25-8154-c72d5d801a3f.png)

1. **Read quality control and genome assembly**: The long reads from the PacBio sequencing are assembled

   Software: Canu

   Input data: PacBio FASTQ files

   Output data: Assembly

   Estimated time: 


2. **Assembly quality evaluation**

   Software: Quast

   Input data: Assembly

   Output data: Summary report with quality score for the genome assembly

   Estimated time: 


3. **Structural and functional annotation**: We get information about the structure and function of different parts of the genome by annotation

   Software: Prokka

   Input data: Assembly

   Output data: Structural and functional information

   Estimated time: 


4. 


● What type of analyses will you perform in order to answer these questions? And in
which order? Which softwares will you use? Are there any time bottlenecks? If so,
can you identify any analyses that will require longer times?
● What is the time frame for your project? Can you define some time checkpoints for
when you should have finished certain analyses? When do you need to have finished
running all the softwares so you can start to analyze the data?
● What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)
● How will you organize your data? (see “Project Organization”)