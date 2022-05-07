Differential expression analysis was performed using BWA, htseq and Deseq2

## Read mapping
Mapping was done using the BWA alignment tool. The scripts used for this (in BH and serum samples) can be found under code/BWA_BH.sh and code/BWA_Serum.sh. These scripts result in bam-files which are then the input for htseq read counting.


## Read counting
Read counting was performed using htseq. 