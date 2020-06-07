---
output:
  rmarkdown::github_document:
     pandoc_args: --webtex
---


## R Markdown

This is an R Markdown document. Markdown is a simple formatting syntax for authoring HTML, PDF, and MS Word documents. For more details on using R Markdown see <http://rmarkdown.rstudio.com>.

When you click the **Knit** button a document will be generated that includes both content as well as the output of any embedded R code chunks within the document. You can embed an R code chunk like this:


```r
summary(cars)
#>      speed           dist       
#>  Min.   : 4.0   Min.   :  2.00  
#>  1st Qu.:12.0   1st Qu.: 26.00  
#>  Median :15.0   Median : 36.00  
#>  Mean   :15.4   Mean   : 42.98  
#>  3rd Qu.:19.0   3rd Qu.: 56.00  
#>  Max.   :25.0   Max.   :120.00
```


$$E = \frac{mc^2}{\sqrt{1-\frac{v^2}{c^2}}}$$

Let the data matrix $\mathbf{X}$ be *n x p* size, where *n* is the number of samples and *p* is the number of variables. Let us assume that it is centered, i.e. column means have been subtracted and are now equal to zero.
Then the *p x p* covariance matrix is given by $\mathbf{C}$
$$\mathbf{C}=\mathbf{X}^T\mathbf{X}/(n-1).$$
As it is a square symetric matrix, it can be diagonalised as follows:
$$\mathbf{C}=\mathbf{V}\mathbf{\Lambda}\mathbf{V}^T,$$
where $\mathbf{V}$ is a matrix orthogonal eigenvectors (each column is an eigenvector) and $\mathbf{\Lambda}$ is a diagonal matrix with eigenvalues $\lambda_i$ in the decreasing order from the largest to the smallest value on the diagonal. 
## Including Plots

You can also embed plots, for example:

![](Figures/pressure-1.png)

$$\mathbf{X} = \left[\begin{array}
{rrr}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{array}\right]
$$

$$\frac{4z^3}{16}$$
$$\sum_{i=1}^{n}\left( \frac{X_i}{Y_i} \right)$$
$$\frac{4z^3}{16}$$
$$\sqrt{b^2 - 4ac}$$



Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot.
try
