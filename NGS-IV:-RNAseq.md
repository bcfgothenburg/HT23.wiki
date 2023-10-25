_Course: HT23 Analysis of next generation sequencing data (SC00204)_
<hr>

**The purpose of this exercise for you to become familiar with the workflow used to analyze RNAseq expression sequencing data.**

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/HT22/blob/main/img/genexpAndPathway.png" width="70%"></p>

***

## The Data

The dataset is a treatment comparison in parathyroid tumors and it is publicly available from the article by [Felix Haglund et al., “Evidence of a Functional Estrogen Receptor in Parathyroid Adenomas”, J Clin Endocrin Metab, 2012](https://www.ncbi.nlm.nih.gov/pubmed/23024189). 

The purpose of the experiment was to investigate the role of the estrogen receptor in parathyroid tumors. The investigators derived primary cultures of parathyroid adenoma cells from 4 patients. These primary cultures were treated with diarylpropionitrile (DPN), an estrogen receptor β agonist, or with 4-hydroxytamoxifen (OHT). RNA was extracted at 24 hours and 48 hours from cultures under treatment and control. We will only focus on one time point (48 hrs).

| Treatment | sample (P1) | sample (P2) | sample (P3) | sample (P4) |
|------|-------------|-------------|-------------|-------------|
| Control  | SRS308866 | SRS308872 | SRS308878 | SRS308883 | 
| DPN  | SRS308868 | SRS308874 | SRS308880 | SRS308885 | 
| OHT  | SRS308870 | SRS308876 | SRS308882 | SRS308887 | 

## The server 

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users):
```
    ssh -Y your_account@remote_server
```

Modules are a great way to have different versions of the same program. Load the following modules so we can access the programs we will be using without needing to write the absolute path. Use ```module load _program_name/version``` for the following programs (you can list all of them in the same line, for less typing):


```

blast+/2.14
fastqc/0.12.1
igv/2.16.1
multiqc/1.14
rseqc/5.0.1
samtools/1.17
subread/2.0.6


```

* If you would like to know which modules are loaded, type ```module list```
* If you want to remove a module (maybe you are using the incorrect version) use ```module unload program_name/version```
* And if you want to know which programs are installed in any server go for ```module avail```

## Bash scripting

Here we give an example on how you would use bash scripting on antares which uses SGE for the job schedule system. 

Bash Scripts can be used to queue in jobs on nodes. Basically it is a text file containing the commands you will run and the adress to where you want to run it. Right now you are in the login node. If you type ```qstat -u '*' -f``` you can list all nodes and their amount of cores. We have 3 nodes at the server with 16 cores each.

<p  align="center">
<img src="https://github.com/bcfgothenburg/Images/blob/master/NGS_RNAseq_AntaresNodes_empty.png" width="70%"></p>


```

all.q@barteldan.sa.gu.lcl
all.q@damogran.sa.gu.lcl
all.q@eadrax.sa.gu.lcl

```

With heavy jobs that takes long time or require a lot of cores it is important to use the nodes instead of the loign node. Below is an example of a bash script that generates an index file for your bam file. The script is called ```runSamtoolsIndex.sh```.

```

#!/bin/bash -l

#$ -N samtools 
#$ -j y
#$ -cwd
#$ -pe mpi 1 
#$ -q all.q


module load samtools/1.17 # load the required modules

echo "

samtools index $1 # print the command

"

samtools index $1 # Running the command, $1 means the first user input 

echo "Fin"

```

You would run this script by typing ```qsub Path/to/runSamtoolsIndex.sh Path/to/bamfile``` into the terminal. Dont forget that you could check the jobs using ```qstat -u '*' -f ```.

<p  align="center">
<img src="https://github.com/bcfgothenburg/Images/blob/master/NGS_RNAseq_AntaresNodes_samtools.png" width="70%"></p>

Things can always go wrong, to kill the job you can use ```qdel jobid```.
So in the example above if the job called samtools went wrong, you see the jobid to the left. Then you can kill it using ```qdel 132```.

You now have a bash script that you can reuse anytime you want to generate an index for your alignment file which is great. It will save you alot of time. But you might have many bamfiles. To increase the speed further you can use the forloop. The idea is to loop through all files that end with *bam, for every bamfile you will submit your bash script.

Below is an example on how you would do this. 

```

for i in *bam; do qsub Path/to/runSamtoolsIndex.sh $i; done

```

Finally scripting in this practical is ```optional```, if you want to try it out please go ahed! 

## Alignment QC

As you have already performed the quality filtering and alignment steps in previous exercises, we are taking on the analysis from the alignment files. So, just to refresh our minds:

>Q1. What are the typical steps you perform to obtain the alignment file? 

_Note: Due to time limit, we will be working with a subset of the data, that corresponds to ``chr21``. Besides, we will be practicing using the **for loop** to automate tasks since we are dealing with 12 samples and it would be a lot of typing if you do one sample at the time!_


Create an ``RNAseq`` folder in your home directory. 

Within it, create the folders ``db``, ``Alignment`` and ``Counts``.

Create links to:

1. Alignment files from ``/home/ftp_courses/NGS/RNAseq/Alignment_chr21/`` to your ``Alignment`` directory. You can use a _**for loop**_ for this:

```
for i in /home/ftp_courses/NGS/RNAseq/Alignment_chr21/*; do ln -s $i Alignment/; done

```

2. Database files from ``/home/ftp_courses/NGS/RNAseq/db`` to your ``db`` directory. You can also use a _**for loop**_ if you want, follow the example above.

## Alignment QC with samtools

[Samtools](http://www.htslib.org/doc/samtools.html) is a great tool to gather the alignment statistics. 

Go into your ``Alignment`` directory and ``index`` your BAM files:

```
samtools index YOUR_BAM_FILE
```

_NOTE: Remember that we can use a_ **loop** _to run a command on multiple samples. See below how you can do it for the ``flagstat`` command:

```
for i in  *.bam; do samtools flagstat $i > ${i%.bam}.flagstat; done
```

_NOTE2: if you want to can also try create a bash script for this, if you are stuck go back and check the bash scripting part again. 

Now, create ``idxstats` files for each sample:, create statistic files using ``flagstat`` files and ``idxstats`` for each sample:

```
samtools flagstat YOUR_BAM_FILE > YOUR_BAM_FILE.flagstat
samtools idxstats YOUR_BAM_FILE > YOUR_BAM_FILE.idxstats
``` 

Run also ``fastqc`` on each sample, using the following CMD line: 

```
fastqc YOUR_BAM_FILE
```

When all these statistic reports are generated, merge them using ``multiqc``:

```
multiqc .
```

Have a look at the ``multiqc HTML report``.

>Q2. Which sample has the largest amount of total reads? How many reads? 

>Q3. What is the overall sequencing quality? 

The header of the alignment file contains information of used chromosomes, as well as command lines used to generate the ``BAM`` file among others. This can be handy if you don't know how the alignment was created. Use ``samtools view`` with the ``-H`` flag to display the header (dont forget to load the samtools modele first! ):

```
samtools view -H YOUR_BAM_FILE
```

>Q4. Which aligner was used to map the reads? Which organism and version are we using?


## Alignment QC using RSeQC 

[RSeQC](http://rseqc.sourceforge.net/) is a program consisting of multiple python scripts that can give you information about the quality of your data. 

The script ``infer_experiment.py`` from ``RSeQC`` is really handy when you want information about what kind of library protocol has been used (paired end, single end, stranded, non stranded). 

Before running ``RSeQC``, let's prepare the reference gene model file (``-r``):

* ``hg38_RefSeq.bed`` has the annotation for all genes, but since we are just focusing on ``chr21``, it will be quicker to have a subset of the ``bed`` file. 
     * Create a new file with only genes belonging to ``chr21`` (use ``grep`` or ``awk``)
     * Save it as ``hg38_RefSeq_chr21.bed`` under your ``db`` directory

Run ``$SUBREAD_HOME/infer_experiment.py``. Try to use a _for loop_ to automate your analysis:

```
$SUBREAD_HOME/infer_experiment.py -r LOCATION_OF_YOUR_FILE/hg38_RefSeq_chr21.bed -i YOUR_BAM_FILE > YOUR_BAM_FILE.infer_experiment
```

>Q5. What RNA-seq experiment design did you infer?. You can check the documentation if you need help to interpret the results

Sometimes you can have problems with the RNA being fragmented (e.g degraded). You can detect this by having more coverage over the one end of the gene compared to the other. You can visualize this by using ``$SUBREAD_HOME/geneBody_coverage.py``:

```
$SUBREAD_HOME/geneBody_coverage.py -i BAM_FILE1,BAM_FILE2,BAM_FILE3,... -r LOCATION_OF_YOUR_FILE/hg38_RefSeq_chr21.bed -o geneBodyCoverage.pdf &
```

The fragmentation analysis is really slow (it will take around 30 mins to complete on our small dataset). To save time we are running the script in the background (using a  ``&`` at the end of your command) and return to have a look when it is done. 

>Q6. Do you think we have a problem with fragmentation? Have a look at the ``curves.pdf`` plot

Another useful metric is to know where the reads have mapped. Since RNAseq data targets mRNA, we do not expect to have a lot of sequencing data in introns for instance. Use ``$SUBREAD_HOME/read_distribution.py`` on your ``bam`` files.


```
$SUBREAD_HOME/read_distribution.py -i YOUR_BAM_FILE -r LOCATION_OF_YOUR_FILE/hg38_RefSeq_chr21.bed > YOUR_BAM_FILE.distribution
```
>Q7. Which feature has the most reads, does that correlate with the type of sequencing we have?

## Investigating the BAM file

We can also use [samtools](http://www.htslib.org/doc/samtools.html) to inspect and filter alignment files. So let's try it.

### Extracting reads

Use ``samtools view`` with the flag for filter ``-f`` to extract all the unmapped reads from the ``SRS308866_Aligned.sortedByCoord.out.bam`` in ``/home/teacher5`` and save to a new file. You can use [this](https://broadinstitute.github.io/picard/explain-flags.html) page to find the correct value to ``-f``. The flag values are found in the second column in the alignment file and contains the properties of the different reads (mapped, unmapped, first in pair, mapping strain etc).  

Extract all mapped read from chr5 and save it as ``SRS308866_chr5_Aligned.sortedByCoord.out.bam``. Don't forget to create the corresponding index file.

>Q8. How many unmapped reads did you have? How many reads are mapped to chr5? 

### Investigating unmapped reads

From the unmapped file extract the unmapped read SRR479053.3428. 

>Q9. Why didn't this sequence mapped to our reference genome? Hint: Use blastn to identify the origin of this sequence. Full blastn database is found here ``/home/teacher5/db_nt_2019/nt``. You need to save the unmapped read as a fasta file and input it as a query in the search. Read more about blastn by typing ``blastn -h`` in the terminal.  

### Understanding CIGAR string

Let's have a look at the CIGAR string, which contains information about how the read mapped. For instance, an ``M`` means a match while an ``N`` means that there has been a splice in the alignment compared to the reference. The ``N`` is very common in RNA-seq.

Extract the reads that match the ``SRR479053.13403051`` identifier from ``SRS308866_Aligned_chr5.sortedByCoord.out.bam``. Have [this](https://broadinstitute.github.io/picard/explain-flags.html) page in mind.

Have a look at the CIGAR string (column 6). 

>Q10. Explain the CIGAR string

Now have a look at the reads that match the ``SRR479053.3965599`` identifier. 

Here you can find an ``S``, which stands for soft clipping. Soft clipping happens when the first part of the read is clipped away while the second part of the read maps perfectly. This might be due to many things: there might be a drop in the sequencing quality or a problem in the alignment. However this might also be a clue about possible fusions (one part of the gene being inserted somewhere else in the genome). Have this in mind when we are going to the following section about IGV. 

### Visualization with IGV 

Load ``SRS308866_chr5_Aligned.sortedByCoord.out.bam`` into [IGV](http://software.broadinstitute.org/software/igv/). Make sure that you have the alignment file and the indexed file in the same folder.

>Q11. Is the alignment stranded or not? Does it agree with what you found using the ``infer_experiment.py`` script? 

Zoom in so you can see the ``SRR479053.3965599``

* Tips 1: Remember that the position of that read is chr5:10250370
* Tips 2: You can select a read by rightclick the read track, and click select by name... (type the readname there).

>Q12. To which region does the ``N`` of the CIGAR string corresponds to? Would you have a higher/lower proportion of ``Ns`` in your alignments if you would've mapped towards the transcriptome instead of the entire reference genome?

Now let's have a look a the soft clipped reads. Go to ``View -> Preferences -> Alignments -> Show soft-clipped bases`` if it is not already enabled. 

Zoom in to ``SRR479053.3965599``.

* Tips 1: Remember that the position of that read is chr5:14651936
* Tips 2: You can select a read by rightclick at the read track, and click select by name... (type the readname there).

>Q13.  What is the nucleotide sequence that has been soft-clipped? 

## Gene counts
Lets go back to our original alignment files of chromosome 21.

The next step is to count the amount of reads aligned towards the genes in the reference genome so we can assess gene expression. 

There are multiple tools to extract the gene counts, here we will be using [featureCounts](http://subread.sourceforge.net/), one program from the ``Subread`` package which comprises a suite of software programs for processing next-gen sequencing read data.

Run ``$SUBREADFC_HOME/featureCounts`` on your ``bam`` files. Use ``Homo_sapiens.GRCh38.90.chr21.gtf`` as the reference ``gtf`` file, which contains the feature (exon/genes) coordinates in the reference genome. Dont forget to set the flags for paired-end data and for unstranded data. Save the results in your ``Counts`` directory and go to that location:

```
$SUBREADFC_HOME/featureCounts -p -s FLAG_FOR_UNSTRANDED_DATA -t exon -a LOCATION_OF_YOUR_FILE/Homo_sapiens.GRCh38.90.chr21.gtf -o COUNTS_DIRECTORY/21.counts YOUR_BAM_FILES_SEPARATED_BY_SPACE
```

Familiarize yourself with the ``*.counts`` output files and answer the following:

>Q14. How many genes have no expression across all samples?
 
## Paired DE analysis (DESeq2)

``DESeq2``, one of the statistical packages to perform DE analysis, needs a count matrix of the raw counts as input. A count matrix is a table where the columns represents the samples and the rows represents the genes. Create such a matrix from the count file from the featureCounts step. 


>Q15. What are the dimensions of your matrix? 


Now you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution. In this exercise you will try some different design options.

You have created a count matrix that contains only ``chr21``. For this part of the analysis you will use the entire dataset. Copy the files ``all_counts.txt`` and ``sample_description.txt`` from ``/home/teacher5/rnaseq/DE`` to your local computer. Remember you can use ``scp <origin> <target>``.

Start ``R`` in your local computer.

Select your working directory (where you have the ``all_counts.txt`` file) by clicking:

``Session -> Set Working Directory -> Choose directory``


Let's load the program ``DESeq2`` and read the count data (``all_counts.txt``) and information about the samples (``sample_description.txt``):

```r
# loading library
library(DESeq2)
library(ggplot2)

# reading data
counts <- read.delim("all_counts.txt", row.names=1)

# look at the data
head(counts)                                             
samples <-read.delim("sample_description.txt")

# check what information you have about the samples 
samples                                                  

# make sure patient number is not numeric
samples$patient <-as.factor(samples$patient)      
```

### Single factor design  

Run the following design, where we are only taking into account the treatment for comparing the samples:  

```r

ds <- DESeqDataSetFromMatrix(countData = counts, 
                             colData   = samples, 
                             design    = ~treatment)
# check data
data.frame(colData(ds))                                  

# run the DE analysis
dst <- DESeq(ds)                                         
dst

```

Now let's transform the data using ``vst`` (variance stabilizing transformation) in a form that makes it more suitable for clustering and visualization. Then plot the results of the Principal Component Analysis:  

```r
# blind means the dispersion will not be recalculated
vsd <- vst(dst, blind=FALSE)
# Plotting the PCA
plotPCA(vsd, intgroup=c("patient", "treatment"))
```

>Q16. What does the PCA plot tell you? What type of data cluster together?
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

The data clusters based on patient, this means that the main difference is between patients not within the treatments. This means that you need to take the pairing into account!


```
</details><br>
-->
You can customize the PCA plot, to better visualize the different samples:  

```r
# obtaining the PCA values
pcaData <- plotPCA(vsd, 
                   intgroup   = c("treatment", "patient"), 
                   returnData = TRUE)

# Calculating the variance
percentVar <- round(100 * attr(pcaData, "percentVar"))

# Plotting the PCA
ggplot(pcaData, aes(PC1, PC2, color=treatment, shape=patient)) +
  geom_point(size=3) +
  xlab(paste0("PC1: ",percentVar[1],"% variance")) +
  ylab(paste0("PC2: ",percentVar[2],"% variance")) + 
    coord_fixed()

```

Another way to visualize the clustering of the samples is by applying the ``dist()`` function to the transpose of the transformed count matrix to get sample-to-sample distances, and then provide a hierarchical clustering (hc) to the heatmap function based on the sample distances:  

```r
# Calculating per sample not per gene
sampleDists <- dist(t(assay(vsd)))

suppressMessages(library("RColorBrewer"))

# Calculating distances
sampleDistMatrix <- as.matrix(sampleDists)

# Prettifying sample names
rownames(sampleDistMatrix) <- paste(dst$treatment, dst$patient, sep="-")
colnames(sampleDistMatrix) <- rownames(sampleDistMatrix)

# SELECT ONE PALETTE: Reds, Blues, Greens, Purples, Oranges or Greys
colors <- colorRampPalette( rev(brewer.pal(9, "Blues")) )(255)

suppressMessages(library(pheatmap))

# printing heatmap
pheatmap(sampleDistMatrix,
         clustering_distance_rows=sampleDists,
         clustering_distance_cols=sampleDists,
         col=colors)
```

>Q17. Is the hierarchical clustering in accordance with the PCA?
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

Yes still see the clustering based on the patients


```
</details><br>
-->

Let's have a look at the results from the DE analysis:  

```r
# results generated during the DE analysis
resultsNames(dst)

# extracting DPN_vs_Control
res_DPN <-results(dst, name="treatment_DPN_vs_Control")

# look at 10 most associated for DPN treatment
head(res_DPN[order(res_DPN$padj),], 10)
```

>Q18. Do you find any significantly (padj < 0.05) differentially expressed genes?


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

Nothing is significant based on adjusted p-values


```
</details><br>
-->

Another way to visualize the amount of significant genes is by plotting a histogram of the adjusted pvalues:  

```r
# Creating histogram of padj
hist(res_DPN$padj, 
     breaks = 100, 
     col    = "skyblue", 
     border = "slateblue", 
     main   = "res_DPN", 
     xlab   = "padj", 
     xlim   = c(0,1))

res_DPN$padj
```

Do the same visualization, but now extracting ``OHT_vs_Control``. _Hint: You can just replace each ``DPN`` in the code above with ``OHT``_  


```r
res_OHT <-results(dst, name="treatment_OHT_vs_Control")
head(res_OHT[order(res_OHT$padj),], 10)

hist(res_OHT$padj, 
     breaks = 100, 
     col    = "skyblue", 
     border = "slateblue", 
     main   = "res_OHT", 
     xlab   = "padj", 
     xlim   = c(0,1))
```

>Q19. Do you find any significantly (padj < 0.05) differentially expressed genes in res_DPN and res_OHT?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

No significant genes in either res_DPN or res_OHT

```
</details><br>

-->
### Multifactor design  

Now we will try to do a paired analysis instead, since we have information for the same patient for different treatments.  

```r
# setting the design
dsp <- DESeqDataSetFromMatrix(countData = counts, 
                              colData   = samples, 
                              design    = ~patient + treatment)
# running the analysis
dsp <- DESeq(dsp)

# Comparisons automatically generated
resultsNames(dsp)

```
>Q20. Which comparisons are available through this design?
<!--                               
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

patient_2_vs_1
patient_3_vs_1
patient_4_vs_1
treatment_DPN_vs_Control
treatment_OHT_vs_Control

```
</details><br>
-->								  

Let's extract ``DPN_vs_Control``:  

```r
# extracting results
res_DPN_paired <-results(dsp, name="treatment_DPN_vs_Control")  

# selecting with 0.01 as threshold
res_DPN_paired_sig <- res_DPN_paired[ which(res_DPN_paired$padj < 0.01), ]

# checking data
head(res_DPN_paired[order(res_DPN_paired$padj),], 10)

dim(res_DPN_paired[which(res_DPN_paired$padj < 0.05), ])

```
>Q21. Do you find any significant DEG now when using this paired design instead?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

Yes we find 138 significant genes based on padjusted < 0.05

```
</details><br>

-->
>Q22. Generate a histogram of the adjusted values for this paired design and compare it to the one from the previous design. Why are they different?

<!--

```r
hist(res_DPN_paired$padj, 
     breaks = 100, 
     col    = "skyblue", 
     border = "slateblue", 
     main   = "res_DPN",
     xlab   = "padj", 
     xlim   = c(0, 1))

```

<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

We now have some at the 0.00 treshold of the padj. Most is still not significant though.


```
</details><br>

-->
Now, check the statistically significant genes:  

```r
# selecting with 0.01 as threshold
res_DPN_paired_sig <- res_DPN_paired[ which(res_DPN_paired$padj < 0.01), ]

# checking data
res_DPN_paired_sig
```
>Q23. How many genes have an adjusted p-value < 0.01? 

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

67 st genes

```
</details><br>

-->
Follow the same procedure, and extract ``DPN_vs_Control`` (you can just replace each ``DPN`` in the code above with ``OHT``)  


```r
res_OHT_paired <-results(dsp, name="treatment_OHT_vs_Control")  

# selecting with 0.01 as threshold
res_OHT_paired_sig <- res_OHT_paired[ which(res_OHT_paired$padj < 0.01), ]

# checking data
res_OHT_paired_sig
```

>Q24. How many genes have a adjusted p-value < 0.01?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}


9 significant genes in the OHT comparison

```
</details><br>

-->
You can can investigate if there are common genes:  

```r
intersect(rownames(res_DPN_paired_sig),rownames(res_OHT_paired_sig))
```

And make a graphical representation:  

```r
library("ggvenn")

# gene names
ggvenn(list(DPN=rownames(res_DPN_paired_sig),
            OHT=rownames(res_OHT_paired_sig)),   
       fill_color = c("red", "blue"))
```

>Q25. How many genes are statistically significant and are shared among the treatments? Briefly describe the function of these genes.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

There are 3 significant genes that are shared in the treatments these are 

ENSG00000142192 - App gene, amyloid beta precursor protein 
ENSG00000189060 - H1-0, linker histone 
ENSG00000221869 - CEBPD, CCAAT enhancer binding protein delta 

```
</details><br>
-->

**Not all pairwise comparisons are rendered in the default analysis**. Therefore, if you are interested in one comparison that hasn't been calculated, you just need to use the ``contrast`` argument. For instance, to check differences between the two treatments **DPN** and **OHT** :  

```r
# calculating extra comparison
res_DPN_OHT_paired<-results(dsp,contrast=c("treatment","DPN","OHT"))

# checking data
head(res_DPN_OHT_paired[order(res_DPN_OHT_paired$padj),], 10)
```
Checking the statistically significant genes:

```r
# filtering based on 0.01 
res_DPN_OHT_paired_sig <- res_DPN_OHT_paired[ which(res_DPN_OHT_paired$padj < 0.01), ]

# checking data
res_DPN_OHT_paired_sig
```

>Q26. How many genes have a adjusted p-value < 0.01 between treatments?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

41 significant genes comparing the treatment DPN and OHT

```
</details><br>
-->

You can also generate an ``MA plot`` to visualize the log2 fold changes vs the mean normalized counts of all genes (dots in the plot), where a red dot shows statistically significant genes:  

```r
plotMA(res_DPN_OHT_paired, 
       main="res_DPN_OHT_paired",
       cex=0.8, 
       ylim=c(-3,3))
```

>Q27. What does the triangles in the graph mean?
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

Triangles means that those genes are outside of the border of the log2 foldchange so here larger then 3 and smaller then -3 i log2 foldchange. 

```
</details><br>

-->
Modify the ``ylim`` parameter so you include all the values. _Hint: one way is to find the min/max values of the foldchanges: summary(res_DPN_OHT_paired$log2FoldChange)_  

<!--
```r
summary(res_DPN_OHT_paired$log2FoldChange)

plotMA(res_DPN_OHT_paired, 
       main = "res_DPN_OHT_paired",
       cex  = 0.8, 
       ylim = c(-22,5))
```
-->

Now let's make a list ordered by ``padj`` and then select the top 50 genes:  
 
```r
top=50

# ordering based on padj
res_DPN_OHT_paired_order <- res_DPN_OHT_paired[order(res_DPN_OHT_paired$padj),]

# selecting the top 50
res_DPN_OHT_paired_top <- res_DPN_OHT_paired_order[1:top,]

#checking data
res_DPN_OHT_paired_top
```

You can also generate a heatmap of the transformed normalized counts:  

```r
# transforming data 
vsd <- vst(dsp, blind = FALSE)

# selecting data
res_DPN_OHT_paired_top2heatmap <- assay(vsd)[rownames(assay(vsd))%in%rownames(res_DPN_OHT_paired_top),]

# normalizing to the mean value
res_DPN_OHT_paired_top2heatmap_Mean <- res_DPN_OHT_paired_top2heatmap - rowMeans(res_DPN_OHT_paired_top2heatmap)

library(pheatmap)

# printing heatmap
pheatmap(res_DPN_OHT_paired_top2heatmap_Mean, 
         main         = "res_DPN_OHT_paired top 50 genes (padj)",
         cluster_cols = FALSE)
```

And add some annotation for an easier interpretation:  

```r
# Defining the annotation
annotation_col <- data.frame(
  Treatment = rep(c("Ctrl", "DPN", "OHT"),4),
  Patient = rep(c("A1", "A2", "A3","A4"),3)
)

# Defining the colors by group for plotting 
annotation_colors <- list(
  Treatment = c(Ctrl= "red", 
                DPN = "blue", 
                OHT = "green"),
  Patient = c(A1 = "yellow", 
              A2 = "orange", 
              A3 = "black", 
              A4 = "grey")
)

rownames(annotation_col) = samples$sample

pheatmap(res_DPN_OHT_paired_top2heatmap_Mean,
         main              = "res_DPN_OHT_paired top 50 genes (padj)",
         annotation_col    = annotation_col,
         annotation_colors = annotation_colors, 
         cluster_cols      = TRUE)
```

Repeat the visualization using the top 20 genes instead.  

<!--
```r
top=20

# ordering based on padj
res_DPN_OHT_paired_order <- res_DPN_OHT_paired[order(res_DPN_OHT_paired$padj),]

# selecting the top 20
res_DPN_OHT_paired_top <- res_DPN_OHT_paired_order[1:top,]

# selecting data
res_DPN_OHT_paired_top2heatmap <- assay(vsd)[rownames(assay(vsd))%in%rownames(res_DPN_OHT_paired_top),]

# normalizing to the mean value
res_DPN_OHT_paired_top2heatmap_Mean <- res_DPN_OHT_paired_top2heatmap - rowMeans(res_DPN_OHT_paired_top2heatmap)

# printing heatmap
pheatmap(res_DPN_OHT_paired_top2heatmap_Mean, 
         main              = "res_DPN_OHT_paired top 20 genes (padj)",
         cluster_cols      = FALSE, 
         annotation_col    = annotation_col,
         annotation_colors = annotation_colors)

```
-->

You could also visualize the counts of a specific gene grouped by treatment. In this case we are visualizing the gene with smallest ``padj``:  

```r
# retrieving data with smallest padj
d<-plotCounts (dsp, 
               gene       = which.min(res_DPN_OHT_paired$padj),
               intgroup   = c("treatment","patient"), 
               returnData = TRUE)

# plotting counts from the different treatments
ggplot(d, aes(x=treatment, y=count, color=patient, shape=treatment)) + 
  geom_point(position=position_jitter(w=0.1,h=0)) +
  scale_y_log10(breaks=c(25,100,400))
```



Remember that you can save these results for processing outside R:  

```r
write.table(res_DPN_OHT_paired, 
            file      = "res_DPN_OHT_paired.txt", 
            col.names = TRUE, 
            row.names = TRUE, 
            sep       = "\t", 
            quote     = FALSE,
            na        = "NA")
```

## Functional analysis  


In the final part of the RNA seq practical we will perform an over-representation analysis using the package ReactomePA to find pathways linked to our significant gene list were we compared DPN to OHT treatment.  

We start by importing the result table from DESeq2 (in case you do the analysis at another time):

```r
# reading the data from a file
res <- read.csv("res_DPN_OHT_paired.txt", 
                header = T, 
                sep    = "\t")
head(res)
```

Then we load the packages:

```r
# you might need to install ghe ggnewscale package
# install.packages("ggnewscale")

library(ReactomePA)
library(AnnotationDbi)
library(org.Hs.eg.db)
library(DOSE)
```

We select the significant genes (padj < 0.05) and save them to new dataframe called ``res_sig``:

```r
# Selecting genes based on padjusted
res_sig<-res[ which(res$padj < 0.05), ]
nrow(res_sig)
```


Reactome does not work with ENSEMBL ids, thus we need to convert them to ENTREZ before performing the pathway analysis:

```r
# Mapping identifiers
res_sig$Entrez <- mapIds(org.Hs.eg.db, 
                         keys    = row.names(res_sig), 
                         column  = "ENTREZID", 
                         keytype = "ENSEMBL")
head(res_sig)
```

We extract the ``fold changes`` of all the significant genes and we set the ENTREZ ids as name, saving them to a variable called ``ressigFC``. There will be genes that lack and ENTREZ id, these are annotatied as ``NA``. For the analysis to run properly, it is necessary to remove these genes.

```r
# Selecting fold changes
ressigFC<-res_sig$log2FoldChange
head(ressigFC)
length(ressigFC)

# Adding the gene name to the list of fold changes
names(ressigFC)<-res_sig$Entrez

# Removing genes without an ENTREZ id
ressigFC<-ressigFC[!is.na(names(ressigFC))]
length(ressigFC)
```


<!--
> Q28. How many genes lack ENTREZ id?
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
3

ENSG00000213846  350.72543     -0.3722082 0.10261184 -3.627342 2.863538e-04 3.780928e-02   <NA>
ENSG00000232187  668.01204      0.4506787 0.12464478  3.615705 2.995316e-04 3.817442e-02   <NA>
ENSG00000155130  940.63366     -0.3202525 0.08844296 -3.621007 2.934591e-04 3.784575e-02   <NA>


```
</details><br>

-->

Then we run an over-representation analysis using ``enrichPathway``. This function uses a hypergeometric model to test if the amount of genes from the input list associated to the pathway is larger then expected. Read more [here](https://yulab-smu.top/biomedical-knowledge-mining-book/enrichment-overview.html#ora-algorithm).

```r
# Running the test
x <- enrichPathway(gene         = names(ressigFC),
                   pvalueCutoff = 0.05, 
                   readable     = T)
x

# Looking at the results
dfx<-data.frame(x)
knitr::kable(dfx)
```


<!--
> Q29. How many pathways are statistically significant? Hint: use ``dfx[which(dfx$p.adjust<0.01),]``

```{r}
dfx[which(dfx$p.adjust<0.01),]
```
-->

Output columns are described as follows 

* ID - [Reactome](https://reactome.org/) identifier 
* Description - Pathway description 
* GeneRatio - How many genes in our list hit this pathway of the entire input list 
* BgRatio - How many genes does the pathway contain of the total background 
* Pvalue - significant level 
* p.adj - Adjusted Pvalue, default Benjamini hochberg 
* qvalue - Adjusted Pvalue (FDR)
* geneID - the genes from the input list that hits the pathway 


```r
# Saving the results
write.table(x         = dfx,
            file      = "DPN_OHT_ReactomePA.txt", 
            sep       = "\t",  
            quote     = FALSE, 
            col.names = NA)
```

Let's plot the most significant pathways:


```r
# Running dotplot
p1 <- dotplot(x)

# Running cnetplots with 2 different layouts
p2 <- cnetplot(x, foldChange = ressigFC)
p3 <- cnetplot(x, 
               foldChange = ressigFC, 
               circular   = TRUE, 
               colorEdge  = TRUE) 

# Saving the plots to a pdf
pdf("DPN_OHT_ReactomePA_Plots.pdf", height = 15, width= 15)
p1
p2
p3
dev.off()

```
<!--

![](cnet_rnaseq.png)

![](cnet_rnaseq_circular.png)

-->
Investigate the outputs ``DPN_OHT_ReactomePA.txt`` and ``DPN_OHT_ReactomePA_Plots.pdf``. 

> Q30. Do you find any interesting pathways that can be linked to this study? 

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

Metabolism of steroids, estrogen is a steroid so it makes sense it is affected. 
Estrogen affect blood cholesterol. In postmenapausal women lack of estrogen can lead to elevated blood cholesterol.

```
</details><br>
-->

***
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT23/wiki/Analysis-of-next-generation-sequencing-data)


***
_Developed by Sanna Abrahamsson and Katarina Truvé, 2018_
_Modified by Marcela Davila, 2019._
_Modified by Sanna Abrahamsson and Marcela Dávila, 2021_
