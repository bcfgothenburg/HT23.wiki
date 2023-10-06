_Course: HT23 Next Generation Sequencing data analysis with clinical applications (BMA231)_
<hr>


**The aim of this practical is to introduce you to a general workflow to perform a functional analysis based on the results of an RNAseq experiment.**


# The Data

You will be working with the result from the data from the [Expression analysis of pediatric and adult patients with COVID-19](https://github.com/bcfgothenburg/HT21/wiki/Next-Generation-Sequencing-Analysis-with-clinical-applications) practical. In brief, [Pierce et. al.](https://doi.org/10.1172/jci.insight.148694) compared bulk RNA sequencing from pediatric and adult patients with COVID-19. 


You should have the file ``covid_res.tsv`` containing the results from the DE analysis. The file contains the list of genes with fold changes and pvalues, among other columns.

# Load the data

Open ``R``.

Set your working directory by clicking on ``Session`` -> ``Set Working Directory`` -> ``Choose directory``. Remember this directory is the one where you have your results file.

Now read your results file:

```r
# Reading DE results data
res<-read.table("covid_res.tsv", 
                sep       = "\t",
                header    = T, 
                row.names = 1, 
                as.is     = T)
head(res)
```

>Q1. How many genes were loaded. Hint: type ``str(res)``

>Q2. What is ``padj``?


Just to visualize (and remember) how the data looks like, create a volcano plot. Select a ``FOLD CHANGE`` threshold and three different ``COLORS`` to highlight the genes:

```r
# Loading library
library(ggplot2)

# Plotting fold changes vs pvalues, highlighting up and down-regulated
ggplot(data=res, aes(x=log2FoldChange, y=-log10(pvalue))) + 
  geom_point(aes(colour = cut(log2FoldChange, c(-10, -ADD_YOUR_THRESHOLD_HERE,ADD_YOUR_THRESHOLD_HERE, 10)))) + 
  scale_color_manual(name  = "fold change",
                    values = c("(-10,-ADD_YOUR_THRESHOLD_HERE]"                       = "ADD_YOUR_COLOR_HERE",
                               "(-ADD_YOUR_THRESHOLD_HERE,ADD_YOUR_THRESHOLD_HERE]"   = "ADD_YOUR_COLOR_HERE",
                               "(ADD_YOUR_THRESHOLD_HERE, 10]"                        = "ADD_YOUR_COLOR_HERE"),
                    labels = c("under-expressed", "no change", "over-expressed"))
```
>Q3. Which thresholds did you select? Why?


# Gene Ontology analysis 


In this part of the practical we will use our significant gene list to perform a gene set enrichment analysis to find affected GO terms using ``topGO``. Let´s load the library (install it if you don't have it already):

```r
# Installing topGO and human database
# BiocManager::install("topGO")
# BiocManager::install("org.Hs.eg.db")

# Loading topGO and human database
library(topGO)
library(org.Hs.eg.db)
```

We need to generate an object that can be read by the ``topGO`` functions. In this step we need to specify which ontology we want to analyze, let's start with the ``Biological Process``:

```r
# Defining the ontology to use
ONT="BP"

# Creating the dataset
res_GO <- new("topGOdata", 
              description = "Covid-19 project",                 # any name
              ontology    = ONT,                                # ontology to analyze
              allGenes    = setNames(res$padj, rownames(res)),  # list of all genes
              geneSel     = function(x) x<0.01,                 # our significant genes
              nodeSize    = 10,                                 # number of proteins so the node is included
              mapping     = "org.Hs.eg.db",                     # organism
              ID          = "symbol",                           # type of identifier
              annot       = annFUN.org)                         # annotation database

# Displaying the info
res_GO
```

>Q4. Looking at the object how many significant genes are used in the analysis, why are not all 1227 significant genes used?


<!--sanna ??-->


Then we perform the enrichment test. As usual there are several statistical tests, here we will be using ``Kolmogorv Smirnov`` (KS). This test is used when you have "manipulated" data as input, such as ``pvalues``. KS test compares the distribution of P-values expected at random to the observed distribution of P-values. We will be using also the ``weigth01`` method, which goes through the GO hierarchy discarding significant descendant GO-terms if it hits further up and then compares the significant scores to detect the most significant term in the hierarchy:

```r
# Running the statistical test
resultKS <- runTest(res_GO, 
                    algorithm = "weight01", 
                    statistic = "ks")       

# Creating a table with the results
res_GO_table_BP <- GenTable(res_GO,
                            Weigth1_KS = resultKS, 
                            topNodes   = 20)            #top 20 GO to a table 

# Displaying the results
knitr::kable(res_GO_table_BP, caption = "Biological Process top 20")

```

The different columns in the table are described below:  

* **GO.ID** - Gene ontology identifier
* **Term** - Description of the GO term  
* **Annotated** - Number of genes containing the specific GO term  
* **Significant** - Number of genes that are significantly enriched in our gene list for the specific GO term  
* **Expected** - Number of genes that are expected to be significant by chance 
* **Weigth1_KS** - P-value from the KS test with the weight01 method  

As you can see, most of the GO terms are related to ``immune response``.

We can generate the GO graph of these results and directly save it to a ``pdf`` file:

```r
# printing the graph into a file, 
# saved in the location you set as working directory

printGraph(res_GO, 
           resultKS,  
           firstSigNodes = 20, 
           fn.prefix     = "GO_graph", 
           useInfo       = "all", 
           pdfSW         = TRUE)
```


Open the graph (look under your working directly). Squares are the significant GO terms, while the shade of red will depict the degree of significance. 

Repeat the same analysis focusing on the ``Cellular Component`` (CC). _Hint: you just need to replace ``ONT="BP"`` to ``ONT="CC"`` and when running the ``GeneTable()`` function, save it as ``res_GO_table_CC``_

<!--
```{r}

ONT="CC"
res_GO <- new("topGOdata", 
                 description = "Covid-19", 
                 ontology    = ONT, 
                 allGenes    = setNames(res$padj, rownames(res)), 
                 geneSel     = function(x) x<0.01,  
                 nodeSize    = 10, 
                 mapping     = "org.Hs.eg.db", 
                 ID          = "symbol", 
                 annot       = annFUN.org)

resultKS <- runTest(res_GO, 
                       algorithm = "weight01", 
                       statistic = "ks") 

res_GO_table_CC <- GenTable(res_GO,
                            Weigth1_KS = resultKS, 
                            orderBy    = "Weigth1_KS",
                            ranksOf    = "Weigth1_KS",
                            topNodes   = 20)  

knitr::kable(res_GO_table_CC, caption= "Cellular Component top 20")

```
-->

>Q5. What is the most significant term and it's p-value? What type of hits do you get using ``Cellular Component`` as Ontology?

Now, do the same analysis with the final GO class ``Molecular Function`` (MF). _Hint: you just need to set ``ONT="MF"`` and when running the ``GeneTable()`` function, save it as ``res_GO_table_MF``_

<!--
```{r}

ONT="MF"
res_GO <- new("topGOdata", 
              description = "Covid-19 project", 
              ontology    = ONT, 
              allGenes    = setNames(res$padj, rownames(res)), 
              geneSel     = function(x) x<0.01,  
              nodeSize    = 10,  
              mapping     = "org.Hs.eg.db", 
              ID          = "symbol", 
              annot       = annFUN.org)

resultKS <- runTest(res_GO, 
                    algorithm = "weight01", 
                    statistic = "ks")

res_GO_table_MF <- GenTable(res_GO,
                            Weigth1_KS = resultKS, 
                            orderBy    = "Weigth1_KS",
                            ranksOf    = "Weigth1_KS",
                            topNodes   = 20)  

knitr::kable(res_GO_table_MF, caption = "Molecular Function top 20")

```
-->

>Q6. Do your top 20 significant GO terms relate to ``immune response``?


# Gene annotation

Different programs prefer different annotation identifiers. Our data is annotated with the gene ``symbol``. For the following exercises we need to change that to the ``entrez ID`` so let´s use the ``AnnotationDbi`` to do the annotation:


```r
# Installing AnnotationDbi
# BiocManager::install("AnnotationDbi")

# Loading AnnotationDbi
library(AnnotationDbi)

# Adding entrez id as an extra column
res$entrez <- mapIds(org.Hs.eg.db,        
                     keys    = row.names(res), 
                     column  = "ENTREZID", 
                     keytype = "SYMBOL")

head(res)
```


# ReactomePA

Another way to look at the function of our genes, is by using [ReactomePA](https://bioconductor.org/packages/release/bioc/html/ReactomePA.html). This R package provides functions for pathway analysis based on the REACTOME pathway database. It implements enrichment analysis, gene set enrichment analysis and several functions for visualization.


First we need to select the significant genes and then run the analysis:


```r
# Selecting significant genes 
res_sig <- res[ which(res$padj < 0.05), ]
res_sig

# Installing ReactomePA
# BiocManager::install("ReactomePA")

# Loading ReactomePA
library("ReactomePA")

# Enrichment test
res_sig_ePA <- enrichPathway(gene         = res_sig$entrez, 
                             pvalueCutoff = 0.1,
                             readable     = TRUE)

res_sig_ePA
```

>Q7. How many significant genes are we selecting? Hint: use ``nrow(NAME_OF_THE_SIGNIFICANT_GENES_LIST)``

>Q8. there is only one significant pathway, which one is it? Hint: use ``head(NAME_OF_THE_ENRICHMENT_RESULTS)``


We can visualize these results in many ways. One is the ``barplot``:

Let's start with the barplot:

```r
barplot(res_sig_ePA)

```


A similar plot is the ``dotplot``, it accepts all the arguments from the ``barplot``:

```r
dotplot(res_sig_ePA, showCategory=20)
```


The ``cnetplot`` is a gene-concept network that show potentially biological complexities (when a gene may belong to multiple annotation categories). The ``foldChange`` argument will add coloring of expression to our genes, while the ``showCategory`` argument will show you the number of enriched terms to display:


```r
# Selecting the fold changes, the function needs a list
res_sig_fc = res_sig$log2FoldChange
names(res_sig_fc) <- res_sig$entrez
head(res_sig_fc)

cnetplot(res_sig_ePA, 
         foldChange = res_sig_fc, 
         colorEdge  = TRUE)
```
When we have several categories, the ``emapplot`` can get quite busy. An alternative visualization is the ``heatplot``, a heatmap plot showing the different functional classifications:

```r
heatplot(res_sig_ePA,
         foldChange = res_sig_fc)
```

*Great! you now have an idea on what kind of functional analysis and visualization can be done!*

***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/bcfgothenburg/HT23/wiki/Next-Generation-Sequencing-data-analysis-with-clinical-applications)
***


_Developed by Marcela Dávila, 2021_

