_Course: HT23 Next Generation Sequencing data analysis with clinical applications (BMA231)_
<hr>

**The aim of these exercises is to introduce you to R. Due to the limited time we have, these exercises focus only on elements that are used when analyzing variants and gene expression datasets. Learning R requires a lot of time and practice and there are several great resources that you can visit later on if you want to deepen your knowledge (and you should!).**
 
***
<p  align="center">
<img src="https://github.com/bcfgothenburg/Images/blob/master/logoImage.jpg" width="40%"></p>


***

# Getting started

* Open ``RStudio``
* Type the following in the ``console`` and press &#9166;

   ```r
   234 / 543
   ```

   You should get ``0.4309392``

* Check your current working directory, type:

   ```r
   getwd()
   ```
   You should get something like ``"C:/Users/Marcela/University of Gothenburg/Bioinformatics Core Facility - Documents/Masters_NG01CF/2022/03_r"``

* Change your working directory to your Desktop
   * ``Session`` -> ``Set Working Directory`` -> ``Choose Directory`` -> select your Desktop

   In your ``console`` a similar text should appear:

   ```r
   setwd("C:/Users/Marcela/Desktop")
   ```

   This is the command line that was used to change the directory.

* List the files in your Desktop:

   ```r
   list.files()
   ```

>Q. How many files/directories do you have?
<details>
<summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
I have 42!
```
<img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_1_2023.png" width="60%">
</details>


# Saving your work

As mentioned before, scripts are a great way to document your analyses, so you can revisit them later on. 
* Open a new file
   * `File` -> `New file` -> `R script`
   * Name it ``R1_yourName.R``
     You will see the name of your script as a tab in the ``Source`` panel

      <details>
      <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
      <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_2_2023.png" width="60%">
      </details>

It is a good idea to save any R script using ``.R`` as file extension, so you know that it is R code in the file. Also, using spaces in file names may cause trouble later on, so we try to use “_” instead.

Commenting your code will make it easier to read or to remember what the code does. Add the following code at the top of your script (modify accordingly):

```r
# Name: TYPE_YOUR_NAME_HERE
# Date: TYPE_TODAYS_DATE_HERE
# Description: practicing R
```

Anything written on a line after `#` will be disregarded when running the code, so it is a perfect way to add comments across the script.

* Save your code
   * ``Ctrl`` + ``S``

      _NOTE: Do this continuously_

* Type the same expression we used above but now in the ``Source`` panel, or the script (as we will call it from now on)
* Place the cursor on the line and
    * either click the `Run` button in the top left corner of the editor, 
    * or press `Ctrl`+`Enter`
   
   This will run the code and print out the results in the ``Console``

# Some data types

For these exercises, if it gets tricky have a look a the answers we provide, however try to come up with the answer yourself. Also, remember that there may be more than one way to answer, so you may get the answer with a different code which is more than fine!

Let's start simple

## Vectors

* Create a vector with the numbers 1, 2, … , 1000 and assign it to the variable ``x``
* Display the values of ``x`` to check you have the correct values

   <details>
   <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

   ```r
   x <- seq(1:1000)
   x
   [1]    1    2    3    4    5    6    7    8    9   10   11   12   13
  [14]   14   15   16   17   18   19   20   21   22   23   24   25   26
  [27]   27   28   29   30   31   32   33   34   35   36   37   38   39
  [40]   40   41   42   43   44   45   46   47   48   49   50   51   52
  [53]   53   54   55   56   57   58   59   60   61   62   63   64   65
  [66]   66   67   68   69   70   71   72   73   74   75   76   77   78
  [79]   79   80   81   82   83   84   85   86   87   88   89   90   91
  [92]   92   93   94   95   96   97   98   99  100  101  102  103  104
  [105]  105  106  107  108  109  110  111  112  113  114  115  116  117
  [118]  118  119  120  121  122  123  124  125  126  127  128  129  130
  [131]  131  132  133  134  135  136  137  138  139  140  141  142  143
  [144]  144  145  146  147  148  149  150  151  152  153  154  155  156
  [157]  157  158  159  160  161  162  163  164  165  166  167  168  169
  [170]  170  171  172  173  174  175  176  177  178  179  180  181  182
  [183]  183  184  185  186  187  188  189  190  191  192  193  194  195
  [196]  196  197  198  199  200  201  202  203  204  205  206  207  208
  [209]  209  210  211  212  213  214  215  216  217  218  219  220  221
  [222]  222  223  224  225  226  227  228  229  230  231  232  233  234
  [235]  235  236  237  238  239  240  241  242  243  244  245  246  247
  [248]  248  249  250  251  252  253  254  255  256  257  258  259  260
  [261]  261  262  263  264  265  266  267  268  269  270  271  272  273
  [274]  274  275  276  277  278  279  280  281  282  283  284  285  286
  [287]  287  288  289  290  291  292  293  294  295  296  297  298  299
  [300]  300  301  302  303  304  305  306  307  308  309  310  311  312
  [313]  313  314  315  316  317  318  319  320  321  322  323  324  325
  [326]  326  327  328  329  330  331  332  333  334  335  336  337  338
  [339]  339  340  341  342  343  344  345  346  347  348  349  350  351
  [352]  352  353  354  355  356  357  358  359  360  361  362  363  364
  [365]  365  366  367  368  369  370  371  372  373  374  375  376  377
  [378]  378  379  380  381  382  383  384  385  386  387  388  389  390
  [391]  391  392  393  394  395  396  397  398  399  400  401  402  403
  [404]  404  405  406  407  408  409  410  411  412  413  414  415  416
  [417]  417  418  419  420  421  422  423  424  425  426  427  428  429
  [430]  430  431  432  433  434  435  436  437  438  439  440  441  442
  [443]  443  444  445  446  447  448  449  450  451  452  453  454  455
  [456]  456  457  458  459  460  461  462  463  464  465  466  467  468
  [469]  469  470  471  472  473  474  475  476  477  478  479  480  481
  [482]  482  483  484  485  486  487  488  489  490  491  492  493  494
  [495]  495  496  497  498  499  500  501  502  503  504  505  506  507
  [508]  508  509  510  511  512  513  514  515  516  517  518  519  520
  [521]  521  522  523  524  525  526  527  528  529  530  531  532  533
  [534]  534  535  536  537  538  539  540  541  542  543  544  545  546
  [547]  547  548  549  550  551  552  553  554  555  556  557  558  559
  [560]  560  561  562  563  564  565  566  567  568  569  570  571  572
  [573]  573  574  575  576  577  578  579  580  581  582  583  584  585
  [586]  586  587  588  589  590  591  592  593  594  595  596  597  598
  [599]  599  600  601  602  603  604  605  606  607  608  609  610  611
  [612]  612  613  614  615  616  617  618  619  620  621  622  623  624
  [625]  625  626  627  628  629  630  631  632  633  634  635  636  637
  [638]  638  639  640  641  642  643  644  645  646  647  648  649  650
  [651]  651  652  653  654  655  656  657  658  659  660  661  662  663
  [664]  664  665  666  667  668  669  670  671  672  673  674  675  676
  [677]  677  678  679  680  681  682  683  684  685  686  687  688  689
  [690]  690  691  692  693  694  695  696  697  698  699  700  701  702
  [703]  703  704  705  706  707  708  709  710  711  712  713  714  715
  [716]  716  717  718  719  720  721  722  723  724  725  726  727  728
  [729]  729  730  731  732  733  734  735  736  737  738  739  740  741
  [742]  742  743  744  745  746  747  748  749  750  751  752  753  754
  [755]  755  756  757  758  759  760  761  762  763  764  765  766  767
  [768]  768  769  770  771  772  773  774  775  776  777  778  779  780
  [781]  781  782  783  784  785  786  787  788  789  790  791  792  793
  [794]  794  795  796  797  798  799  800  801  802  803  804  805  806
  [807]  807  808  809  810  811  812  813  814  815  816  817  818  819
  [820]  820  821  822  823  824  825  826  827  828  829  830  831  832
  [833]  833  834  835  836  837  838  839  840  841  842  843  844  845
  [846]  846  847  848  849  850  851  852  853  854  855  856  857  858
  [859]  859  860  861  862  863  864  865  866  867  868  869  870  871
  [872]  872  873  874  875  876  877  878  879  880  881  882  883  884
  [885]  885  886  887  888  889  890  891  892  893  894  895  896  897
  [898]  898  899  900  901  902  903  904  905  906  907  908  909  910
  [911]  911  912  913  914  915  916  917  918  919  920  921  922  923
  [924]  924  925  926  927  928  929  930  931  932  933  934  935  936
  [937]  937  938  939  940  941  942  943  944  945  946  947  948  949
  [950]  950  951  952  953  954  955  956  957  958  959  960  961  962
  [963]  963  964  965  966  967  968  969  970  971  972  973  974  975
  [976]  976  977  978  979  980  981  982  983  984  985  986  987  988
  [989]  989  990  991  992  993  994  995  996  997  998  999 1000
   ```
   </details>

* Select the five first elements in ``x``, assign them to the variable ``x1`` and display them

   <details>
   <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

   ```r
   x1 <- x(1:5)
   x1
   [1]  1  2  3  4  5 
   ```
   </details>

* Select the five last elements in ``x``, assign them to the variable ``x2`` and display them

   <details>
   <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

   ```r
   x2 <- x(996:1000) 
   x2
   [1]  996  997  998  999 1000
   ```
   </details>

* Calculate the sum of ``x1`` and ``x2``, assign the result to the variable ``sum`` and display it

   You should get   ``996  997  998  999 1000``


   <details>
   <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

   ```r
   sum <- x1+x2
   sum
   [1]  996  997  998  999 1000
   ```
   </details>

Here is a _warning!_ You can take sums of vectors of different length and get a result. The shorter vector will be recycled until the end of the longer vector. If you’re lucky you get a warning but always check the results so you got what you expected.


## Data Frames 

Now that you have some practice, let's start analyzing some more complex data. 

* In your script, add a comment indicating we are using data frames

   <details>
   <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

   ```r
   # analyzing data frames (or any other comment you want)
   ```
   </details>

* Create the vectors ``animal``, ``weight_g``, ``years`` and ``common_pet`` using the following code

   ```r
   # Defining variables

   animal     <- c("chicken", "anaconda", "gecko", "ladybug", "ant", "dog", "rat", "elephant")
   weight_g   <- c(2500, 250000, 70, 0.02, 0.005, 40000, 140, 4000000)
   years      <- c(5, 10, 15, 1, 1, 13, 2, 48)
   common_pet <- c("y","n","n","n","n","y","y","n")
   ```
   </details>

* Create a data frame called ``data`` with these vectors as columns

   <details>
   <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

   ```r
   # Creating data frame
   data <- data****.frame(animal, weight_g, years, common_pet)
   ```
   </details>

* Use the following functions to explore the data and answer the corresponding questions 
  * `head()`
  * `tail()` 
    >Q. What is the difference between `head()` and `tail()`
      <details>
      <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

      ```r
      > head(data)
          animal weight_g years common_pet
      1  chicken  2.5e+03     5          y
      2 anaconda  2.5e+05    10          n
      3    gecko  7.0e+01    15          n
      4  ladybug  2.0e-02     1          n
      5      ant  5.0e-03     1          n
      6      dog  4.0e+04    13          y
   
      > tail(data)
          animal weight_g years common_pet
      3    gecko  7.0e+01    15          n
      4  ladybug  2.0e-02     1          n
      5      ant  5.0e-03     1          n
      6      dog  4.0e+04    13          y
      7      rat  1.4e+02     2          y
      8 elephant  4.0e+06    48          n

       head displays the first rows, while tail displays the last rows
       ```
      </details>

  * `dim()` 
    >Q. What information do you get with `dim()`
      <details>
      <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

      ```r
      > dim(data)
      [1] 8 4

       dim gives us the number of rows and columns
       ```
      </details>

  * `str()`
    >Q. Looking at the output from `str()`, which variables are numerical?
      <details>
      <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

      ```r
      > str(data)
      'data.frame':	8 obs. of  4 variables:
       $ animal    : chr  "chicken" "anaconda" "gecko" "ladybug" ...
       $ weight_g  : num  2.5e+03 2.5e+05 7.0e+01 2.0e-02 5.0e-03 4.0e+04 1.4e+02 4.0e+06
       $ years     : num  5 10 15 1 1 13 2 48
       $ common_pet: chr  "y" "n" "n" "n" ...head(data)
       weight and years are numeric while animal and common_pet are strings or characters (char)                 
       ```
      </details>

  * `summary()`
    >Q. From the `summary()` results, how much does the heaviest animal weight? what is the mean life expectancy of our group of animals?
      <details>
      <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

      ```r
      > summary(data)
          animal             weight_g           years      
       Length:8           Min.   :      0   Min.   : 1.00  
       Class :character   1st Qu.:     53   1st Qu.: 1.75  
       Mode  :character   Median :   1320   Median : 7.50  
                          Mean   : 536589   Mean   :11.88  
                          3rd Qu.:  92500   3rd Qu.:13.50  
                          Max.   :4000000   Max.   :48.00  
        common_pet       
       Length:8          
       Class :character  
       Mode  :character  
                 
       the heaviest animal weights 4000000 gr while the average life expectancy is 11.88 years                 
       ```
      </details>

Now, let's investigate how many animals that in average live at least 10 years, are considered not to be common pets. Once again, there are a lot of ways to answer this question, the proposed workflow below is just one way.

First, we would need to select those animals that live at least 10 years and then count which are not considered common pets.

* Select the animals that in average live at least 10 years
   * Display the column called `years` using ``data$years``
     <details>
       <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

       ```r
       # Selecting data
       data$years
       [1]  5 10 15  1  1 13  2 48
      
       ```
     </details>
   * Query which elements (years) are 10 years or more, using the `>=` operator<br>
     You will see a vector of _logical_ operators (the answer of our comparison for each value)
     <details>
       <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

       ```r
       # querying data
       data$years >= 10
       [1] FALSE  TRUE  TRUE FALSE FALSE  TRUE FALSE  TRUE
      ```
     </details>
   * Extract the indexes of the `TRUE` comparisons using `which()` with the expression used above as argument
     <details>
       <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

       ```r

       # extracting TRUE positions
       which(data$years >= 10)
       [1] 2 3 6 8

      ```
     </details>
   * Save the result to a variable called `pos`
     <details>
       <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

       ```r

       # saving the positions to a variable
       pos <- which(data$years >= 10)
     ```
     </details>
   * Extract all the rows from `data` that match the row numbers in `pos`<br>
     Remember that inside the square brackets you first tell which rows, then which columns you want to see
     <details>
       <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

       ```r

       # extracting rows belonging to animals that live at least 10 years
       data[pos,]
         animal weight_g years common_pet
       2 anaconda   250000    10          n
       3    gecko       70    15          n
       6      dog    40000    13          y
       8 elephant  4000000    48          n
     ```
     </details>

   * Save the result to a variable called `data_filt`

     <details>
       <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

       ```r

       # saving results
       data_filt <- data[pos,]
       ```
     </details>

     >Q. Which animals did you get?
     <details>
       <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

       ```r
       data_filt$animal
       [1] "anaconda" "gecko"    "dog"      "elephant"
       ```
     </details>


* Select and count animals considered not to be common pets
   * Display the column called `common_pet` from `data_filt`
     <details>
       <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

       ```r
       # displaying the common_pet category of the filtered data
       data_filt$common_pet
      ```
     </details>

   * Use `table()` with the expression used above
     <details>
       <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

       ```r
       # creating a contingency table (counts of each value in the variable)
       table(data_filt$common_pet)

       n y 
       3 1 

      ```
     </details>

     >Q. How many of these long living animals are considered not to be common pets?
     <details>
       <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

       ```
       3
      ```
     </details>


# Reading data

Download ``expression_data.txt`` from Canvas and save it in your Desktop (or in your working directory)

This file has proteomic data from 3 samples grown in low oxygen conditions and 3 control samples grown under normal oxygen conditions. We will analyze this dataset to identify proteins that are different between the low and the normal oxygen conditions. 

* Read the data using `read.data()` and save it as ``dat``
  <details>
    <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     dat <- read.table("expression_data.txt", header=T, sep="\t", as.is=T)
     ```
  </details>

* Inspect the data with `dim()` and `head()`
  <details>
    <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     dim(dat)
     [1] 1160    8

     head(dat)
       Accession
     1    Q09666
     2    Q15149
     3    P21333
     4    O75369
     5    P78527
     6    P07900
                                                                                            Description
     1 Neuroblast differentiation-associated protein AHNAK OS=Homo sapiens GN=AHNAK PE=1 SV=2 - [AHNK_HUMAN]
     2                                              Plectin OS=Homo sapiens GN=PLEC PE=1 SV=3 - [PLEC_HUMAN]
     3                                            Filamin-A OS=Homo sapiens GN=FLNA PE=1 SV=4 - [FLNA_HUMAN]
     4                                            Filamin-B OS=Homo sapiens GN=FLNB PE=1 SV=2 - [FLNB_HUMAN]
     5     DNA-dependent protein kinase catalytic subunit OS=Homo sapiens GN=PRKDC PE=1 SV=3 - [PRKDC_HUMAN]
     6                 Heat shock protein HSP 90-alpha OS=Homo sapiens GN=HSP90AA1 PE=1 SV=5 - [HS90A_HUMAN]

       Control_1 Control_2 Control_3 Hypoxia_1 Hypoxia_2 Hypoxia_3
     1     1.033     0.997     0.966     0.908     0.869     0.880
     2     0.968     1.013     1.014     1.207     1.196     1.190
     3     0.986     1.020     0.984     0.963     0.925     0.913
     4     1.003     1.014     0.987     1.249     1.194     1.160
     5     0.942     1.041     1.014     0.941     0.894     0.913
     6     0.998     1.019     0.983     0.992     0.921     0.877
     ```
  </details>

   >Q. Each row is a protein, how many are we going to analyze?
     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     1160 proteins
     ```
    </details>

# Installing packages

``tidyverse`` is a collection of packages for data science. If you google how to install it, you fill find this code:

```r
install.packages("tidyverse")
```

* Go ahead and run it

   <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

   ```r
   WARNING: Rtools is required to build R packages but is not currently installed. Please download and install the appropriate version of Rtools before proceeding:

   https://cran.rstudio.com/bin/windows/Rtools/
   Installing package into ‘C:/Users/Marcela/AppData/Local/R/win-library/4.2’
   (as ‘lib’ is unspecified)
   trying URL 'https://cran.rstudio.com/bin/windows/contrib/4.2/tidyverse_2.0.0.zip'
   Content type 'application/zip' length 430916 bytes (420 KB)
   downloaded 420 KB

   package ‘tidyverse’ successfully unpacked and MD5 sums checked

   The downloaded binary packages are in
   	C:\Users\Marcela\AppData\Local\Temp\Rtmpcn9gYd\downloaded_packages
   ```
   </details>

* Load the package using `library()`
  <details>
    <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     library("tidyverse")
     ── Attaching core tidyverse packages ────────────────────────────────────────────── tidyverse 2.0.0 ──
     ✔ dplyr     1.1.0     ✔ readr     2.1.4
     ✔ forcats   1.0.0     ✔ stringr   1.5.0
     ✔ ggplot2   3.4.2     ✔ tibble    3.2.0
     ✔ lubridate 1.9.2     ✔ tidyr     1.3.0
     ✔ purrr     1.0.1     
     ── Conflicts ──────────────────────────────────────────────────────────────── tidyverse_conflicts() ──
     ✖ dplyr::filter() masks stats::filter()
     ✖ dplyr::lag()    masks stats::lag()
     ℹ Use the conflicted package to force all conflicts to become errors
     Warning messages:
     1: package ‘tidyverse’ was built under R version 4.2.3 
     2: package ‘ggplot2’ was built under R version 4.2.3 
     3: package ‘tibble’ was built under R version 4.2.3 
     4: package ‘tidyr’ was built under R version 4.2.3 
     5: package ‘readr’ was built under R version 4.2.3 
     6: package ‘purrr’ was built under R version 4.2.3 
     7: package ‘stringr’ was built under R version 4.2.3 
     8: package ‘forcats’ was built under R version 4.2.3 
     9: package ‘lubridate’ was built under R version 4.2.3 

     ```
  </details>


# Data selection

Filtering our data (selecting values above a threshold, genes that belong to the same pathway, certain samples, etc) is one important step during data analysis. We will practice this during the practicals, showcasing several common strategies. In this example, let's select only the columns with numerical data to make the handling of the data easier.

* Select columns 3 to 8 and save them as `expr_data`
     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     expr_data <- dat[,c(3:8)]
     head(expr_data)
       Control_1 Control_2 Control_3 Hypoxia_1 Hypoxia_2 Hypoxia_3
     1     1.033     0.997     0.966     0.908     0.869     0.880
     2     0.968     1.013     1.014     1.207     1.196     1.190
     3     0.986     1.020     0.984     0.963     0.925     0.913
     4     1.003     1.014     0.987     1.249     1.194     1.160
     5     0.942     1.041     1.014     0.941     0.894     0.913
     6     0.998     1.019     0.983     0.992     0.921     0.877     
     ```
    </details>

# Descriptive statistics

Before any analysis, we need to understand the data so we can apply the correct statistical tests. To do this, we can generate simple summaries about our data and visualize them with different graphs. Let's try some.

## Boxplot

A boxplot shows locality, spread and skewness of numerical data and R has a basic function for this.

* Use `boxplot()` with `expr_data` as argument

     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     boxplot(expr_data)
     ```
     <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_5_2023.png" width="60%"></p>
    </details>

   >Q. What is plotted in the x and y-axis?
     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     x = samples
     y = values, in this case expression data of the proteins
     ```
    </details>



   * Add the `xlab` and `ylab` arguments
     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     boxplot(expr_data, ylab="Expression", xlab="samples")
     ```
     <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_6_2023.png" width="60%"></p>
    </details>

   * Add the `col` argument selecting any color you want ([here](http://www.stat.columbia.edu/~tzheng/files/Rcolor.pdf) is a list of some colors)
     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     boxplot(expr_data, ylab="Expression", xlab="samples", col="blue")
     ```
     <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_7_2023.png" width="60%"></p>
    </details>

   * Create a variable `sample_colors` with a total of 6 colors, the first three with the color you selected above and the last three with another color
     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     sample_colors= rep(c("red","blue"),each=3)
     sample_colors
     [1] "red"  "red"  "red"  "blue" "blue" "blue"
     ```
   * Use `sample_colors` as argument for `col`
     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     boxplot(expr_data, ylab="Expression", xlab="samples", col=sample_colors)
     ```
     <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_8_2023.png" width="60%"></p>
     </details>

     >Q. What do you conclude from the boxplot?
     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```

     ```
     </details>


## Histogram

A histogram shows the distribution of the data points. This graph is widely used to assess if our data is normally distributed or not. If it is, then we can use the common parametric tests, like the t-test to evaluate if the changes we see when we compare to groups are statistically significant. If our data is not normally distributed, then we would need to do some kind of data transformation to approximate our data to a normal distribution. However if the distribution of the data is not normal, then we would need to use non-parametric tests to evaluate the significance of the changes we see.

* Use `hist()` with ``unlist(expr_data)`` as argument. We use `unlist()` so we transform our data to a vector rather than a data.frame, which is the input type for an histogram.

     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     hist(unlist(expr_data))
     ```
     <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_9_2023.png" width="60%"></p>
    </details>

   * Add the `main` argument, which prints out the title of the plot

     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     hist(unlist(expr_data), main="Expression data distsribution")
     ```
     <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/master_r_10_2023.png" width="60%"></p>
    </details>

   * Add the `col` argument with a color of your choice

     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     hist(unlist(expr_data), main="Expression data distsribution", col="skyblue")
     ```
     <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/master_r_11_2023.png" width="60%"></p>
    </details>

   * Adjust the y-axis to 4000 using the `ylim` argument 

     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     hist(unlist(expr_data), main="Expression data distsribution", col="skyblue", ylim=c(0,4000))
     ```
     <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/master_r_12_2023.png" width="60%"></p>
    </details>

   * Adjust the y-axis to 4000 using the `ylim` argument 

     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     hist(unlist(expr_data), main="Expression data distsribution", col="skyblue", ylim=c(0,4000))
     ```
     <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_13_2023.png" width="60%"></p>
    </details>

   >Q. Do you think our data is normally distributed? Here some examples of different distributions
     <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/histogram.png" width="60%"></p>

     <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     ```
    </details>

## Log transformation

As shortly mentioned before, to meet statistical assumptions the data should be close to a normal distribution. To achieve this, we need to transform our data using an adequate technique, like log-ing the data, using the square-root or the reciprocal transformation, among so many others. As our data is a little skewed, we use the Log transformation.

* Use `log2()` with `expr_data` as argument and save it in a variable called `log_expr_data`
    <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     expr_data_log <- log2(expr_data)
     ```
    </details>

* Use the latest code you used to create a histogram, but now using ``unlist(log_expr_data)`` as data argument and modifying the graph title accordingly
    <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     hist(unlist(expr_data_log), main="Expression data distribution (log)", col="skyblue", ylim=c(0,4000))
     ```
     <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_14_2023.png" width="60%"></p>

    </details>


## Principal Component Analysis (PCA)

A PCA is a statistical procedure that summarizes the information in large data tables, like when we are working with NGS data. We won't get into details, however it is the most common tool to explore the variance in the data.

Since we have data per protein, and we want to check the difference per sample and not per gene (at least not yet), we need to transpose the data (changing the columns to rows)

* Use `t()` with `expr_data_log` as data argument and save it as `expr_data_lot_t`

    <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     expr_data_log_t <- t(expr_data_log)
     ```
    </details>

* Display the first 4 rows and 4 columns of `expr_data_log` and `expr_data_log_t` to visualize the differences

    <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     expr_data_log[1:4,1:4]
          Control_1   Control_2   Control_3  Hypoxia_1
     1  0.046840254 -0.00433459 -0.04990491 -0.1392358
     2 -0.046921047  0.01863417  0.02005765  0.2714257
     3 -0.020340448  0.02856915 -0.02326978 -0.0543923
     4  0.004321606  0.02005765 -0.01887801  0.3207735

     expr_data_log_t[1:4,1:4]
                      [,1]        [,2]        [,3]
     Control_1  0.04684025 -0.04692105 -0.02034045
     Control_2 -0.00433459  0.01863417  0.02856915
     Control_3 -0.04990491  0.02005765 -0.02326978
     Hypoxia_1 -0.13923580  0.27142568 -0.05439230
                       [,4]
     Control_1  0.004321606
     Control_2  0.020057652
     Control_3 -0.018878010
     Hypoxia_1  0.320773477
     ```
    </details>

* Run the following code to calculate the PCA

    <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     pc <- prcomp(expr_data_log_t, center=TRUE, scale=TRUE)
     ```
    </details>

* Save the value of `pc$x` in a variable called `pc_comp` and display the result

    <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     pc_comp <- pc$x
     pc_comp

     Control_1 -21.78749  13.492513 -18.5562064   1.420378
     Control_2 -23.78424  -6.919167   0.6504717   1.642475
     Control_3 -23.94487  -3.534305  18.1821496  -3.415268
     Hypoxia_1  19.43210 -21.433067  -9.3744625   4.139792
     Hypoxia_2  24.95254   5.663831  -0.3380005 -16.567501
     Hypoxia_3  25.13197  12.730195   9.4360480  12.780124
                     PC5           PC6
     Control_1 -5.031875  1.238961e-14
     Control_2 14.165258  2.897595e-14
     Control_3 -8.777509  1.045301e-14
     Hypoxia_1 -4.657209 -2.610542e-15
     Hypoxia_2  2.786876 -3.384717e-14
     Hypoxia_3  1.514459 -1.826534e-14
     ```

   We have 6 principal components as we have 6 samples, and the numbers tells us the correlation of the items (samples) to each component. PC1 represents the component that explains the most variation in the data, if we plot it against PC2 (representing the second component that explains most variation in the data) we may be able to identify these components.

* Use `plot()` with `pr_comp` as argument
    
   <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     plot(pc_comp)
     ```
     <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_15_2023.png" width="60%"></p>
     </details>

    * Adjust the color points using `col=sample_colors`
      <details>
      <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

      ```r
      plot(pc_comp, col=sample_colors)
      ```
      <p  align="center">
      <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_16_2023.png" width="60%"></p>
      </details>

    * Change the plotting symbol to the symbol you want, using the `pch` argument. [Here](http://www.sthda.com/english/wiki/r-plot-pch-symbols-the-different-point-shapes-available-in-r) you can find a list of the symbols
      <details>
      <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

      ```r
      plot(pc_comp, col=sample_colors, pch=23)
      ```
      <p  align="center">
      <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_17_2023.png" width="60%"></p>
      </details>

    * Adjust the size of the plotting symbol to your liking by using the `cex` argument
      <details>
      <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

      ```r
      plot(pc_comp, col=sample_colors, pch=23, cex=3)
      ```
      <p  align="center">
      <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_18_2023.png" width="60%"></p>
      </details>
  

       At this point, we can see that there samples form two clusters. If we add the sample names it will be easier to understand how and why they cluster.

* Use the following code 
    
     ```r
     # plotting pc's
     plot(pc_comp, col=sample_colors, pch=23, cex=3)

     # adding sample names
     text(pc_comp[1:3,1], pc_comp[1:3,2], colnames(expr_data_log)[1:3], col=sample_colors[1:3], pos=4)
     text(pc_comp[4:6,1], pc_comp[4:6,2], colnames(expr_data_log)[4:6], col=sample_colors[4:6], pos=2)
     ```

    <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
      <p  align="center">
     <img src="https://github.com/bcfgothenburg/Images/blob/master/masters_r_19_2023.png" width="60%"></p>
    </details>

     >Q. Explain the code: `text(pc_comp[1:3,1], pc_comp[1:3,2], colnames(expr_data_log)[1:3], col=sample_colors[1:3], pos=4)` 
   <details>
     <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

     ```r
     text() -> text draws the strings given in the vector labels at the coordinates given by x and y

     pc_comp[1:3,1] -> selects the PC1 coordinates of the control group
     Control_1 Control_2 Control_3 
     -21.78749 -23.78424 -23.94487 

     pc_comp[1:3,2] -> selects the PC2 coordinates of the control group
     Control_1 Control_2 Control_3 
     13.492513 -6.919167 -3.534305

     head(expr_data_log[1:3]) -> selects the columns of the control group
          Control_1   Control_2   Control_3
     1  0.046840254 -0.00433459 -0.04990491
     2 -0.046921047  0.01863417  0.02005765
     3 -0.020340448  0.02856915 -0.02326978
     4  0.004321606  0.02005765 -0.01887801
     5 -0.086201035  0.05797007  0.02005765

     colnames(expr_data_log)[1:3] -> with colnames() we select the names of the control samples
     [1] "Control_1" "Control_2" "Control_3"

     sample_colors[1:3] -> selects the colors we set for the control group
     [1] "red" "red" "red"

     pos=4 -> a position specifier for the text. 
              Values of 1, 2, 3 and 4, respectively indicate positions 
                        below, to the left of, above and to the right of the specified (x,y) coordinates
     ```




 
***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/bcfgothenburg/HT23/wiki/Next-Generation-Sequencing-data-analysis-with-clinical-applications) 
***

_Created by Marcela Dávila, 2023._




