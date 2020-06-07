
R Markdown
----------

This is an R Markdown document. Markdown is a simple formatting syntax for authoring HTML, PDF, and MS Word documents. For more details on using R Markdown see <http://rmarkdown.rstudio.com>.

When you click the **Knit** button a document will be generated that includes both content as well as the output of any embedded R code chunks within the document. You can embed an R code chunk like this:

``` r
summary(cars)
#>      speed           dist       
#>  Min.   : 4.0   Min.   :  2.00  
#>  1st Qu.:12.0   1st Qu.: 26.00  
#>  Median :15.0   Median : 36.00  
#>  Mean   :15.4   Mean   : 42.98  
#>  3rd Qu.:19.0   3rd Qu.: 56.00  
#>  Max.   :25.0   Max.   :120.00
```

![
E = \\frac{mc^2}{\\sqrt{1-\\frac{v^2}{c^2}}}
](https://latex.codecogs.com/png.latex?%0AE%20%3D%20%5Cfrac%7Bmc%5E2%7D%7B%5Csqrt%7B1-%5Cfrac%7Bv%5E2%7D%7Bc%5E2%7D%7D%7D%0A "
E = \frac{mc^2}{\sqrt{1-\frac{v^2}{c^2}}}
")

 Let the data matrix

![\\textbf{X}](https://latex.codecogs.com/png.latex?%5Ctextbf%7BX%7D "\textbf{X}")

 be on

![n x p](https://latex.codecogs.com/png.latex?n%20x%20p "n x p")

 size, where n is the number of samples and

![p](https://latex.codecogs.com/png.latex?p "p")

 is the number of variables. Let us assume that it is centered, i.e. column means have been subtracted and are now equal to zero. Then the

![p x p](https://latex.codecogs.com/png.latex?p%20x%20p "p x p")

 covariance matrix X is given by

![\\textbf{X}](https://latex.codecogs.com/png.latex?%5Ctextbf%7BX%7D "\textbf{X}")

Including Plots
---------------

You can also embed plots, for example:

![](Figures/pressure-1.png)

``` js
var s = "JavaScript syntax highlighting";
alert(s);
```

``` js
$('.title').css('color', 'red')
```

Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot. try
