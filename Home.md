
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

![E = \\frac{mc^2}{\\sqrt{1-\\frac{v^2}{c^2}}}](https://ibm.codecogs.com/png.latex?E%20%3D%20%5Cfrac%7Bmc%5E2%7D%7B%5Csqrt%7B1-%5Cfrac%7Bv%5E2%7D%7Bc%5E2%7D%7D%7D "E = \frac{mc^2}{\sqrt{1-\frac{v^2}{c^2}}}")

Let the data matrix ![\\mathbf{X}](https://ibm.codecogs.com/png.latex?%5Cmathbf%7BX%7D "\mathbf{X}") be *n x p* size, where *n* is the number of samples and *p* is the number of variables. Let us assume that it is centered, i.e. column means have been subtracted and are now equal to zero. Then the *p x p* covariance matrix is given by ![\\mathbf{C}](https://ibm.codecogs.com/png.latex?%5Cmathbf%7BC%7D "\mathbf{C}"):

![\\mathbf{C}=\\mathbf{X}^T\\mathbf{X}/(n-1).](https://ibm.codecogs.com/png.latex?%5Cmathbf%7BC%7D%3D%5Cmathbf%7BX%7D%5ET%5Cmathbf%7BX%7D%2F%28n-1%29. "\mathbf{C}=\mathbf{X}^T\mathbf{X}/(n-1).")

As it is a square symetric matrix, it can be diagonalised as follows:

![\\begin{equation}
\\mathbf{C}=\\mathbf{V}\\mathbf{\\Lambda}\\mathbf{V}^T
\\end{equation},](https://ibm.codecogs.com/png.latex?%5Cbegin%7Bequation%7D%0A%5Cmathbf%7BC%7D%3D%5Cmathbf%7BV%7D%5Cmathbf%7B%5CLambda%7D%5Cmathbf%7BV%7D%5ET%0A%5Cend%7Bequation%7D%2C "\begin{equation}
\mathbf{C}=\mathbf{V}\mathbf{\Lambda}\mathbf{V}^T
\end{equation},")

where ![\\mathbf{V}|](https://ibm.codecogs.com/png.latex?%5Cmathbf%7BV%7D%7C "\mathbf{V}|") is a matrix orthogonal eigenvectors (each column is an eigenvector) and ![\\mathbf{\\Lambda}](https://ibm.codecogs.com/png.latex?%5Cmathbf%7B%5CLambda%7D "\mathbf{\Lambda}") is a diagonal matrix with eigenvalues ![\\lambda\_i](https://ibm.codecogs.com/png.latex?%5Clambda_i "\lambda_i") in the decreasing order from the largest to the smallest value on the diagonal. \#\# Including Plots

You can also embed plots, for example:

![](Figures/pressure-1.png)

![\\mathbf{X} = \\left\[\\begin{array}
{rrr}
1 & 2 & 3 \\\\
4 & 5 & 6 \\\\
7 & 8 & 9
\\end{array}\\right\]
](https://ibm.codecogs.com/png.latex?%5Cmathbf%7BX%7D%20%3D%20%5Cleft%5B%5Cbegin%7Barray%7D%0A%7Brrr%7D%0A1%20%26%202%20%26%203%20%5C%5C%0A4%20%26%205%20%26%206%20%5C%5C%0A7%20%26%208%20%26%209%0A%5Cend%7Barray%7D%5Cright%5D%0A "\mathbf{X} = \left[\begin{array}
{rrr}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{array}\right]
")

![\\frac{4z^3}{16}](https://ibm.codecogs.com/png.latex?%5Cfrac%7B4z%5E3%7D%7B16%7D "\frac{4z^3}{16}")

![\\sum\_{i=1}^{n}\\left( \\frac{X\_i}{Y\_i} \\right)](https://ibm.codecogs.com/png.latex?%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft%28%20%5Cfrac%7BX_i%7D%7BY_i%7D%20%5Cright%29 "\sum_{i=1}^{n}\left( \frac{X_i}{Y_i} \right)")

![\\frac{4z^3}{16}](https://ibm.codecogs.com/png.latex?%5Cfrac%7B4z%5E3%7D%7B16%7D "\frac{4z^3}{16}")

![\\sqrt{b^2 - 4ac}](https://ibm.codecogs.com/png.latex?%5Csqrt%7Bb%5E2%20-%204ac%7D "\sqrt{b^2 - 4ac}")

 one two three ![\\sum\_{\\foralli}{x\_i^{2}}](https://ibm.codecogs.com/png.latex?%5Csum_%7B%5Cforalli%7D%7Bx_i%5E%7B2%7D%7D "\sum_{\foralli}{x_i^{2}}") four

Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot. try

<dl>
<dt>
Definition list
</dt>
<dd>
Is something people use sometimes.
</dd>
<dt>
Markdown in HTML
</dt>
<dd>
<MATH>∫*a*<sup>b</sup>{f(x)<over>1+x} dx</MATH> <em>tags</em>.
</dd>
</dl>
