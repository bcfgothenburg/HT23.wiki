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

# Data types

For these exercises, if it gets tricky have a look a the answers we provide, however try to come up with the answer yourself. Also, remember that there may be more than one way to answer, so you may get the answer with a different code which is more than fine!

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





## Matrices
```r
```

## Data Frames 
```r
```






```r
```



```r
```



```r
```



```r
```



```r
```



```r
```



```r
```



```r
```


```r
```





3. Assign the expression to a variable called `my_expr` and run the code again

```{r}
my_expr<-1+2
```

4. On a new line use the `print()` function with the variable `my_expr`  as argument to print the value of your new variable in the console.

   The `print()`  function is used if you run your entire script from a different location or a from a different script. We will see more of that later.

```{r}
print(my_expr)
```

5. What happens if you put citation marks around the name of the variable in the `print()` function?

```{r}
print("my_expr")
```

6. Save the script and then run the entire script. You can do this by 
    1. marking all code (using the pointer or `Ctrl+A`) and press `Ctrl+Enter`, `Ctrl+R` or the run button
    2. pressing the "Source" button in the top right of the editor, which runs the entire script
    3. Using the `source()` function in a different script, with the script you want to run as argument (including the path to where it is stored), e.g: `source("C:/My_R_Scripts/My_script.R")`. This is the case where the `print()` function will be needed (without it nothing will be printed in the console).


## Vectors

1. In your notebook, insert a new R code chunk where you create a vector with the numbers 1, 2, . , 10 and assign it to the variable `x`.  

```{r}
x<-1:10
```

2. Select the five first elements in `x` and assign them to the variable `x1`. 

```{r}
x1<-x[1:5]
```

3. Select the five last elements in x and assign them to the variable `x2`.


```{r}
x2<-x[6:10]
```

4. Calculate the sum of `x1` and `x2`. What did you get?

```{r}
x1+x2
```

5. Now repeat the three steps above but take the three first elements and the seven last elements. Calculate the sum of these two vectors. What did you get now?

    Here is a warning! You can take sums of vectors of different length and get a result. The shorter vector will be recycled until the end of the longer vector. If you're lucky you get a warning but always check the results so you got what you expected.

```{r}
x1<-x[1:3]
x2<-x[4:10]
x1+x2
```

6. Now set the variable `n` to equal 10 and create the following vector


```{r}
n<-10
y1<-1:n-1
```

What did you get and why?
Create a second vector

```{r}
y2<-1:(n-1)
```

What is the difference?

What we see here is an example of how operations are prioritized. `:` has higher priority than `-`. Higher prioritization will be executed first. This is good to be aware of. Try out another example:
    
```{r}
(1+2)*3
```

What do you think the result is? Which operation has the highest priority? How can you write this so that the result equals 9?


## Factors

1. Insert a new R code chunk where you create two vectors, `measure` and `type`, of length 10 using the following code

```{r}
measure <- sample(1:3, 10, replace=T)
type <- sample(c("a", "b", "c"), 10, replace=T)
```

2. Translate `type` into a factor using the function `as.factor()`.

```{r}
type<-as.factor(type)
```

3. Print out `type` to see how it looks.

```{r}
type
```

4. Now print the expression `c(type,"d")`. 

```{r}
c(type,"d")
```

You will notice that "a", "b" and "c" in `type` suddenly changed to numbers. Factors are troublesome in many ways and you need to be careful when you work with them, but when we can use them as categories in statistical analysis they are really useful. We will work more with that in the statistics part of the course but here is a short example. Copy and run the code:

```{r}
tapply(measure, type, mean)
```

This is a very quick and easy way to calculate the mean of `measure` within each factor in `type`. To place it in a real context, you can imagine that `type` was some sample type and `measure` was some measure performed on the samples.


## Data frames

1. We will continue with the vectors `type` and `measure` from the previous task. In a new code chunk: Create a data frame called `mydata` with these two vectors as columns. You can use the function `data.frame()`. 

```{r}
mydata<-data.frame(type, measure)
```
2. Use the functions 
    1. `head()`,
    2. `tail()`, 
    3. `summary()`, 
    4. and `dim()`

    to look at the data frame. 

3. Now, let's say that we are only interested in sample type `a`. Look at the column called `type` using the dollar sign `$`.

4. Use the `==` operator to find out which of the elements in this column that have the value `a`. Type 
```{r}
mydata$type == "a"
```

What you got is a vector of _logical_ values. 

5. Use the `which()` function with the expression above as argument. This will give you a vector with the positions of the type vector that equals `a`. Assign the vector of positions to a variable that you call `pos`
```{r}
pos<-which(mydata$type=="a")
```

6. Use square brackets to extract a subset of the data frame that contains type `a` (i.e the row numbers in `pos`). Inside the square brackets you first tell which rows, then which columns you want to see. Remember from the lecture that an empty space means that all should be used. 

7. Assign the subset to a variable called `mydata_out`.

```{r}
mydata_out<-mydata[pos,]
```


## Reading and writing text files

1. We will now print `mydata_out`  to a tab separated text file using the `write.table()` function. Insert a new R code chunk and play around with the arguments
    1. `col.names`
    2. `row.names`
    3. `quote`
    4. `sep`

    in `write.table()` and see what happens. You can open the file in a simple text editor to see how the output changes when you change the arguments.

```{r}
write.table(mydata_out, 
            "labtest20190401.txt",
            col.names=T, row.names=F, quote=F, sep="\t")
```

2. Now use the `read.table()` function to read the same data into R again, and save it as `mydata_in`. 

```{r}
mydata_in<-read.table("labtest20190401.txt",
                      header=T, sep="\t", as.is=T)
```

3. Are `mydata_in` and `mydata_out` identical? Use the `summary()` function on each of them. Is there any difference? 




 
***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/bcfgothenburg/HT23/wiki/Next-Generation-Sequencing-data-analysis-with-clinical-applications) 
***

_Created by Marcela Dávila, 2023._




