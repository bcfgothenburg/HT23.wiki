_Course: HT23 Analysis-of-next-generation-sequencing-data (SC00204)_
<hr>

**The purpose of this exercise for you to become familiar with the workflow used to analyze targeted sequencing data and identify disease causing mutations.**

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/HT22/blob/main/img/exome.png" width="50%"></p>

***

## The Data

Our data involves exome sequencing data from an affected individual with Alpers syndrome (which is a progressive neurodegenerative disorder) and one control sample from a healthy individual. The data was taken from [Sofou K, et al., "Whole exome sequencing reveals mutations in NARS2 and PARS2, encoding the mitochondrial asparaginyl-tRNA synthetase and prolyl-tRNA synthetase, in patients with Alpers syndrome". Mol Genet Genomic Med. 2015](http://onlinelibrary.wiley.com/doi/10.1002/mgg3.115/full).

| Sample    | Description   | 
| --------- |:-------------:| 
| AS_2      | Affected      | 
| AS_ctrl   | Unaffected    | 


## The server

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users):
```
    ssh -X your_account@remote_server
```

Load the following modules:

```
samtools/1.17
picard/3.0.0
trimgalore/0.6.10
bwa-mem2/2.2.1
gatk/4.4.0.0
annovar/20200608
multiqc/1.14
delly/1.1.6
bcftools/1.17
igv/2.16.1

chr11_ref=/home/teacher4/db/chr11.fa
dbsnp_138=/home/teacher4/db/dbsnp_138.b37.vcf 
chr17_ref=/home/teacher5/SV_analysis/ref/Homo_sapiens_assembly19.fasta
```

* Create a directory called `Exome`
* Go to this directory
* Create a soft link of the entire `/home/ftp_courses/NGS/Exome/Fastq` 


Remember that you can create bash scripts so your jobs use the resources of the cluster rather than only the login node. Although it is not compulsory for this practical, it would be a good practice. Besides if you submit a job and you get disconnected from the cluster (for whatever reason) the job will keep on running/queued!

## QC, filtering and mapping

Due to limit in time, we will be working with data from chr11.

* Run ``FastQC`` on your samples and evaluate the quality of the data

_NOTE: Remember that we can use a **loop** to run a command on multiple samples. See example on how to do it below_
```
# running in the command line
for i in *bam; do samtools index $i; done

# running as a job
for i in *bam; do qsub runSamtools.sh $i;done
```


* Run ``TrimGalore!`` as you see fit and check that your approach improved your data quality

<!--
```
time $trim_galore \
     -q 20 \
     --phred33 \
     --fastqc \
     --gzip \
     --length 20 \
     --paired \
     Fastq/AS_2.chr11.R1.fastq.gz \
     Fastq/AS_2.chr11.R2.fastq.gz  
```
-->

>Q. How does the quality look like, before and after trimming? How many reads were trimmed for both the control and the patient sample? Have a look under the ``FastQC`` folder for the raw fastq files, and under the ``TrimGalore`` for the filtered fastq files.


* Map the filtered reads towards ``chr11.fa`` using ``bwa-mem2``. The reference genome is at ``/home/ftp_courses/NGS/Exome/db``. You could also create a soft link to the entire folder.
<!--
```
time $BWAMEME2_HOME/bwa_mem2 mem\
     $chr11_ref \
     TrimGalore/AS_2.chr11.R1_val_1.fq.gz \
     TrimGalore/AS_2.chr11.R2_val_2.fq.gz | \
     $SAMTOOLS_HOME/samtools view \
     -b \
     -o Alignment/AS_2.bwa.bam \
     - &
```
-->

* Add the following metadata with ``picard``. Remember you can sort and create the index with the same tool. You can of course use several commands:
   * RGID=AS_2 or AS_ctrl 
   * RGLB=TruSeq 
   * RGPL=Illumina 
   * RGPU=CGG 
   * RGSM=AS_2 or AS_ctrl

<!--

time $SAMTOOLS_HOME/samtools sort -o Alignment/AS_2.bwa.sort.bam Alignment/AS_2.bwa.bam 

time java -jar $PICARD_HOME/picard.jar AddOrReplaceReadGroups \
   I=Alignment/AS_2.bwa.sort.bam \
   O=Alignment/AS_2.bwa.sort.fix.bam \
   SO=coordinate \
   RGID=AS_2 \
   RGLB=AS_2 \
   RGPL=Illumina \
   RGPU=AS_2 \
   RGSM=AS_2 & 

$SAMTOOLS_HOME/samtools index Alignment/AS_2.bwa.sort.fix.bam

-->


>Q. What is the mapping rate in the sample? Is it really sequencing data from chr11? _Hint: Use ``samtools idxstats``_  


## On-target coverage

Since the data was from a targeted approach, let's inspect the on-target coverage plots. ``GATK``'s ``DepthOfCoverage`` can help us in this task, however, in the current version (4.1.8.1) the tool is still in its BETA version, so using a previous version (3.5) **(DON'T RUN!)**:

```
gatk DepthOfCoverage \
   -I AS_2.bwa.sort.fix.bam \
   -R db/chr11.fa \
   -O AS_2 \
   -L chr11.exon.intervals_.intervals \
   --output-format TABLE \
   --summary-coverage-threshold 10 \
   --summary-coverage-threshold 30 \
   --summary-coverage-threshold 50 
```

Several files are generated, have a look at ``*.sample.summary`` files. 

>Q. What is the mean coverage per sample? Do you think it is enough sequencing?

Now, have a look a the ``*.sample_interval_summary`` files. The coverage of each targeted region (exons) is displayed at different depths (last three columns).

>Q. For each sample, which exon (if any) is 100% covered more than 300 times? What percentage of the exons are covered at least 50 times? 
  
The ``*.sample_cumulative_coverage_proportions`` files have two rows (really long rows!). Showing the first five columns:

```
        gte_0   gte_1   gte_2   gte_3
AS_ctrl 1.00    0.96    0.94    0.93
```

We can see that the first row, indicates the coverage while the second row shows the aggregated proportion of the regions with >= of the corresponding coverage. In other words, ``gte_0 - 1.00`` tells us that 100% of the regions are covered cero or more times; ``gte_1 - 0.96`` tells us that 96% of the regions are covered one or more times; and so on. 

To better understand this data, let's make a plot with this information. 

* First we transform our file so we have columns instead of rows and convert it to percentage (remember you can use your own code, this is just one way of doing it):

```
tail -1 SAMPLE_NAME.sample_cumulative_coverage_proportions  | \
   sed 's/\t/\n/g' | \
   tail -n +2 | \
   awk 'OFS="\t" {print $1*100,num++}' > SAMPLE_NAME.proportions
```

* Open R in the terminal by typing ``R``
* Type in the following code (Remember to change the name of the file you want to use):

```r
# reading the data
data <- read.table("SAMPLE_NAME.proportions")

# setting name of figure
png("SAMPLE_NAME.coverage.png")

# scatter plot
plot (data$V2,data$V1,type="l",log="x",ylim=c(0,100),
      ylab ="% On-target",xlab="Depth", main="On-target coverage SAMPLE_NAME")

# adding lines at different coveraged
abline(v=c(10,20,30,50),col="gray",lty=2)

# adding lines at different % of on-target
abline(h=c(50,70,80),col=c(51,"gray",51),lty=2)

# adding X and % within the graph
text(c(8,17,26,43),c(100,100,100,100),c("10x","20x","30x","50x"),col="gray")
text(c(1,1,1),c(47,67,77),c("50%","70%","80%"),col=c(51,"gray",51))

# closing graphical device
dev.off()
```
* Type ``q()`` to exit the ``R`` session

>Q. Looking at the plots, do we need to be worried about under-sequencing?

## PCR duplicates

When dealing with variant calling, an important step is to identify possible PCR duplicates, this to remove any bias when we are doing the actual calling.

* Use ``MarkDuplicates`` from ``picard``. Once you have your new BAM file, don't forget to index it.

```
time java -jar $PICARD_HOME/picard.jar MarkDuplicates\
     I=YOUR_SAMPLE.bwa.sort.fix.bam \
     O=YOUR_SAMPLE.bwa.sort.fix.mkdup.bam \
     M=YOUR_SAMPLE.metrics 

$SAMTOOLS_HOME/samtools index YOUR_SAMPLE.bwa.sort.fix.mkdup.bam 
```

For **both samples**, generate some metrics. Here we are using ``$SAMTOOLS_HOME/samtools`` but you can also use ``$PICARD_HOME/picard.jar`` (``CollectAlignmentSummaryMetrics`` and ``BamIndexStats``). 

```
$SAMTOOLS_HOME/samtools flagstat YOUR_SAMPLE.bwa.sort.fix.mkdup.bam > YOUR_SAMPLE.bwa.sort.fix.mkdup.flagstat 

$SAMTOOLS_HOME/samtools idxstats YOUR_SAMPLE.bwa.sort.fix.mkdup.bam > YOUR_SAMPLE.bwa.sort.fix.mkdup.idxstats 
```

Run ``$MULTIQC_HOME/multiqc`` in the Alignment directory and have a look at the report.

```
$MULTIQC_HOME/multiqc \
     -i alignment \ 
     -n alignment \
     -o PATH_WHERE_YOU_WANT_TO_SAVE_THE_REPORT \
     PATH_WHERE_YOU_HAVE_SAVED_THE_CREATED_STATS_FILES
```


>Q6. How many duplicates do the samples have? Which sample has more sequencing reads?

## Base Quality Score Recalibration (BQSR)

This pre-processing step detects systematic errors made by the sequencing machine when it estimates the accuracy of each base call. Most of the short variant calling tools rely on the base quality score, so it is important to correct these systematic technical errors.

First, we will produce a recalibration file from our input data using the ``BaseRecalibrator`` tool. To speed up the processing time, let's generate a file containing only SNPs from ``chr11``. (You can use your own code if you prefer):

```
# keeping the header of the VCF file
grep ^#  /home/teacher2/cancer_genomics/bundle/dbsnp_138.b37.vcf  > title  

# extracting SNPs in chr11
grep ^11 -w  /home/teacher2/cancer_genomics/bundle/dbsnp_138.b37.vcf  > 11

# merging title and data, formatting to add "chr", removing unwanted rows
cat title 11 |  \
     sed 's/^11/chr11/' | \
     sed 's/ID=11/ID=chr11/'  | \
     grep -P  "<ID=[1-9]" -v | \
     grep -P  "<ID=GL" -v > dbsnp_138.b37.chr11.vcf
``` 
Now we need to index the file using ``$GATK_HOME/gatk IndexFeatureFile``:

```
$GATK_HOME/gatk IndexFeatureFile -I dbsnp_138.b37.chr11.vcf 
```

Run the recalibration:

```
time $GATK_HOME/gatk BaseRecalibrator \
     -I YOUR_SAMPLE.bwa.sort.fix.mkdup.bam \
     -R $chr11_ref \
     --known-sites THE_VCF_FILE_YOU_JUST_CREATED \
     -O YOUR_SAMPLE.table 
```
>Q7. What are the ``--known_sites``?

Now let's correct the scores of the sample by running ``$GATK_HOME/gatk ApplyBQSR``:

```
time $GATK_HOME/gatk ApplyBQSR \
     -R $chr11_ref \
     -I YOUR_SAMPLE.bwa.sort.fix.mkdup.bam \
     --bqsr-recal-file  THE_TABLE_FILE_YOU_JUST_CREATED \ 
     -O YOUR_SAMPLE.sort.fix.mkdup.recal.bam 
```

To visualize if this process helped our sample, we have to run ``$GATK_HOME/gatk BaseRecalibrator`` again, but now using the recalibrated ``BAM``:

```
time $GATK_HOME/gatk BaseRecalibrator \
     -I YOUR_SAMPLE.bwa.sort.fix.mkdup.recal.bam \
     -R $chr11_ref \
     --known-sites dbsnp_138.b37.chr11.vcf \
     -O YOUR_SAMPLE_after.table
```

And generate some graphs by running:

```
time $GATK_HOME/gatk AnalyzeCovariates \
     --before-report-file YOUR_SAMPLE.table  \
     --after-report-file YOUR_SAMPLE_after.table \
     -plots YOUR_SAMPLE.table.pdf
``` 

_Note: Since this program uses R, it may be that some libraries are missing. If this is the case, at the prompt, type ``R`` and install the following libraries_:

```r
install.packages("gsalib")
install.packages("gplots")
```

_Once installed, type ``quit()`` to leave ``R``_

>Q8. Did the BQSR help? Have a look at the ``pdf`` files generated

## Variant discovery (GATK)

The Genome Analysis Toolkit or [GATK](https://software.broadinstitute.org/gatk/) is a software package developed to analyze
next-generation resequencing data, focusing on variant discovery and genotyping.
For the variant calling we will use the ``HaplotypeCaller``, which is an SNP/indel
caller that uses a Bayesian genotype likelihood model to estimate simultaneously
the most likely genotypes and allele frequency in a population of N samples.

Run the variant calling and save the results under your ``Variants`` folder:

```
time  $GATK_HOME/gatk HaplotypeCaller \
     --reference $chr11_ref \
     --input YOUR_SAMPLE.bwa.sort.fix.mkdup.recal.bam \
     --output YOUR_SAMPLE.gatk.raw.vcf  \
     --max-alternate-alleles 1
```

Inspect the VCF  file you just created and get familiar with its information.

>Q9. How do you differentiate between a homozygous mutations from an heterozygous? 
How many SNPs do you have in each sample? Are there any
insertions/deletions?

Let's convert the VCF file into a tab delimited file. Use ``VariantsToTable`` from ``$GATK_HOME/gatk``:

```
$GATK_HOME/gatk VariantsToTable \
     --reference $chr11_ref \
     --variant YOUR_SAMPLE.gatk.raw.vcf \
     --fields CHROM \
     --fields POS \
     --fields ID \
     --fields REF \
     --fields ALT \
     --fields QUAL \
     --fields FILTER \
     --genotype-fields AC \
     --genotype-fields GT \
     --genotype-fields AD \
     --genotype-fields DP \
     --output YOUR_SAMPLE.gatk.raw.table 
```

We will use this file later. Have a look and understand the output.

SNP-callers emit a number of false-positive mutations, as any prediction program. Some of these false-positives can be
detected and rejected by various statistical tests. Filtering or flagging the variant calls
in the VCF file is a useful step to detect such false-positives. For this run GATK's ``VariantFiltration``:

```
$GATK_HOME/gatk VariantFiltration \
     --reference $chr11_ref \
     --variant  YOUR_SAMPLE.gatk.raw.vcf \
     --output YOUR_SAMPLE.gatk.raw.flag.vcf \
     --filter-name "LowDP" \
     --filter-expression "DP < 10.0"
```

These are hard filters that are applied when a variant callset is too small or when training sets are not available. Try to understand the filtering done above. You may find some info at the beginning of the VCF file.

>Q10. How many variants have passed our filtering criteria for both files?


## Variant annotation (Annovar)

Now we need to annotate our variants in terms of genomic context, aminoacid change and effect, previous mutation knowledge, etc. so we can evaluate and filter mutations that are irrelevant.

[ANNOVAR](http://annovar.openbioinformatics.org/en/latest/) is a tool that annotates genetic variants. The overall procedure is to create an input file from the VCF file and then annotate the variant positions with information from several databases. 

Let's use ``$ANNOVAR_HOME/convert2annovar`` to create the table:

```
$ANNOVAR_HOME/convert2annovar.pl \
    -format vcf4 \
    YOUR_FILE.gatk.raw.flag.vcf \
    -outfile YOUR_FILE.gatk.raw.flag.annovar
```

and then ``$ANNOVAR_HOME/table_annovar.pl`` to add the annotation:

```
time $ANNOVAR_HOME/table_annovar.pl \
     YOUR_FILE.gatk.raw.flag.annovar \
     -buildver hg19 \
     -protocol dbsnp_137_chr11_gatk,refGene,ljb2_all,1000g2012apr_all,clinvar_20200316 \
     -operation f,g,f,f,f \
     -outfile YOUR_FILE.gatk.raw.flag.annovar.table \
     --nastring - \
     --remove \
     $ANNOVAR_HOME/humandb 
```

>Q11. What kind of information are we adding to our mutations? Have a look at the file with ``.hg19_multianno.txt`` extension. [Here](http://annovar.openbioinformatics.org/en/latest/user-guide/download/) you can find some information.


Now merge the file you created from the ``VariantsToTable`` tool and the ``AS_2*hg19_multianno.txt`` (you can use ``paste)``. Save it in a file with extension ``.tsv``. 

This file now has statistics and annotations for the mutations. If you have a look here is a description of some columns:

| Column         | Description                                                                              |
|----------------|------------------------------------------------------------------------------------------|
| AC             | Allele count                                                                                    | 
| GT             | Genotype                                                                                 |
| AD             | Allele depth                                                                             |
| DP             | Depth                                                                                    | 
| SIFT           | D = damaging, T = tolerated                                                              |
| HDIV           | D = probably damaging, P = possibly damaging, B = benign                                 |
| HVAR           | D = probably damaging, P = possibly damaging, B = benign                                 |
| LRT            | D = deleterious, N = Neutral , U = Unknown                                               |
| MutationTaster | A=disease_causing_automatic, D=disease_causing, N=polymorphism, P=polymorphism_automatic |            
| phyloP100way   | the higher the value the more conserved is the aminoacid in other organisms              |

This is how you read the ``AAChange`` column:
	
	PGM1:NM_001172818:exon2:c.A316G:p.I106V,PGM1:NM_002633:exon2:c.A262G:p.I88V

	PGM1 -> Gene name
		NM_001172818 => Transcript ID_1
			exon2 => exon where the mutation is found
				c.A316G => in the DNA, at position 316 the reference base A is changed to an G
				p.I106V => in the protein, at positon 106 the reference aminoacid I is changed to a V
	PGM1 => Gene name
		NM_002633 => Transcript ID_2
			exon2 => exon where the mutation is found	
				A262G => in the DNA, at position 262 the reference base A is changed to a G
				p.I88V => in the protein, at position 88 the reference aminoacid I is changed to a V
	
## Variant filtering

With all this information, it is possible to narrow down the list of 
mutations to a handful of SNPs. Think of a filtering strategy and filter your SNPs. Don't forget to look at both samples (Affected and Unaffected). 

>Q12. Which are your candidate genes? What was your filtering strategy?

Once you have your list, visual inspection of your candidates helps 
in assessing them further. Have a look at your candidates in ``IGV``, 
you may want to load both of your VCF files as well as the BAM files.

## Automating visualization

When you have multiple files and positions to investigate in IGV you can save time by creating a ``bat script``. The following script take snapshots of the coordinate chr11:1017135 across AS_2 and Control using both their bams and mutation files. 

Copy this script to a file called ``bashIGV.bat``, make sure that the paths to the ``bam`` and ``vcf`` files are correct. 

```
new 
genome hg19 
load PATH_TO_FILE/AS_2.bwa.sort.fix.mkdup.recal.bam 
load PATH_TO_FILE/AS_2.gatk.raw.flag.vcf
load PATH_TO_FILE/AS_ctrl.bwa.sort.fix.mkdup.recal.bam 
load PATH_TO_FILE/AS_ctrl.gatk.raw.flag.vcf
snapshotDirectory . 
squish 
goto chr11:1017135 
snapshot 1017135_Exomedata.png 
exit  

```

Run the script with the following command (don't forget to make it executable!):

```
$IGV_HOME/igv.sh -b bashIGV.bat
```
Examine the resulting png ``1017135_Exomedata.png``. 

Change the script to zoom into other mutations of interest, don't forget to change the output name of the png file to the corresponding position.

>Q13. How are the mutations distributed? Are they all in exons?
How do you differentiate between heterozygous and homozygous mutations?
Some mutations are slightly faded, what does this mean?

>Q14. Could you filter out some of your candidates with your visual inspection? Which are you final candidate genes? 

## Structural variants

Now let's analyse WGS data to see if we can identify any structural variants. This dataset comes from a breast cancer cell line HCC1143. When analysing tumor samples you normaly have one two datsets; one normal (germline) sample and one tumor (somatic). To save time we will only work with the tumor sample chromosome 17 today.   

Copy HCC1143.tumor.bam from /home/teacher2/cancer_genomics/data/chr17 to your working directory. 

Before running any variant calling, we need to mark duplicates. 

```
java -jar $PICARD_HOME/picard.jar MarkDuplicates \
      I=HCC1143.tumor.bam \
      O=HCC1143.tumor.mkdup.bam \
      M=HCC1143.tumor.metrics \
```

And then index the bam file 

```
$SAMTOOLS_HOME/samtools index HCC1143.tumor.mkdup.bam 
```

Perfect, now your ready to run the variant calling tool DELLY to find any structural variants. 

```
$DELLY_HOME/delly call -g /home/teacher5/SV_analysis/ref/Homo_sapiens_assembly19.fasta HCC1143.tumor.mkdup.bam -o HCC1143.tumor.bcf
```

The output is now in bcf, covert the file using bcftools to get it in vcf.

```
bcftools view HCC1143.tumor.bcf > HCC1143.tumor.vcf
```

Take a look at the vcf file.

>Q15. How many structural variant did DELLY find? 


Take a look at the quality, many variants are classified as LowQual. Filter your vcf only keeping PASS quality variants. 

>Q16. How many variants are left after filtering for quality PASS?
  

Do a second filtering based on first group in INFO field. Now we would like to keep the variants with a PRECISE classification (removing IMPRECISE). 

>Q17. How many variant are left after filtering based on PRECISE.

From the filtered vcf file, choose two regions (one with a deletion (DEL) and one with an inversion (INV)) to visualize in ``IGV``. 

Load the bam and vcf files in ``IGV``, and zoom in to the regions you decided to look at. 

>Q18. Visually, do you agree with DELLY? Is the variant classified correct as DEL and INV? And what about the zygousity, is the variant correctly classified as homozygous or heterozygous (look at GT field in vcf)?

***
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT23/wiki/Analysis-of-next-generation-sequencing-data)


***
_Developed by Marcela Dávila, 2017._
_Modified by Marcela Davila, Sanna Abrahamsson and Vanja Börjesson, 2021._
