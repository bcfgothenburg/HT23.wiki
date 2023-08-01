_Course: HT23 Bioinformatics 2 (SC00038)_
<hr>


**The purpose of this exercise is to introduce you to common tools to 
asses the quality of a DNA sequencing experiment. 
You will become familiar with the workflow used to analyze targeted sequencing data 
as well as its visualization.**

>Your task is to identify possible disease causing mutation for two patients with Alpers syndrome. <br>

***

<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/mutation.PNG" width="40%"></p>

***

_Due to limit in time, you won't be running some analysis, but rather interpreting the results. These analyses can be performed using a web server (Galaxy, for instance), where you can choose an array of tools to produce the same output files you will be provided with. Throughout the practical, we include the command lines we have used in a linux environment to generate the output files._


## The Data

Our data involves exome sequencing data from two affected individuals with Alpers syndrome (which is a progressive neurodegenerative disorder) and one control sample from a healthy individual.
You can find the article [here](http://onlinelibrary.wiley.com/doi/10.1002/mgg3.115/full).

## Data quality check (FastQC) 

The first thing to do when you receive data is to check its quality. [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program
that generates general statistics from high throughput data (and pipelines), creating an HTML 
report. Since we have a lot of samples, it is convenient to 
merge all the reports in one summary file, and we can achieve this by using [MultiQC](http://multiqc.info/):

```sh
# Running fastqc for all the samples
fastqc -o . AS_1_R1_001.fastq.gz
fastqc -o . AS_2_R1_001.fastq.gz

# Running multiqc to gather all html reports
multiqc --filename multiqc_report_Raw_data --title Raw_data .
```	
* Open ``multiqc_report_Raw_data.html`` in your web browser.

>Q1. How does the sequencing quality looks like? Inspect the different statistics. Is the data worth
working with? Would you do any trimming on this data?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
In general it looks ok, worth working with. Data trimming is needed
```
</details><br>-->

## QC trimming (FastX) 


There are several protocols to follow in order to leave only good quality reads. It is recommended
to perform this step even when the data looks fine. 

[``Trim Galore!``](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/) is a wrapper script to automate quality and adapter trimming as well as quality control. It is widely used and it is quite fast compared to other programs. With the following command, we will first 
filter the reads based on quality scores and then we will trim bad 
quality nucleotides from the end of the read. After this trimming, sequences 
that are shorter than the minimum length will be discarded:

```sh
# processing R1
gunzip -c AS_1_R1_001.fastq.gz |                              \
   fastq_quality_filter -q20 -p80 -Q33 -v |                   \
   fastq_quality_trimmer -t3 -l40 -Q33 -v                     \
   -o AS_1_R1_001.fastq.trim 

# processing R2
gunzip -c AS_1_R2_001.fastq.gz |                              \
   fastq_quality_filter -q20 -p80 -Q33 -v |                   \
   fastq_quality_trimmer -t3 -l40 -Q33 -v                     \
   -o AS_1_R2_001.fastq.trim 
```
Try to understand the command line, the following information can help you:

```	
     -Q 33 indicates that the quality is as in the Sanger FASTQ format
     -q is the minimum quality score to keep
     -p is the minimum percent of bases that must have -q
     -t quality threshold, nts with lower quality will be trimmed from the end of the seq
     -l minimum length of the read
```
After any kind of trimming it is important to generate QC plots for comparison 
purposes:

    fastqc -o . AS_1_R1_001.fastq.trim
    fastqc -o . AS_2_R1_001.fastq.trim
    multiqc .

Open the report file from the trimmed data ``multiqc_report_trim.html``.


>Q2. Is there any improvement on the data quality after filtering?. How many sequences were removed?
What other trimming strategies would be suitable for any sequencing data? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
The data quality improved. 
Around 2M reads were filtered away. 
Adapter trimming would be another aspect to trim the data
```
![](exome_ans_1.png)


</details><br>-->

## Mapping to a reference genome (BWA,Picard) 

Now that we have a good dataset, we will map the reads to our reference genome.
Remember that there are several aligners and depending on which one you use
you may have slightly different results.

Here we will use [BWA](http://bio-bwa.sourceforge.net/), an aligner based on the Burrows-Wheeler transform that has been optimized for 
aligning short reads. ``BWA mem`` is one of the algorithms that can be used:

```
bwa mem genome_Hg19_mtrCRS.fa AS_1_R1_001.fastq.trim AS_1_R2_001.fastq.trim \
   > AS_1.sam
```

The alignment we get is in [SAM](https://samtools.github.io/hts-specs/SAMv1.pdf) format. For further handling we need to compress it, so we need to generate an alignment in ``BAM`` format 
(the binary format of ``SAM``). For this, we can use tools like [samtools](http://samtools.sourceforge.net/)
and [Picard](https://broadinstitute.github.io/picard/). Both are a set of command line tools for manipulating high throughput sequencing data:

```
java -Xmx16g -jar picard.jar SamFormatConverter \
   I=AS_1.sam \
   O=AS_1.bam
```

Now we will fix some values in the alignment that are necessary for downstream analysis. 
Since several samples can be analyzed at the same time, we need to specify platform, sample and library used:

```
java -Xmx16g -jar picard.jar AddOrReplaceReadGroups \
   I=AS_1.bam \
   O=AS_1.sort.bam \
   SO=coordinate \
   RGID=AS_1 \
   RGLB=AS_1 \
   RGPL=Illumina \
   RGPU=AS_1 \
   RGSM=AS_1
```

>Q3. Here we are assigning values at random. 
What would be more suitable values for the different flags? 
You can learn what every flag means [here](https://broadinstitute.github.io/picard/command-line-overview.html#AddOrReplaceReadGroups)

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Values that describe better the protocols used. Metadata is always important to keep as specific as possible
```
</details><br>-->


Finally we index the ``BAM`` file, so other tools have quick access to it:

```
java -Xmx16g -jar picard.jar BuildBamIndex \ 
   I=AS_1.sort.bam
```

## PCR duplicates (Picard)

When dealing with variant calling, an important step is to identify possible PCR duplicates, 
this to remove any bias when we are doing the actual calling, for this we can also use ``Picard`` tools:

```
java -Xmx16g -jar picard.jar MarkDuplicates \
   I=AS_1.sort.bam \
   O=AS_1.sort.mkdup.bam \
   M=AS_1.metrics 
```

Every time that we create a bam file, it is necessary to index it, so once more:
	
	java -Xmx16g -jar picard.jar BuildBamIndex \
	   I=AS_1.sort.mkdup.bam

## Mapping statistics (samtools)

Now that we have our alignment with marked duplicates, we are going to calculate 
some general 
statistics. We can produce similar stats with ``Picard`` and ``samtools``.
We then can gather all the reports in one HTML file using ``MultiQC``:

```
samtools flagstat AS_1.sort.mkdup.bam > AS_1.sort.mkdup.flagstat
samtools idxstats AS_1.sort.mkdup.bam > AS_1.sort.mkdup.idxstats
multiqc .
```
	
Open ``multiqc_report_bam.html`` and inspect the stats. 


>Q4. Have all the reads been mapped to our reference genome? Which chromosome has more coverage? How many duplicates
are there in each sample?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
It is difficult to see since the reads are rounded to M reads, but around 0.02M haven’t been mapped.
```

![](exome_ans_2.png)
</details><br>-->



<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
From this report, we can’t say which chr has more coverage, we can say which has more reads, 
but since the chrs have different lengths, we would need to divide the number of reads 
by the length of each chr. This can be fetched from the original idxstats file.
```

![](exome_ans_3.png)

</details><br>-->


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Around 4M are duplicates
```

<img src="exome_ans_4.png" width="50%">



</details><br>-->

## Integrative Genome Viewer - IGV

Now let's visualize the alignment files!

Open ``IGV`` in your local computer. [Here](http://software.broadinstitute.org/software/igv/UserGuide) you can find some documentation. 
    
Make sure ``hg19`` is loaded.

In the viewer go to ``File -> Load from file`` and choose ``AS_1.sort.mkdup.bam`` file.

Zoom in to see the alignments.

As a reminder, try the following display schemes:

```
- Color alignment by: 
   - insert size
   - read strand
   - first-of-pair strand

- View as pairs
```

Generate a coverage track. Go to ``Tools -> Run igvtools``, select ``count``.
Then select ``AS_1.sort.mkdup.bam`` and click ``Run``. This will create a ``tdf`` file, a pre-processed 
file for faster display.
 
Load ``AS_1.sort.mkdup.bam.tdf`` once you have it. Now if you zoom out, you will be able to identify regions with coverage.

You can also ``right-click`` on the ``RefSeq Genes`` track, and select ``Expanded``. This will 
let you see the different splice variants.

Load ``AS_2.sort.mkdup.bam.tdf`` and ``AS_ctrl.sort.mkdup.bam.tdf``

>Q5. Are the 3 samples covering the same regions? Do they have the same coverage?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
At first glance the seem to cover the same regions with similar coverage
```
![](exome_ans_5.png)

</details><br>-->


## Variant calling with GATK


The Genome Analysis Toolkit or [GATK](https://software.broadinstitute.org/gatk/) is a software package developed to analyze 
next-generation resequencing data, focusing on variant discovery and genotyping. 
For the variant calling we will use the ``HaplotypeCaller``, which is an SNP/indel 
caller that uses a Bayesian genotype likelihood model to estimate simultaneously 
the most likely genotypes and allele frequency in a population of N samples:

```
java -Xmx16g -jar GenomeAnalysisTK.jar \
   -T HaplotypeCaller \
   -R genome_Hg19_mtrCRS.fa \
   -I AS_1.sort.mkdup.bam \
   -o AS_1.gatk.raw.vcf \
   --max_alternate_alleles 1
```

Inspect ``AS_1.gatk.raw.vcf``, get familiar with its information.

>Q6. How do you differentiate between a homozygous mutations from an heterozygous one? 
How many SNPs do you 
have in each sample? Where can you find the coverage of each mutation? Are there any
insertions/deletions?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
```{console}
1/1 -> homozygous and 0/1 -> heterozygous


157950 mutations in AS_1, 152730 in AS_2 and190988 in AS_ctrl
grep ^# -vc AS_1.gatk.raw.vcf 
  

GT:AD:DP:GQ:PL	0/1:3,3:6:99:139,0,114


Insertions are depicted as C->CAG while 
Deletions are depicted as ACAG->A
They can be found in all samples

```
</details><br>-->

SNP-callers emit a number of false-positive mutations, as any prediction program. Some of these false-positives can be 
detected and rejected by various statistical tests. Filtering or flagging the variant calls 
in the ``vcf`` file is a useful step to detect such false-positives. For this we will use 
``Variant Filtration`` from ``GATK``:

```
java -Xmx16g -jar GenomeAnalysisTK.jar -T VariantFiltration \ 
   -R genome_Hg19_mtrCRS.fa \
   --variant  AS_1.gatk.raw.vcf \
   -o AS_1.gatk.raw.flag.vcf \
   --filterExpression "DP < 10.0" --filterName "LowDP" \
   --filterExpression "QD < 2.0" --filterName "QD" \
   --filterExpression "MQ < 40.0" --filterName "MQD" \
   -l OFF
```

Try to understand the filtering done above. You may find some info at the 
beginning of the ``vcf`` file.

Now, have a look at ``AS_1.gatk.raw.flag.vcf``.

>Q7. How many variants have passed our filtering criteria?

Load ``AS_1.gatk.raw.flag.vcf`` in ``IGV``

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

grep ^# -vc 003_Exome/*raw.flag.filtered.vcf

003_Exome/AS_1.gatk.raw.flag.filtered.vcf:83896
003_Exome/AS_2.gatk.raw.flag.filtered.vcf:81008
003_Exome/AS_ctrl.gatk.raw.flag.filtered.vcf:87935

```
</details><br>-->

>Q8. How are the mutations distributed? Are they all in exons? 
How do you differentiate between heterozygous and homozygous mutations?
Some mutations are slightly faded, what does this mean?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
They can be anywhere, in the exons, introns and intergenic regions
```

![](exome_ans_6.png)

</details><br>-->



<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Homozygous are depicted in one color (red or cyan) while 
heterozygous are depicted in 2 colors (red/blue) or one color (blue)
```

![](exome_ans_7.png)

</details><br>-->


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Faded mutations show a lower sequencing quality
```
![](exome_ans_8.png)
</details><br>-->

## Variant annotation with the Variant Effect Predictor (VEP)

Now we need to annotate our variants in terms of genomic context, aminoacid change and effect, previous mutation knowledge, etc. so we can evaluate and filter mutations that are irrelevant.

[VEP](https://www.ensembl.org/Multi/Tools/VEP) is a tool that determines the effect of genetic variants. 

Create a filtered file from ``AS_1.gatk.raw.flag.vcf`` containing only the variants that have passed our filtering thresholds (you can also skip the header if you like as the program only reads the mutations), save it as ``AS_1.gatk.raw.flag.filtered.vcf``.

Go to the [VEP's](https://www.ensembl.org/Tools/VEP) web interface. 

By default the annotation will be done against the ``GRCh38`` version of the human genome, however in our case since the data was annotated with GRCh37, we need to change version. So go to the ``GRCh37 website``. _Note: Remember ALWAYS to work with the same organism version._

Upload the file that you just created (``AS_1.gatk.raw.flag.filtered.vcf``) and select ``Refseq transcripts`` under _``Transcript database to use``_. Good if you name the job according to the ``Sample ID``.

Have a look at the ``Additional configurations``, here you can customize what kind of annotation you will be adding to your mutations. For the time being you can ``Run`` the analysis with the default values.

Annotate also the other two samples. Usually the annotation is quick, let's hope there are not a lot of jobs run while we do the annotation!

Once the jobs are done, have a look at the results. You will see:

* Job details
* Summary statistics
* Results preview, where you can
   * _Inspect the results using the web interface._ Although this seems tempting, sometimes the service is quite slow!
   * _Filter, based on different thresholds/categories._ Ideally, we would use this tool to only download interesting mutations, however it is also quite slow!
   * _Download the information_, either in ``VCF``, ``VEP`` or ``TXT`` format as well as query BioMart and extract any information based on either the mutations or the genes to which they belong. 

>Q9. What are the most common variants in terms of ``Consequences`` ? How many genes harbor variants in each sample?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Intronic variants are the most common, this can be due to the annotation, besides the actual protocol

AS_1: 83896
AS_2: 81008
AS_ctrl: 87935

```
![](exome_ans_9.png)
</details><br>-->

## Variant filtering

To speed up the analysis, download the ``TXT`` annotation files of the three samples (this format is easier to work with, but you are more than welcome to work with any of the other formats). Remember to add the ``Sample ID`` in the name of the file.

Ideally we would use _Unix_ commands or _R_ to facilitate the filtering and comparison of samples. If you know any of these tools give it a try, otherwise just open the files in Excel. 

Inspect ``AS_1_annotation.txt``.

__Note: Remember that Excel is famous for converting numbers or gene names into dates, so instead of directly open the file:__

* Open an blank workbook in Excel
* Go to ``File`` -> ``Open``
* Select ``AS_1_annotation.txt``
* The ``Text Import Wizard`` will open
* Under ``Choose the file type that best describes your data`` select __``Delimited``__
* Click ``Next``
* Under ``Delimiters`` tick __``Tab``__
* Click ``Next``
* Under ``Data preview`` select the column __``Symbol``__ 
* Under ``Column data format`` select __``Text``__ 
* Set the columns __``Exon``__ and __``Intron``__ also to __``Text``__
* Click ``Finish``

Familiarize yourself with the annotated file.

With all this information, it is possible to narrow down the list of 
mutations to a handful of SNPs. Generate ``AS_2_annotation.txt`` and ``AS_ctrl_annotation.txt`` and start filtering and comparing.

>Q10. Which are your candidate genes? What was your filtering strategy?

Once you have your list, visual inspection of your candidates helps 
in assessing them further. Have a look at your candidates in ``IGV``, 
you may want to load ``AS_2.gatk.raw.flag.filtered.vcf``, ``AS_ctrl.gatk.raw.flag.filtered.vcf``, ``AS_2.sort.mkdup.bam`` and ``AS_ctrl.sort.mkdup.bam``. 

>Q11. Could you filter out some of your candidates with your visual inspection? Which are you final candidate genes? What was your filtering strategy?

### Well done! now you have the general workflow to identify disease causing mutations!

***
### Home: [Bioinformatics 2](https://github.com/bcfgothenburg/HT23/wiki/Bioinformatics-II) 

***

_Developed by Marcela Dávila, 2010._
_Modified by Marcela Dávila, 2017._
_Modified by Marcela Dávila, 2021._



