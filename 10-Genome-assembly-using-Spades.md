As an extra analysis, a second assembler was used to assemble the genome based on Illumina short reads and Nanopore long reads. Spades was used for this, which takes as input both short and long reads and combines them in the assembly. The script used for this can be found under code/Spades_script.sh and the resulting files under results/spades. 

Quality evaluation using Quast outputs this report:
![image](https://user-images.githubusercontent.com/98013379/167247911-1e3cfac6-e683-4e7c-b17b-904074833c30.png)

Quality evaluation using Mummer resulting Mummerplot:
![image](https://user-images.githubusercontent.com/98013379/167867688-d78f0d72-05c2-4010-acac-0f667a897f51.png)
