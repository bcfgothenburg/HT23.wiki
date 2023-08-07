
### Course: HT23 Bioinformatics 2 (SC00038)
<hr>

**The purpose of these exercises is to introduce you to the post-processing of RNA-seq data. 
You will start by assessing the quality of the sequencing data. Then you will perform a standard differential expression analysis
as well as a pathway analysis.**

>Your task is to identify possible differentially expressed (DE) genes that are specific to individuals infected with visceral leishmaniasis (VL).

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/HT17/blob/master/Alignment.PNG" width="70%"></p>

***

_Due to limit in time, you won't be running some analysis, but rather interpreting the results.
These analyses can be performed using a web server (Galaxy, for instance), where you can choose an array of tools to produce the same output files you will be provided with.
Throughout the practical, we include the command lines we have used in a linux environment to generate the output files._

## The Data

Leishmaniasis, is a disease caused by protozoan parasites of the genus Leishmania and spread by the bite of certain types of sandflies. [Manuela S. L. Nascimento and others (2016)](https://academic.oup.com/jid/article/214/11/1647/2518857?login=true) investigated signature genes during human this infection using RNAseq. The raw data (``fastq`` files) were downloaded from [ENA](http://www.ebi.ac.uk/ena) (European Nucleotide Archive) under the project ``E-MTAB-4902``. 

These are the samples used:
	
| Run Accession | Type                   | ID    |
|---------------|------------------------|-------|
| ERR1523942    | Normal                 | Ctrl1 |
| ERR1523943    | Normal                 | Ctrl2 |
| ERR1523944    | Normal                 | Ctrl3 |
| ERR1523945    | Normal                 | Ctrl4 |
| ERR1523946    | Normal                 | Ctrl5 |
| ERR1523947    | Visceral Leishmaniasis | VL1   |
| ERR1523948    | Visceral Leishmaniasis | VL2   |
| ERR1523949    | Visceral Leishmaniasis | VL3   |
	
 
## Sequencing QC (FastQC, samtools, MultiQC)

We will start by looking at the quality of the sequencing data. [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program that generates general statistics of sequencing data. Since we have a lot of samples, it is convenient to merge all the reports and stats files. We can achieve this by using [MultiQC](http://multiqc.info/):

```sh
# running fastqc for all the samples
fastqc -o . *fastq.gz 

# Running multiqc to gather all html reports
multiqc --filename multiqc_report_Raw_data \ # output filename
    --title Raw_data                       \ # title in the html file
    .                                        # output directory
```
Open ``multiqc_report_Raw_data.html`` in your web browser.

>Q1. What are your conclusions about the quality of the sequencing?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```
Expected graphs, a little per base N content, expected duplication level. Ok!
```

</details><br>-->


## QC Filtering (Trim Galore!)

There are a lot of tools that can help us to trim our data based on quality, either by removing the low quality ends,
possible adapters left, etc. [Trim Galore!](http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)
offers both quality and adapter trimming as well as quality control. As we can run ``fastqc`` on the go, the next step is to gather all the reports with ``multiqc``:

```sh
# processing R1 and R2 simultaneously
trim_galore --paired       \ # processes the data as paired-end files (both reads must pass the filters to be retained)
    --quality 20           \ # trims low-quality ends from the reads in addition to adapter removal
    --max_n 0.2            \ # discards reads that exceed the number of N's in the read
    --length 40            \ # discards reads that became shorter than the set length
    --fastqc               \ # runs FastQC on the trimmed set
    -o trim_galore         \ # sets the output directory
    ERR1523942_1.fastq.gz  \ # Read 1 file
    ERR1523942_2.fastq.gz    # Read 2 file

# running multiqc to gather all html reports
multiqc --filename multiqc_report_Trimmed_data --title Trimmed_data .                    
```

Open the report file from the trimmed data multiqc_report_Trimmed_data.html.

>Q2. How many reads were trimmed? If you didn't use the Universal Illumina adapter, how would you specify your adapter in the command line above? _Hint: Look in the manual page for TrimGalore!_


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
~0.4 – 0.9%
```
![](/home/xdavma/Documentation/rnaseq_ans_1.png)

```{console}
To trim my adapter I would need to add -a MY_ADAPTER in the cmd line
```

![](/home/xdavma/Documentation/rnaseq_ans_2.png)

</details><br>-->

## Mapping (STAR, samtools, MultiQC)
	
Now that we have a good quality dataset, we need to align the reads to the reference genome. There are several short
read aligners that can handle the non-contiguous transcript structure of RNAseq experiments. Here we will be 
using [STAR](https://github.com/alexdobin/STAR):

```sh
STAR --genomeDir Genome_StarIndex_2.4.0f \
   --readFilesIn Ctrl1_1_val_1.fq Ctrl1_2_val_2.fq \
   --outFileNamePrefix Ctrl1 \
   --sjdbGTFfile Homo_sapiens.GRCh37.75.gtf
```

Creating statistics of the alignments will help us to assess the data. ``samtools`` is a suite of programs 
for interacting with high-throughput sequencing data, and can help us with this. First we sort the files, then
we index them and then we create the statistic files. We can then gather the info with ``MultiQC``:

```sh
samtools sort -T ERR1523942 -o ERR1523942.sort.bam ERR1523942_Aligned.out.sam
samtools index Ctrl1.sort.bam
samtools flagstat Ctrl1.sort.bam > Ctrl1.sort.flagstat
samtools idxstats Ctrl1.sort.bam > Ctrl1.sort.idxstats
multiqc .
```

Open ``multiqc_report_alignment.html`` in your web browser.

>Q3. Have all the reads been mapped to the reference genome?
	


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
most of them >90%
```
![](/home/xdavma/Documentation/rnaseq_ans_3.png)
</details><br>-->

## Alignment visualization (IGV)

Open ``IGV`` and load the following files, select a sample and a control:

| Type of file     | File name          |
|------------------|--------------------|
|Sample alignment  | VLX.sort.bam       |
|Control alignment | CtrlX.sort.bam     |
|Sample tdf        | VLX.sort.bam.tdf   |
|Control tdf       | CtrlX.sort.bam.tdf |
	
Right-click in the ``Annotation track`` to see all known/annotated splice forms.
Try the ``view-as-pairs`` option.

>Q4. Are the benefits using a “splice-junction-aware” aligner such as STAR visible? How many transcript isoforms are known (in RefSeq) for the BRCA1 gene? Do all of them seem to be expressed in this sample? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
You can see how the reads split over the introns. 

There are 6 isoforms of the BRCA1 gene. If the first isoform (see fig) is expressed, it is lowly expressed. 
Just by visual inspection, it is difficult to say which of the other isoforms are expressed 
since all of them overlap.
```


![](/home/xdavma/Documentation/rnaseq_ans_4.png)


</details><br>-->

Color the alignment by ``First of pair strand``

>Q5. Is this dataset “stranded” or “unstranded”? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Reverse stranded
```

![](/home/xdavma/Documentation/rnaseq_ans_5.png)
</details><br>-->


Right-click in the ``tdf track``. Select ``Set Data Range`` and set ``Max`` to 10000.

>Q6. Are there any genes with exceptional expression level? Which ones? Are they annotated? What kind of genes are they?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
A handful. They are not annotated and they might be ncRNAs
```
![](/home/xdavma/Documentation/rnaseq_ans_6.png)

</details><br>-->

Zoom in one of these genes.
<br>On the tool bar, find and click the ``Define a Region of Interest`` icon. 
<br>In the data panel, click at the start of the gene and then at the end of the gene. You will see a red line. <br>``Right-click`` on the red line and select ``Copy sequence`` (now you have the sequence in the clipboard). 
<br>Try to annotate the sequence by using for instance [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastSearch).

>Q7. Could you annotate the sequence?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](/home/xdavma/Documentation/rnaseq_ans_8.png)

</details><br>-->

## Gene quantification (HTSeq)

Counting reads that map to a gene may sound trivial. [HTseq-count](http://htseq.readthedocs.io/en/master/count.html), a python package that help us to process data from high-throughput sequencing assays, has a nice [figure](https://htseq.readthedocs.io/en/master/_images/count_modes.png) illustrating different cases. 

>Q8. Would you prefer any of the 3 modes (union, intersection_strict, intersection_nonempty) as counting strategy? Why?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
It depends on what we want to quantify
```
</details><br>-->

This command line summarizes the data at the gene level by simply 
counting the number of reads (or read pairs) mapped to the exons of each gene:

```
htseq-count \
   -f bam \
   -r pos \
   -q \
   -s reverse \
   Ctrl1.sort.bam Homo_sapiens.GRCh37.75.gtf > Ctrl1.counts
```
>Q9. Why are using ``reverse`` as strand-specific assay?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Because the protocol used gives the information of the opposite strand. 
If you see the picture above, pink should indicate forward while 
the purple should indicate reverse, but in this case is reversed.
```
</details><br>-->

Now, we gather all the counts in a single file, ``geneCounts.txt``, where non-expressed genes (genes where all samples have 1 or less counts) were taken out. This is the 
input we will need for the DE analysis.

Have a look at the file.

>Q10. Can you identify any DE gene? Is it possible to make any comparison among samples with count data?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

It is a little difficult to find DE genes. 
It would be possible if all the samples had the same amount of reads, 
but since the sequencing will give you different coverage, 
you should never compare raw counts.
```

![](/home/xdavma/Documentation/rnaseq_ans_9.png)

</details><br>-->


## A note on normalization

 There are different methods to quantify genes, and there has been a lot of debate as to which is the best one.
[Here](http://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/) you can find an attempt to clarify some terms.

>Q11. What would you say is the best counting method? RPKM, FKPM, TPM? Why?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
This is a personal question. However TPM let’s you compare datasets that are sequenced a different time points. 
And it is the one that big databases are using as standard measurement
```
</details><br>-->


## DE analysis (DESeq2)

There are many software packages for differential expression analysis of RNA-seq data. Several tools, such as ``DESeq2`` and ``edgeR``, start from read counts per gene and use the discrete nature of the daata to do statistical tests appropriate for this kind of data.

Here you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution.

Start ``R`` in your local computer.

Select your working directory (where you have the ``geneCounts.txt`` file) by clicking: ``Session -> Set Working Directory -> Choose directory``

> Copy/paste the following code but try to understand what each line is doing

Load the following libraries:

```r
library(DESeq2)
library(pheatmap)
library(AnnotationDbi)
library(org.Hs.eg.db)
```
Let's define the metadata for our samples, this will set the colors to be displayed in our graphs and define the grouping for the analysis:

```r
# Defining the sample names 
sampleNames <- c("Ctrl1", "Ctrl2", "Ctrl3", "Ctrl4", "Ctrl5", "VL1", "VL2", "VL3")

# Defining the sample grouping
conditionNames <- data.frame(condition = c("Ctrl", "Ctrl", "Ctrl", "Ctrl", "Ctrl", "VL", "VL", "VL"))

# Defining the Control and the Visceral Leishmaniasis group for plotting
annotation_col <- data.frame(
  Type = c("Ctrl", "Ctrl", "Ctrl", "Ctrl", "Ctrl", "VL", "VL", "VL")
)

# Defining the colors by group for plotting 
annotation_colors <- list(
  Type = c(Ctrl="cadetblue2", VL="deeppink3")
)

rownames(annotation_col) = sampleNames
```

Now we load the gene counts:

```r
# Reading the sample information 
counts <- read.table("geneCounts.txt", 
                     header=TRUE, 
                     row.names=1, 
                     sep="\t", 
                     as.is=TRUE)
head(counts)
```

And construct the main data object. The ``DESeqDataSetFromMatrix`` function constructs a DESeq2 data set object. This  integrates the counts, the samples description and the experimental design:
 
```r
# Creating the DESeqDataSet
dds <- DESeqDataSetFromMatrix(countData=counts, 
                              colData=conditionNames, 
                              design =~condition)
head(dds)
```

One of the first things that we need to do is to assess the overall similarity between the samples. We can create a PCA plot:

```r
# Data transformation
rld <- rlogTransformation(dds)

# Ploting PCA
plotPCA(rld)
```

Or we can look at the Euclidean distance:

```r
# Calculating distance among samples
sampleDist <- dist(t(assay(rld)))
sampleDistMtx <- as.matrix(sampleDist)

# Plotting the distances
pheatmap(sampleDistMtx, 
         cluster_rows=sampleDist, 
         cluster_cols=sampleDist, 
         main="Sample distances", 
         fontsize_row=12, 
         annotation_col=annotation_col, 
         annotation_colors=annotation_colors)
```

>Q12. Is the clustering consistent with our different groups? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
yes, though sample VL2 is a somehow different from the patients group, maybe the metadata explains it
```
</details><br>-->



Now we can proceed with the differential expression testing. The ``DESeq`` function does all the hard work, it basically performs three steps:

* Compute a scaling factor for each sample to account for differences in read depth and complexity between samples
* Estimate the variance among samples
* Test for differences in expression among groups


```r
# DE test
dds <- DESeq(dds)
head(dds)

# Extracting the results
res <- results(dds)
head(res)
```
>Q13. How many genes have you tested? use ``nrow(res)``

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
```r
nrow(res)
```
</details><br>-->



Remember that since we are doing a lot of tests, as many as genes in our experiment, we need to correct our pvalues. ``DESeq`` already did this while testing for differences among our groups, so let's create a histogram of these adjusted pvalues and an MA-plot to inspect if there is any enrichment of DE genes:

```r
# Padjusted histogram

breaks=INSERT_A_NUMBER_HERE
color=INSERT_A_COLOR_HERE
borderColor=INSERT_A_BODER_COLOR_HERE

hist(res$padj, 
     breaks=breaks, 
     col=color, 
     border=borderColor,  
     main="VL_vs_Ctrl", 
     xlab="padj")

# MA-plot

foldChangeLimit=INSERT_THE_Y_LIMIT_VALUE_HERE
plotMA(res, 
       main="VL_vs_Ctrl", 
       ylim=c(-foldChangeLimit,foldChangeLimit))
```

>Q14. What does the histogram tell you? What are the highest and lowest fold changes (approx) found in our dataset?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
There are several genes that are statistically differentially expressed. Fold changes around +/- 7
```
</details><br>-->


There are genes that have very low counts across all the samples, these can't be tested for DE so they end up with an ``NA`` p-adj. Let's remove them:

```r
# checking how many genes have 
nrow(res)

# checking how many genes have NA
sum(is.na(res$padj))

# removing the NA padj
res <- res[ ! is.na(res$padj), ]

# checking how many genes have 
nrow(res)
```

>Q15. How many genes were removed?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
26171 – 19511 = 6660
```
</details><br>-->



We can now explore our data a little bit more. We can focus on genes that are significant according to some criteria: false discovery rate (FDR) or log fold change. For example, we can filter the results so that 1% are expected to be false positives (genes with no actual difference in expression):

```r
padjusted=INSERT_PADJ_THRESHOLD_HERE
res_sig <- res[ which(res$padj < padjusted), ]
res_sig
```

>Q16. How many significant genes do you have?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```r
nrow(res_sig)
```
</details><br>-->


To see the top 20 most upregulated genes:

```r
top=INSERT_NUMBER_HERE

print(as.matrix(res_sig[ order(res_sig$log2FoldChange, decreasing=TRUE),][1:top,]))
```

>Q17. Make a note of the genes. 

>Q18. Change the ``decreasing ``argument to ``FALSE``, what type of genes do you get? Make also a note of these genes.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```r

print(as.matrix(res_sig[ order(res_sig$log2FoldChange, decreasing=FALSE),][1:top,]))
```
</details><br>-->


It is also important to have a graphical representation of these results. A heatmap of the significantly DE genes can be generated as follows:

```r
# Selecting the rlog-transformed counts of the DE genes
sig2heatmap <- assay(rld)[rownames(assay(rld))%in%rownames(res_sig),]

# Calculating the difference of the counts to the mean value
sig2heatmap_Mean <- sig2heatmap - rowMeans(sig2heatmap)

# Plotting
pheatmap(sig2heatmap_Mean, 
         main="VL_vs_Ctrl Significant DE genes (0.01)", 
         annotation_col=annotation_col, 
         annotation_colors=annotation_colors, 
         show_rownames=FALSE)
```

>Q19.  What does the heatmap tell you?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Gene expression of certain genes group the data by type of sample 
```
</details><br>-->



You can of course plot the top 20 most significant genes:

```r
# Selecting the top 20 genes based on adjusted pvalue
res_top <-res_sig[order(res_sig$padj),][1:top,]

# Selecting the rlog-transformed counts of the DE genes
top2heatmap <- assay(rld)[rownames(assay(rld))%in%rownames(res_top),]

# Calculating the difference of the counts to the mean value
top2heatmap_Mean <- top2heatmap - rowMeans(top2heatmap)

# Plotting
pheatmap(top2heatmap_Mean, 
         main="VL_vs_Ctrl Significant DE genes (0.01)", 
         annotation_col=annotation_col, 
         annotation_colors=annotation_colors)
```

>Q20. What can you conclude from this heatmap?  Are the plotted genes in your top 20 most up/down regulated list? 


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```r
rownames(res_top)
```

```{console}
The same as above but now we can see the top players. 

Only the following genes overlap. They are within the upregulated genes
    ENSG00000178752
    ENSG00000133742
                  

UP                 DOWN             

ENSG00000174358   ENSG00000142408
ENSG00000178752   ENSG00000105366
ENSG00000268460   ENSG00000138395
ENSG00000084734   ENSG00000170558
ENSG00000251095   ENSG00000103355
ENSG00000124749   ENSG00000122733
ENSG00000206178   ENSG00000215148
ENSG00000119630   ENSG00000205927
ENSG00000237568   ENSG00000261327
ENSG00000196565   ENSG00000146122
ENSG00000133742   ENSG00000130433
ENSG00000224091   ENSG00000130037


```
</details><br>-->



It is also possible to plot the counts for individual genes:

```r
plotCounts(dds, gene="ENSG00000178752", intgroup="condition")
```

>Q21. Plot a gene with high pvalue, is there an evident difference between Ctrl and VL?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
```r
plotCounts(dds, gene="ENSG00000000457", intgroup="condition")
```


```{console}
No
```

</details><br>-->

Adding different types of identifiers to our significant genes help us to use web-based tools, especially when they require a specific identifier (different to the ones we have for instance). Let's use ``R`` this time! 

```r
res$symbol<-mapIds(org.Hs.eg.db, 
                   keys = row.names(res), 
                   column = "SYMBOL", 
                   keytype = "ENSEMBL")
res_ann<-res
head(res_ann)

```

Now let's save our results to a text file. This file will used later on for the the GO and pathway analyses:

```r
write.table(res_ann, 
            file="VL_vs_Ctrl_DE.txt", 
            col.names=TRUE, 
            row.names=TRUE, 
            sep="\t", 
            quote=FALSE, 
            na="NA")
```

You can of course create table for publishing. For example, you can choose the columns you need and format them:

```r
knitr::kable(head(res[c(2,5,6,7)]), caption="Top 10 DE genes in Leishmaniasis")
```


## Gene Ontology analysis 

The resulting gene list obtained of DE analysis can be very long and hard to interpret. In order to summarize the lists one could perform a Gene Onlogy analysis (GO). Gene ontologies describes 3 different aspects:  

* __Molecular function__ - A molecular process that can be carried out by the action of a single macromolecular machine, usually via direct physical interactions with other molecular entities 
* __Cellular component__ -  A location, relative to cellular compartments and structures, occupied by a macromolecular machine when it carries out a molecular function
* __Biological process__ - A biological process represents a specific objective that the organism is genetically programmed to achieve

You can read more about Gene Ontologies [here](http://geneontology.org/docs/ontology-documentation/)  

In this part of the practical we will use our significant gene list from the differential expression analysis to perform a gene set enrichment analysis to find affected GO terms. 

First lets install the tool, if you don't have it already remove the hash and run the ``BioCManager``, otherwise go directly to loading the package using ``library``.  

```r
#BiocManager::install("topGO")
#BiocManager::install("Rgraphviz")
library(topGO)
library(Rgraphviz)
```

First read in the result from the differential expression analysis.  

```r
# Reading the data
res<-read.table("VL_vs_Ctrl_DE.txt", header=T, sep="\t")
head(res)
```

We start by generating the ``topgo`` object looking at the ontology ``biological process`` (BP). 

```r
# Defining the ontology to use
ONT="BP"

# Creating the dataset
res_GO <- new("topGOdata", 
              description = "Leishmaniasis project", 
              ontology    = ONT, 
              allGenes    = setNames(res$padj, rownames(res)), 
              geneSel     = function(x) x<0.01,  
              nodeSize    = 10, 
              mapping     = "org.Hs.eg.db", 
              ID          = "ensembl", 
              annot       = annFUN.org)

# Displaying the info
res_GO
```

>Q22. Looking at the object how many significant genes are used in the analysis, why are not all 1227 significant genes used?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>


```{console}
933 The rest of the genes are not part of the GO-terms we are screening for.

```
</details><br>-->

Then we perform the enrichment test. There are several tests, and here we will use ``Kolmogorv Smirnov``. This test is used when you have manipulated data as input (P-values). KS test compares the distribution of P-values expected at random to the observed distribution of P-values. There are different methods to use in topGO, here we use the default one, ``weigth01``, which is a mixture of the methods ``elim`` (a method that goes through the hierarchy of the go terms and discards significant descendant GO-terms if it hits further up) and ``weight`` (a method that compares the significant scores to detect the most significant term in the hierarchy):

```r
# Running the statistical test
resultKS <- runTest(res_GO, 
                    algorithm = "weight01", 
                    statistic = "ks") # Statistical test KS

# Creating a table with the results
res_GO_table_BP <- GenTable(res_GO,
                            Weigth1_KS = resultKS, 
                            orderBy    = "Weigth1_KS",
                            ranksOf    = "Weigth1_KS",
                            topNodes   = 15)  #top 15 GO to a table 
# Displaying the results
res_GO_table_BP
```

You read the different columns as described below:  
* **GO.ID** - Gene ontology ID  
* **Term** - Describing the go term  
* **Annotated** - How many genes does the GO term contain  
* **Significant** - How many of these GO terms are significantly enriched in your list  
* **Expected** - How many would you expect by chance 
* **Weigth1_KS** - P-value from the KS test with the weight method  

The majority of the processes affected seem to be linked to the mitochondria. 

You can also visualize the results in the console. 

```r
# displaying the GO graphic
showSigOfNodes(res_GO, 
               score(resultKS), 
               firstSigNode = 1, 
               useInfo      = 'all')
```

Or save the plot directly to a pdf 

```r
# printing the graph into a file, 
# saved in the location you set as working directory
printGraph(res_GO, 
           resultKS,  
           firstSigNodes = 1, 
           fn.prefix     = "tGO", 
           useInfo       = "all", 
           pdfSW         = TRUE)
```

In this graph you can see the significant ``GO-Term GO:0070126 mitochondrial translational termination`` in the red square at the lower part of the plot and its location in the hierarchy. 

Repeat the same analysis focusing on the ``cellular component`` (CC). _Hint: you just need to replace ``ONT="BP"`` to ``ONT="CC"`` and when running the ``GeneTable()`` function, save it as ``res_GO_table_CC``_

<!--
```r

ONT="CC"
res_GO <- new("topGOdata", 
                 description = "Leishmaniasis project", 
                 ontology    = ONT, 
                 allGenes    = setNames(res$padj, rownames(res)), 
                 geneSel     = function(x) x<0.01,  
                 nodeSize    = 10, 
                 mapping     = "org.Hs.eg.db", 
                 ID          = "ensembl", 
                 annot       = annFUN.org)

resultKS <- runTest(res_GO, 
                       algorithm = "weight01", 
                       statistic = "ks") # Statistical test KS

res_GO_table_CC <- GenTable(res_GO,
                            Weigth1_KS = resultKS, 
                            orderBy    = "Weigth1_KS",
                            ranksOf    = "Weigth1_KS",
                            topNodes   = 15)  #top 15 GO to a table 

res_GO_table_CC

```
-->

>Q23. Which is the most significant ``cellular component`` we find? How significant is it based on the KS test?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>


```{console}
mitochondrial large ribosomal subunit, 8.6e-07

```

</details><br>
-->


Now, do the same analysis with the final GO class ``molecular function`` (MF). _Hint: you just need to set ``ONT="MF"`` and when running the ``GeneTable()`` function, save it as ``res_GO_table_MF``_

<!--
```r

ONT="MF"
res_GO <- new("topGOdata", 
              description = "Leishmaniasis project", 
              ontology    = ONT, 
              allGenes    = setNames(res$padj, rownames(res)), 
              geneSel     = function(x) x<0.01,  
              nodeSize    = 10,  
              mapping     = "org.Hs.eg.db", 
              ID          = "ensembl", 
              annot       = annFUN.org)

resultKS <- runTest(res_GO, 
                    algorithm = "weight01", 
                    statistic = "ks") # Statistical test KS

res_GO_table_MF <- GenTable(res_GO,
                            Weigth1_KS = resultKS, 
                            orderBy    = "Weigth1_KS",
                            ranksOf    = "Weigth1_KS",
                            topNodes   = 15)  #top 15 GO to a table 

res_GO_table_MF

```
-->

>Q24. Which is the most significant ``molecular function`` we find? How significant is it based on the KS test?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>


```{console}
structural constituent of ribosome, 3.4e-13
```
</details><br>-->


Let's merge the top 15 GO terms from each class and view it in a table:

```r
# Merging results into one table
Results_Topgo <- cbind(BP=res_GO_table_BP$Term,
                       CC=res_GO_table_CC$Term,
                       MF=res_GO_table_MF$Term)

# Visualizing the table
knitr::kable(Results_Topgo, caption = "Top 15 significant GOs")


```

>Q25. Do you find any hits in the different go terms that are known to be linked to visceral leishmaniasis?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>


```{console}
Symptoms: weight loss, weakness, fever, enlarge spleen and liver, decreased productionof blodd cells (anemia), swollen lymph nodes.

cell division
oxygen transport
mitochondria related

```
</details><br>-->



***
### Home: [Bioinformatics 2](https://github.com/bcfgothenburg/HT23/wiki/Bioinformatics-II) 

***

_Developed by Sanna Abrahamsson, 2021._

