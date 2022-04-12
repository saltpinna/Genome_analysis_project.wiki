## FastQC results before trimming

**Forward sequence:**
![image](https://user-images.githubusercontent.com/98013379/160858198-774cb6bb-c741-4304-90ba-401bd8154d0e.png)

The Forward sequence reads had high quality scores over all bases in the reads, Phred scores varying between 32 and 40. There is a slight dip in quality towards the beginning and end of the reads. 


**Reverse seqeunce:**
![image](https://user-images.githubusercontent.com/98013379/160858269-48ec7664-fa4e-4253-88e6-e7996c471ddc.png)

The Reverse sequence reads have bad quality at the ends of the reads, and the same dip in quality can be seen as for the Forwards strand towards the beginning of the reads. 

## Trimming with Trimmomatic

Because of the decrease in Phred scores towards the ends of the sequence reads, trimming was performed using Trimmomatic, including LEADING, TRAILING and MINLEN settings. The script used for this is called Trimmomatic_script.sh and can be found under code/scripts. The reads provided with the article were in fact already trimmed, so this was not necessary in order to remove the adapters. Trimming was performed to increase the quality score of the reads used for assembly. 


## FastQC results after trimming

**Forward sequence:**
![image](https://user-images.githubusercontent.com/98013379/162984350-ae5bbf8c-b2c8-46a6-ad03-d3e6a297150f.png)

The forward reads do not show the same decrease in quality towards the ends of the reads as before trimming, and the Phred scores are more centered around 36 which was used as a threshold in the script. 


**Reverse seqeunce:**
insert image