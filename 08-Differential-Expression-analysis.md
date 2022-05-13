Differential expression analysis was performed using Deseq in R and the script used for this can be found under code/Deseq2_script.r. This resulted in a... file. A python script was then used to extract the 10 most down- and up regulated genes as well as their gene name and annotation from the annotation file. This script can be found under code/finding_min_max_regulated.py, and the result is a csv file containing the following table listing the most down- and up regulated genes in ...

INSERT TABLE

## Questions
**If your expression results differ from those in the published article, why could it be?**

**How do the different samples and replicates cluster together?**

**What effect and implications has the p-value selection in the expression results?**

**What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?**

**Do you need a normalization step? What would you normalize against? Does DESeq do it?**

**What would you do to increase the statistical power of your expression analysis?**
