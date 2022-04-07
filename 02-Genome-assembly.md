Canu was used to perform the Genome assembly using the long reads from PacBio. The script used for this can be found under code/scripts and is called Canu_script.sh. The prefix of the result files was set to "genome_assembly_canu" and the output directory was defined, as well as an approximate length of the genome. The sequencing technique used was set to PacBio and lastly, the path to the directory containing the raw read files was stated. 

The assembly resulted in 9 contigs, 0 bubbles and 36 unassembled sequences. The longest contig was 2775620 nt which correspons well to the chromsome size found in the article (2.765 million nt), which speaks for this being the chromosome of the bacteria. Shorter contigs are likely to correspond to plasmids in the bacteria. 

**Questions**

**What information can you get from the plots and reports given by the assembler (if you get any)?**

**What intermediate steps generate informative output about the assembly?**

**How many contigs do you expect? How many do you obtain?**

**What is the difference between a ‘contig’ and a ‘unitig’?**

**What is the difference between a ‘contig’ and a ‘scaffold’?**

**What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**

**Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

**How different do different assemblers perform for the same data?**