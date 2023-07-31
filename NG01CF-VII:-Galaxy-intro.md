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

   <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_0.png" width="50%">

# Upload your data

* Click on ``Upload Data`` on the left menu
* The ``Download from web or upload from disk`` window will open
* Click on ``Choose local files``
* Select ``xlaev_unknown.fasta`` 
* Click on ``Start``

   <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_1.png" width="50%"></p>

Wait until the data has been uploaded


You will see that your job was added on the ``History panel`` to your right

   <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_2.png" width="15%"></p>


* Click on the ``job's name`` 

   * You will see the ``format: fasta, database: ?`` along with a preview of the file

       <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_3.png" width="15%"></p>


* Click on the ``eye icon``

   * You will see part of the data file (since it is quite big). This is useful to control that your data is in the correct format.

      <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_4.png" width="40%"></p>

# Annotation using BLAST

To annotate any unknown protein it is common to use BLAST, this will give us similar sequences that have been annotated (usually). in our case, we will use the ``SwissProt`` database  sinc we have a protein sequence:

1. Search for ``blastp`` in the ``Tools panel``
2. Click on the ``NCBI BLAST+ blastp`` tool

Set the following parameters as indicated:

   3. **Protein query sequence(s)?** --> Select ``1: xlaev_unknown.fasta``
   4. **Subject database/sequences** --> ``Locally installed BLAST database``
   5. **Protein BLAST database** --> ``SwissProt (22 Jan 2018)``
   6. **Type of BLAST** --> ``blastp - Traditional BLASTP to compare a protein query to a protein database``
   7. **Output format** --> ``Tabular (select which columns)``
   8. **Other identifier columns** --> ``stitle = Subject Title``
   9. Click **Execute**

   <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_5.png" width="50%"></p>


* Click on the ``job's name`` 

>Q3. In which format are the results presented? 

* Click on the ``eye icon``


>Q4. Based on these results, what kind of sequence do you have?



# Homologues extraction

Now we will extract the sequences to make a phylogenetic comparison. To do this we need the identifiers which are in the second column (as the data is separated by <TABS>). However if we use the ``pipe`` as separator, we dan directly target the Uniprot Identifier in column 4. Let's use this:

   <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_7.png" width="50%"></p>


1. Search for ``cut`` in the ``Tools panel``
2. Click on the ``Cut`` tool

Set the following parameters as indicated:

   3. **Cut columns** --> ``c4``
   4. **Delimited by** --> ``Pipe``
   5. **From** --> Select ``2: blastp xlaev_unknown.fasta``
   6. Click **Execute**
   
* Click on the ``job's name`` 

>Q5. How many identifiers do you have? 

* Click on the ``eye icon``
   * You will see the list of identifiers from the BLAST results

      <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_8.png" width="5%"></p>
  
   
1. Search for ``blastdbcmd`` in the ``Tools panel``
2. Click on the ``NCBI BLAST+ blastdbcmd entry(s)`` tool

Set the following parameters as indicated:

   3. **Type of BLAST database** --> ``Protein``
   4. **Subject database/sequences** --> ``Locally installed BLAST database``
   5. **Protein BLAST database** --> ``SwissProt (22 Jan 2018)``
   6. **Type of identifier list** --> ``From file``
   7. **Sequence identifier(s)** --> ``3: Cut on data 2``
   8. Click **Execute**
   
      <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_9.png" width="50%"></p>

   
Inspect the file by clicking on the ``eye icon`` 

   <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_10.png" width="40%"></p>



# Multiple sequence alignment with MAFFT

MAFFT is a program similar to ClustalW/O. It willhelp us to create a multiple sequence alignment

1. Search for ``mafft`` in the ``Tools panel``
2. Click on the tool

Set the following parameters as indicated:

   3. **Sequences to align** --> ``4: Sequeces from blastdbmcd``
   4. **Data type** --> ``Amino acids``
   5. **MAFFT flavour** --> ``auto`` 
   6. Click **Execute**
   
      <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_11.png" width="50%"></p>

* Click on the ``job's name`` 
   * Click on the ``download symbol`` and open with ``Jalview``
   * Have a quick look at the alignment

      <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_13.png" width="50%"></p>


# Phylogenetic tree 

There are different programs to generate a phylogenetic tree, Galaxy has an algorithm based on maximum likelihood: ``FastTree``


1. Search for ``fasttree`` in the ``Tools panel``
2. Click on the tool

Set the following parameters as indicated:

   3. **Aligned sequences file (FASTA or Phylip format)** --> ``fasta``
   4. **FASTA file** --> ``5: MAFFT on data 4``
   5. **Protein or nucleotide alignment** --> ``Protein``
   6. Click **Execute**
   
      <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_14.png" width="50%"></p>

* Click on the ``eye icon``
   * You will see a file format based on the Newick file format, which embed additional information about each node in the tree. This format is known as the NHX format or the New Hampshire X format.
   
      <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_15.png" width="30%"></p>

* Click on the ``job's name``
* Click on the ``graph icon``
* Click on the ``PhyloViz`` 

   <img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_16.png" width="30%"></p>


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
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/bcfgothenburg/HT23/wiki/Next-Generation-Sequencing-Analysis-with-clinical-applications) 
***


_Developed by Marcela Dávila, 2021_