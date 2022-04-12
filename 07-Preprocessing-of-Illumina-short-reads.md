## FastQC results before trimming

**Forward sequence:**
![image](https://user-images.githubusercontent.com/98013379/160858198-774cb6bb-c741-4304-90ba-401bd8154d0e.png)

The Forward sequence reads had high quality scores over all bases in the reads, Phred scores varying between 32 and 40. There is a slight dip in quality towards the beginning and end of the reads. 


**Reverse seqeunce:**
![image](https://user-images.githubusercontent.com/98013379/160858269-48ec7664-fa4e-4253-88e6-e7996c471ddc.png)

The Reverse sequence reads have bad quality at the ends of the reads, and the same dip in quality can be seen as for the Forwards strand towards the beginning of the reads. 

## Trimming with Trimmomatic

Because of the decrease in Phred scores towards the ends of the sequence reads, trimming was performed using Trimmomatic, including LEADING, TRAILING and MINLEN settings. The script used for this is called Trimmomatic_script.sh and can be found under code/scripts.


## FastQC results after trimming

**Forward sequence:**
insert image

**Reverse seqeunce:**
insert image