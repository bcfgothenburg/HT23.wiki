_Course: HT23 Analysis of next generation sequencing data (SC00204)_
<hr>

**The purpose of this exercise is to introduce you to some common aligners and understand that you should be familiar with the data to be analyzed in order to pick the right tool.**




***
<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/IGV.png" width="60%"></p>

***



## The Data

For these exercises, we will be using data from samples AS_2 (exome) from this [paper](http://onlinelibrary.wiley.com/doi/10.1002/mgg3.115/full) and Ctrl1 (RNAseq) that target chr21 from [ENA](https://www.encodeproject.org/) (ERR1523942)

## The server

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users):

    ssh -X your_account@remote_server

Set the environment by opening your .bashrc file in a text editor. Then copy the following paths (location of the programs we will be using):

```
chr11_ref=$bin/../db/chr11.fa
BWAMEM2_HOME=$bin/bwa-mem2
SAMTOOLS_HOME=$bin/samtools-1.9/bin
BOWTIE2_HOME=/usr/bin
TOPHAT2_HOME=$bin/tophat-2.1.1.Linux_x86_64
STAR_HOME=$bin/STAR-2.7.6a/source
PICARD_HOME=$bin
MULTIQC_HOME=/usr/local/bin
```

When you have modified your ``.bashrc`` file, reload it with this command (this needs to be done in every open terminal window):

```
source .bashrc
```
## Aligners comparison

Remember that depending on the type of data, there will be a better suited mapper. For instance, for DNA sequencing, **bowtie2** and **bwa** are two of the most used short read aligners. While bowtie2 is faster, bwa is more sensitive.

Copy ``chr21_dna_R1.fastq.gz``, ``chr21_dna_R2.fastq.gz``, ``chr21_rna_R1.fastq.gz``, ``chr21_rna_R2.fastq.gz`` to your ``Fastq`` directoy, from  ``/home/teacher3/Fastq``, if you don't have them already.

Create a directory called ``Mappers`` and  save all the results of this practical there.

We could use the human genome as our reference, but since we are only working with chr21, let's just use this chromosome. This way we can practice generating the needed files for the different tools. 

Create a directory called ``db`` (if you don't already have it) and  copy the nucleotide sequence ``chr21.fasta``  and its annotation ``genes.chr21.gtf``, from  ``/home/teacher3/db``. 

_Note: Add the ``time`` command at the beginning of your cmds, to track the time each process takes._

Let's start by looking at the DNA data.

### [BWA](http://bio-bwa.sourceforge.net/)

This is a software package for mapping low-divergent sequences against a large reference genome. BWA-MEM, one of the three algorithms, is generally recommended for its higher speed and accuracy.

The first step is to create the index for our reference. This has to be done only once for each new reference genome and sometimes it is just a matter of downloading it from iGenomes, for example. 

Run ``$BWAMEM2_HOME/bwa-mem2 index`` to create the index of our reference:``chr21.fasta``

Then use ``$BWAMEM2_HOME/$bwa-mem2 mem`` to do the mapping, using the flags you consider important. 

You will get a SAM file as an output. Convert it into BAM, sort it and index it. To do these manipulations we can use [``samtools``](http://samtools.sourceforge.net/). To have an overview of the different tools you can use, type:

```
$SAMTOOLS_HOME/samtools 
```

Run the commands ``view``, ``sort`` and ``index``. Generate some statistics using ``flagstat`` and ``idxstats``. Save the output files so you can come back to them later.

### [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)

This is an ultrafast and memory-efficient tool for aligning sequencing reads to long reference sequences. It keeps its memory footprint small and supports gapped, local, and paired-end alignment modes. 

Create the index for our reference by using ``$BOWTIE2_HOME/bowtie2-build``

Then run ``$BOWTIE2_HOME/bowtie2`` to map the reads.

Use ``$SAMTOOLS_HOME/samtools`` again to ``sort`` and ``index`` your alignment. Generate ``flagstat`` and ``idxstats`` statistics.

>Q1. What are your conclusions when comparing these 2 algorithms? 

Now let's map the RNA data.

### [Tophat](http://ccb.jhu.edu/software/tophat/index.shtml)

This is a fast splice junction mapper for RNA-Seq reads, that uses Bowtie as a read aligner, then analyzes the mapping results to identify splice junctions between exons. 

Here we don't need to create the genome index, since it uses Bowtie2, and we have already created it. So go ahead and run ``$TOPHAT2_HOME/tophat2`` using the GTF file with known transcripts: ``genes.chr21.gtf`` . Have a look at the newly created files.

Let's use the [``picard tools``](http://broadinstitute.github.io/picard/) for sorting and indexing (``SortSam`` and ``BuildBamIndex``) the alignment file. But before, there is an extra step when using ``picard``, and that is to add some metadata to the alignment (``AddOrReplaceReadGroups``). Nowadays more tools are requiring this annotation to assure correct merging, processing and splitting of the data. So it is a good practice to have your data correctly annotated.

To run ``picard``:

```
java -jar $PICARD_HOME/picard.jar program_name
```
To see the list of subprograms, run without the ``program_name``.

Now that you have an annotated BAM file that has been sorted and indexed, use ``CollectAlignmentSummaryMetrics`` and ``BamIndexStats`` to collect some metrics.


### [STAR](https://github.com/alexdobin/STAR)
 
This tool uses a novel strategy for spliced alignments that detects novel splice junctions, thus it makes it more accurate. It is faster than other algorithms but it requires more RAM.

Generate the index files with the following cmd line (change the paths to your files accordingly):

```
mkdir Star
$STAR_HOME/STAR --runMode genomeGenerate --genomeDir Star --genomeFastaFiles chr21.fasta --sjdbGTFfile genes.chr21.gtf --sjdbOverhang 124
```

Run the mapping using the GTF file with annotations. Several files will be created, the alignment metrics are stored in ``Log.final.out``. Besides, there are several flags within ``STAR`` that can help with the post processing of the alignment file (sort and index) on the fly. But you can also use ``picard`` for that, so you choose.

Collect some metrics using ``picard tools``. 

Remember that you can use ``$MULTIQC_HOME/multiqc`` if you want to compile all the results.

>Q2. What are your conclusions when comparing these 2 algorithms? 

>Q3. Are the metrics from the samtools and picard similar? 

>Q4. What are some differences between DNA and RNA mappers?




***
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT23/wiki/Analysis-of-next-generation-sequencing-data)
***
_Developed by Marcela Dávila, 2017._

