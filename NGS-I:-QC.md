_Course: HT23 Analysis of next generation sequencing data (SC00204)_
<hr>

**The purpose of this exercise is to introduce you to common tools to 
asses the quality of sequencing data and filter it accordingly.**

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/HT17/blob/master/qc.PNG" width="50%"><img src="https://github.com/bcfgothenburg/HT18/blob/master/QC_filter.JPG" width="40%">
</p>

***

## The Data

Our data involves sequencing data from different sequencing applications:

* http://onlinelibrary.wiley.com/doi/10.1002/mgg3.115/full
* https://www.encodeproject.org/: ENCFF121FBT, ENCFF931PQC, ENCFF836ILC, ENCFF263KEN, ENCFF831GJV, ENCFF017GWO
* http://www.ebi.ac.uk/ena: ERR1523947, ERR1523948, ERR1523949
* Other data courtesy of JBP and CJ

## The server

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users), using the credentials provided:
```
    ssh -Y your_account@remote_server
```

Set the environment by opening your ``.bashrc`` file in a text editor. Then copy the following paths (location of the programs we will be using):

```
FASTQC_HOME=$bin/FastQC
MULTIQC_HOME=$bin
BOWTIE2_HOME=/usr/bin
FASTQSCREEN_HOME=$bin/fastq_screen_v0.14.0
FASTX_HOME=$bin/fastx_toolkit_0.0.13
CUTADAPT_HOME=$bin/../.local/bin
TRIMGALORE_HOME=$bin/TrimGalore-0.6.4
PRINSEQ_HOME=$bin/prinseq-lite-0.20.4
```

When you have modified your ``.bashrc`` file, reload it with this command (this needs to be done in every open terminal window):

```
source .bashrc
```
## Quality check

The first thing to do when you receive data is to check its quality and the composition of the sample. There are different tools for doing so, so let's try a couple.

[FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program
that generates general statistics from high throughput data (and pipelines). It creates an HTML 
report.

Create a directory called ``Fastq``

Within this directory, create a soft link to the samples you will be analyzing. The data is under ``/home/teacher3/Fastq``. Soft links are a special type of files that serve as a reference to another file or directory, this will avoid having several copies of the same data, saving space. Just have in mind that some programs do not work with soft links:

```
ln -s file1 link1
```

Create a directory called ``FastQC``

Run ``fastqc`` on your samples. (Remember that you can run any tool using ``-h`` to check how to run it):

```
$FASTQC_HOME/fastqc -h
```
Once you are done, inspect the ``html`` files.

As you noticed, it is a little tedious to inspect every output file one by one. [MultiQC](http://multiqc.info/) is a tool that summarizes different types of analysis into a single report.

Run ``$MULTIQC_HOME/multiqc -h`` to know how to run the tool. Run it and inspect the output file.

## Library composition

With [FastQ Screen](https://www.bioinformatics.babraham.ac.uk/projects/fastq_screen/) you can check that your libraries  contain the genomes that are supposed to have, along with PhiX, Vectors or other contaminants commonly seen in sequencing experiments. 

To run ``fastq_screen`` we need to determine which aligner will be used as well as which databases (or organisms) we want to use. For this exercise we will be using ``bowtie2`` as aligner and _Human, Mouse, PhiX and Leishmania_ as genomes to scan our samples. The _Human_ and _Mouse_ genomes are already in the server together with their corresponding bowtie2 indexes, ready to use! However, we will practice on how to set the _PhiX_ and the _Leishmania_ databases with 2 different approaches.

Create a directory called ``db``, follow the following steps within that directory:


* PhiX: 

  1. [iGenomes](https://support.illumina.com/sequencing/sequencing_software/igenome.html) are a collection of reference sequences and annotation files for commonly analyzed organism. 

  1. Go to the webpage and download the PhiX - Illumina - RTA build with ``wget webaddress`` 

  1. Uncompress it with ``tar -xvzf file``

  1. Check that the bowtie2 index is at ``PhiX/Illumina/RTA/Sequence/Bowtie2Index/genome``

* Leishmania 
  
  1. [Ensembl](https://protists.ensembl.org/index.html) is a huge source for genomic data (among others).

  1. Find your way to the Leishmania infantum webpage in Ensembl

  1. Download ``Leishmania_infantum_gca_900500625.LINF.dna.toplevel.fa.gz`` which contains all chromosomes for this protist. Use ``wget webaddress``

  1. Build the bowtie2 index using ``$BOWTIE2_HOME/bowtie2-build -h``

  1. Check that ``*bt2`` files are created


Now that we have all the data needed, we need to tell ``fastq_screen`` where it can find the indexes. Copy the ``fastq_screen.conf.example`` from ``/home/teacher3/doctos``. Have a look and modify the following:

* Locate the ``BOWTIE2`` line and correct the path. You can find out the ``bowtie2`` path by ``echo $BOWTIE2_HOME``. Uncomment the line
* Set the ``THREADS 8`` line  to ``1``, though this make things quicker, we may overload the server!
* Set the ``DATABASE Human`` to ``/home/erik/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/Bowtie2Index/genome``, uncomment the line
* Set the ``DATABASE Mouse`` to ``/home/erik/iGenomes/Mus_musculus/UCSC/mm9/Sequence/Bowtie2Index/genome``, uncomment the line
* Set the ``DATABASE PhiX`` to ``/your_home_directory/db/PhiX/Illumina/RTA/Sequence/Bowtie2Index/genome``, uncomment the line
* Add a new line for Leishmania so it looks like: 

  ``DATABASE<tab>Leishmania<tab>/your_home_directory/db/Leishmania_infantum_gca_900500625.LINF.dna.toplevel.fa``

Create a directory called ``FastQScreen`` and run ``$FASTQSCREEN_HOME/fastq_screen``, selecting the flags you think are important. Don't forget to use ``bowtie2`` as aligner.

Once you are done have look at the output files.

>Q1. Do you have any contamination in your samples? Does the composition of the samples make sense?


## Quality filtering

Once we know how the quality of our samples is, we have an idea of what kind of filtering or trimming we need to do.
For this exercise, we will be using data from the ``AS_2`` sample (exome data). To make things faster we will focus only on chr21.

Copy ``chr21_dna_R1.fastq.gz`` and ``chr21_dna_R2.fastq`` from ``/home/teacher3/Fastq`` to your ``Fastq`` directory

There are several protocols to follow in order to leave only good quality reads. And it is recommended to perform this step even when the data looks fine. Again, there are different tools to do this, some are specific for certain types of data and some others are quite general. 

Let's run some of them trying to use the same options (whenever possible).

Don't forget to create ``FastQC`` plots, to evaluate if the filtering had an impact on the quality of the sample.

## [FastX](http://hannonlab.cshl.edu/fastx_toolkit/) 

This a collection of command line tools that preprocess FASTA/FASTQ files. We can generate graphs, remove adapters, trim based on quality, etc. 

Create a directory called ``Filter_fastx`` and save the results from this section there. 
Make use of: ``$FASTX_HOME/fastx_clipper``, ``$FASTX_HOME/fastq_quality_filter`` and ``$FASTX_HOME/fastq_quality_trimmer`` to trim your data. You can use ``AGATCGGAAGAGC`` as an adapter sequence.

Have a look at the files created.


## [Trim Galore!](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)

This is a wrapper for quality and adapter trimming, and makes use of ``cutadapt`` and ``fastqc`` on the fly.

Create a directory called ``Filter_galore`` and save the results from this section there.
Run ``$TRIMGALORE_HOME/trim_galore --help``. 

Have a look a the files created.

## [PRINSEQ](http://prinseq.sourceforge.net/)

This is a tool that generates summary statistics of sequence and quality data and is used to filter, reformat and trim next-generation sequence data. 

Create a directory called ``Filter_prinseq`` and save the results from this section there. 
Run ``$PRINSEQ_HOME/prinseq-lite.pl``. 

Have a look a the files created.

>Q2. Was there any improvement in the quality of the reads? Which tool do you think performed better? Remember that you can use ``$MULTIQC_HOME/multiqc`` if you want to compile all the results.

***
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT23/wiki/Analysis-of-next-generation-sequencing-data)
***

_Created by Marcela Dávila, 2017._