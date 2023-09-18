_Course: HT23 Next Generation Sequencing data analysis with clinical applications (BMA231)_
<hr>

The aim of this practical is to get you started using ``Galaxy``, an open source, web-based platform for data intensive biomedical research.

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy.png" width="60%"></p>

***
# The Data

Download ``xlaev_unknown.fasta`` from CANVAS.

>Q1. What type of sequence is it?

>Q2. How long is the sequence?


# Galaxy login

For this part, you will be using [Galaxy](https://galaxyproject.eu/). 

* Log in into your account 
* Rename your history to ``Testing galaxy``. You do this in the right ``History panel``.

<img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_0_2023.png" width="50%"><br><br>


# Upload your data

* Click on ``Upload Data`` on the left menu
    
  <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_00_2023.png" width="50%"><br><br>

* The ``Download from web or upload from disk`` window will open
* Click on ``Choose local files``

  <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_01_2023.png" width="50%"><br><br>

* Select ``xlaev_unknown.fasta`` 
* Click on ``Start``

  <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_02_2023.png" width="50%"><br><br>

Wait until the data has been uploaded

<img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_03_2023.png" width="50%"><br><br>

You will see that your job was added on the ``History panel`` to your right

<img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_2_2023.png" width="25%"><br><br>


* Click on the ``job's name`` 

   * You will see the ``format: fasta, database: ?`` along with a preview of the file

     <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_3_2023.png" width="25%"><br><br>


* Click on the ``eye icon``

   * You will see the actual sequence. This is useful to control that your data is in the correct format.

     <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_4_2023.png" width="50%"><br><br>     


# Annotation using BLAST

To annotate any unknown protein it is common to use BLAST, this will give us similar sequences that have been annotated (usually). In our case, we will use the ``SwissProt`` database  since we have a protein sequence:

1. Search for ``blastp`` in the ``Tools panel``
2. Click on the ``NCBI BLAST+ blastp`` tool

Set the following parameters as indicated:

   3. **Protein query sequence(s)?** --> ``1: xlaev_unknown.fasta``
   4. **Subject database/sequences** --> ``Locally installed BLAST database``
   5. **Protein BLAST database** --> ``SwissProt (22 Jan 2018)``
   6. **Type of BLAST** --> ``blastp - Traditional BLASTP to compare a protein query to a protein database``
   7. **Output format** --> ``Tabular (select which columns)``
   8. **Other identifier columns** --> ``stitle = Subject Title``
   9. Click ``Run Tool``

      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_5_2023.png" width="50%">


* Click on the ``job's name`` 

>Q3. In which format are the results presented? 

* Click on the ``eye icon``


>Q4. Based on these results, what kind of sequence do you have?



# Homologues extraction

Now we will extract the sequences to make a phylogenetic comparison. To do this we need the identifiers which are in the second column. Furthermore, if we use the ``pipe`` as separator, we can directly target the Uniprot Identifier that is in the 4th position (gi|120521|sp|**<u>P17663.2</u>**|FRIHB_XENLA). Let's use this:

1. Search for ``cut`` in the ``Tools panel``
2. Click on the ``Cut columns from a table`` tool

Set the following parameters as indicated:

   3. **Cut columns** --> ``c4``
   4. **Delimited by** --> ``Pipe``
   5. **From** --> Select ``2: blastp xlaev_unknown.fasta``
   6. Click ``Run Tool``
   
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_7_2023.png" width="50%"><br><br>

* Click on the ``job's name`` 

>Q5. How many identifiers do you have? 

* Click on the ``eye icon``
   * You will see the list of identifiers from the BLAST results

      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_8_2023.png" width="7%"><br><br>

  
Let's extract the sequences:
   
1. Search for ``blastdbcmd`` in the ``Tools panel``
2. Click on the ``NCBI BLAST+ blastdbcmd entry(s)`` tool

Set the following parameters as indicated:

   3. **Type of BLAST database** --> ``Protein``
   4. **Subject database/sequences** --> ``Locally installed BLAST database``
   5. **Protein BLAST database** --> ``SwissProt (22 Jan 2018)``
   6. **Type of identifier list** --> ``From file``
   7. **Sequence identifier(s)** --> ``3: Cut on data 2``
   8. Click ``Run Tool``
   
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_9_2023.png" width="50%"><br><br>

   
Inspect the file by clicking on the ``eye icon``, you should see something like:

<img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_10_2023.png" width="50%"><br><br>


# Multiple sequence alignment with MAFFT

MAFFT is a program similar to ClustalW/O. It willhelp us to create a multiple sequence alignment

1. Search for ``mafft`` in the ``Tools panel``
2. Click on the tool

Set the following parameters as indicated:

   3. **Sequences to align** --> ``4: Sequences from blastdbmcd``
   4. **Data type** --> ``Amino acids``
   5. **MAFFT flavour** --> ``auto`` 
   6. Click ``Run Tool``
   
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_11_2023.png" width="50%"><br><br>

* Click on the ``job's name`` 
   * Click on the ``download symbol`` 
   * Save the file

     <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_12_2023.png" width="25%"><br><br>

* Open ``Jalview``
   * Load the file
   * Have a quick look at the alignment, it should look something like:

      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_13_2023.png" width="100%"><br><br>

# Phylogenetic tree 

There are different programs to generate a phylogenetic tree, Galaxy has an algorithm based on maximum likelihood: ``FastTree``


1. Search for ``fasttree`` in the ``Tools panel``
2. Click on the tool

Set the following parameters as indicated:

   3. **Aligned sequences file (FASTA or Phylip format)** --> ``fasta``
   4. **FASTA file** --> ``5: MAFFT on data 4``
   5. **Protein or nucleotide alignment** --> ``Protein``
   6. Click ``Run Tool``
   
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_14_2023.png" width="50%"><br><br>

* Click on the ``eye icon``
   * You will see a file format based on the Newick file format, which embed additional information about each node in the tree. This format is known as the NHX format or the New Hampshire X format.
   
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_15_2023.png" width="50%"><br><br>

* Click on the ``job's name``
   * Click on the ``graph icon``
   * Click on the ``PhyloViz`` 

     <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_16_2023.png" width="50%"><br><br>

You will see the phylogenetic tree:

   <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_16.png" width="30%"><br><br>

Look for the following sequences:

* P17663
* Q5HN41
* O65100


>Q6. Do they cluster together? Why/why not?




<!--* P17663 xenopus
* Q5HN41 bacteria
* O65100 chloroplast
<img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_17.png" width="50%"></p>


-->

### Well done! Now you should be able to use Galaxy for future exercises!

***
### Home: [Next Generation Sequencing data analysis with clinical applications](https://github.com/bcfgothenburg/HT23/wiki/Next-Generation-Sequencing-data-analysis-with-clinical-applications)
***


_Developed by Marcela Dávila, 2021. Updated by Marcela Dávila, 2023_
