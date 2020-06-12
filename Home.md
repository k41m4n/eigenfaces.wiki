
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

![E = \\frac{mc^2}{\\sqrt{1-\\frac{v^2}{c^2}}}](https://latex.codecogs.com/png.latex?E%20%3D%20%5Cfrac%7Bmc%5E2%7D%7B%5Csqrt%7B1-%5Cfrac%7Bv%5E2%7D%7Bc%5E2%7D%7D%7D "E = \frac{mc^2}{\sqrt{1-\frac{v^2}{c^2}}}")

Let the data matrix ![\\mathbf{X}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BX%7D "\mathbf{X}") be *n x p* size, where *n* is the number of data rows and *p* is the number of data columns in this matrix. We can analysis the data matrix by row or column. Each data row represents a sample, and each data column represents a variable. Let us assume that it is centered, i.e. column means have been subtracted and are now equal to zero. Then the *p x p* covariance matrix is given by ![\\mathbf{C}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BC%7D "\mathbf{C}"):

![\\mathbf{C}=\\mathbf{X}^T\\mathbf{X}/(n-1).](https://latex.codecogs.com/png.latex?%5Cmathbf%7BC%7D%3D%5Cmathbf%7BX%7D%5ET%5Cmathbf%7BX%7D%2F%28n-1%29. "\mathbf{C}=\mathbf{X}^T\mathbf{X}/(n-1).")

As it is a square symmetric matrix, it can be diagonalised as follows:

![\\mathbf{C}=\\mathbf{V}\\mathbf{\\Lambda}\\mathbf{V}^T,](https://latex.codecogs.com/png.latex?%5Cmathbf%7BC%7D%3D%5Cmathbf%7BV%7D%5Cmathbf%7B%5CLambda%7D%5Cmathbf%7BV%7D%5ET%2C "\mathbf{C}=\mathbf{V}\mathbf{\Lambda}\mathbf{V}^T,")

where ![\\mathbf{V}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BV%7D "\mathbf{V}") is a matrix of orthogonal eigenvectors (where each column is an eigenvector) and ![\\mathbf{\\Lambda}](https://latex.codecogs.com/png.latex?%5Cmathbf%7B%5CLambda%7D "\mathbf{\Lambda}") is a diagonal matrix with eigenvalues ![\\lambda\_i](https://latex.codecogs.com/png.latex?%5Clambda_i "\lambda_i") in the decreasing order from the largest to the smallest value on the diagonal. The eigenvectors determine principal directions or principal axes of the data. The variables corresponding to these principal axes are known as principal components. Projections of the data on the principal axes gives scores of these principal components. The ![j](https://latex.codecogs.com/png.latex?j "j")-th principal component is given by ![j](https://latex.codecogs.com/png.latex?j "j")-th column of the matrix product ![\\mathbf{XV}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BXV%7D "\mathbf{XV}"). The coordinates of the ![i](https://latex.codecogs.com/png.latex?i "i")-th row of ![\\mathbf{XV}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BXV%7D "\mathbf{XV}") data point in the new PC space are given by the ![i](https://latex.codecogs.com/png.latex?i "i")-th row of the matrix product ![\\mathbf{XV}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BXV%7D "\mathbf{XV}").

If we now perform singular value decomposition of ![\\mathbf{X}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BX%7D "\mathbf{X}"), we obtain a decomposition

![\\mathbf{X}=\\mathbf{U}\\mathbf{S}\\mathbf{V}^T,](https://latex.codecogs.com/png.latex?%5Cmathbf%7BX%7D%3D%5Cmathbf%7BU%7D%5Cmathbf%7BS%7D%5Cmathbf%7BV%7D%5ET%2C "\mathbf{X}=\mathbf{U}\mathbf{S}\mathbf{V}^T,")

 where ![\\mathbf{U}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BU%7D "\mathbf{U}") is an orthonormal matrix and ![\\mathbf{S}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BS%7D "\mathbf{S}") is the diagonal matrix of singular values. From here one can easily see that

![\\mathbf{C}=(\\mathbf{U}\\mathbf{S}\\mathbf{V}^T)^T\\mathbf{U}\\mathbf{S}\\mathbf{V}^T/(n-1),](https://latex.codecogs.com/png.latex?%5Cmathbf%7BC%7D%3D%28%5Cmathbf%7BU%7D%5Cmathbf%7BS%7D%5Cmathbf%7BV%7D%5ET%29%5ET%5Cmathbf%7BU%7D%5Cmathbf%7BS%7D%5Cmathbf%7BV%7D%5ET%2F%28n-1%29%2C "\mathbf{C}=(\mathbf{U}\mathbf{S}\mathbf{V}^T)^T\mathbf{U}\mathbf{S}\mathbf{V}^T/(n-1),")

![\\mathbf{C}=\\mathbf{V}^T\\mathbf{S}\\mathbf{U}^T\\mathbf{U}\\mathbf{S}\\mathbf{V}^T/(n-1),](https://latex.codecogs.com/png.latex?%5Cmathbf%7BC%7D%3D%5Cmathbf%7BV%7D%5ET%5Cmathbf%7BS%7D%5Cmathbf%7BU%7D%5ET%5Cmathbf%7BU%7D%5Cmathbf%7BS%7D%5Cmathbf%7BV%7D%5ET%2F%28n-1%29%2C "\mathbf{C}=\mathbf{V}^T\mathbf{S}\mathbf{U}^T\mathbf{U}\mathbf{S}\mathbf{V}^T/(n-1),")

![\\mathbf{C}=\\mathbf{V}^T\\frac{\\mathbf{S}^2}{n-1}\\mathbf{V}^T,](https://latex.codecogs.com/png.latex?%5Cmathbf%7BC%7D%3D%5Cmathbf%7BV%7D%5ET%5Cfrac%7B%5Cmathbf%7BS%7D%5E2%7D%7Bn-1%7D%5Cmathbf%7BV%7D%5ET%2C "\mathbf{C}=\mathbf{V}^T\frac{\mathbf{S}^2}{n-1}\mathbf{V}^T,")

meaning that right singular vectors ![\\mathbf{V}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BV%7D "\mathbf{V}") are principal directions and singular values are related to the eigenvalues of covariance matrix via

![\\lambda\_i=s\_i^2/(n-1).](https://latex.codecogs.com/png.latex?%5Clambda_i%3Ds_i%5E2%2F%28n-1%29. "\lambda_i=s_i^2/(n-1).")

 Principal components are given by

![\\mathbf{XV}=\\mathbf{USV}^T\\mathbf{V}=\\mathbf{US}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BXV%7D%3D%5Cmathbf%7BUSV%7D%5ET%5Cmathbf%7BV%7D%3D%5Cmathbf%7BUS%7D "\mathbf{XV}=\mathbf{USV}^T\mathbf{V}=\mathbf{US}")

. If ![\\mathbf{X}=\\mathbf{USV}^T](https://latex.codecogs.com/png.latex?%5Cmathbf%7BX%7D%3D%5Cmathbf%7BUSV%7D%5ET "\mathbf{X}=\mathbf{USV}^T"), then columns of ![\\mathbf{V}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BV%7D "\mathbf{V}") are orthonormal principal directions) determining principal axis. Columns of ![\\mathbf{US}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BUS%7D "\mathbf{US}") are principal components with their scores Singular values ![s\_i](https://latex.codecogs.com/png.latex?s_i "s_i") are related to the eigenvalues ![\\lambda\_i](https://latex.codecogs.com/png.latex?%5Clambda_i "\lambda_i") of covariance matrix ![\\mathbf{C}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BC%7D "\mathbf{C}") via

![\\lambda\_i=s\_i^2/(n-1).](https://latex.codecogs.com/png.latex?%5Clambda_i%3Ds_i%5E2%2F%28n-1%29. "\lambda_i=s_i^2/(n-1).")

Eigenvalues ![\\lambda\_i](https://latex.codecogs.com/png.latex?%5Clambda_i "\lambda_i") show varinaces of the respective PCs.

In statistics, a data point (or observation) is a set of one or more measurements on a single member of a statistical population.

the x-coordinates of projection points

The variance along the x-axis is the variance of the feature (variable?) represented by that axis, i.e. the variance of the x-coordinates of the dataset. To generalise this notion to any line in space: the x-coordinates of the data points are merely their projections on the x-axis. Using this fact, we can easily find that the variance along any line by projecting our points on the unit vector representing the line, and then taking variance of these projections.

If ![\\mathbf{A}](https://latex.codecogs.com/png.latex?%5Cmathbf%7BA%7D "\mathbf{A}") is n X d mean-centered data matrix, where n is the number of samples (data points?) and d is the number of dimensions (features, variables?)

Including Plots
---------------

You can also embed plots, for example:

![](Figures/pressure-1.png)

![\\mathbf{X} = \\left\[\\begin{array}
{rrr}
1 & 2 & 3 \\\\
4 & 5 & 6 \\\\
7 & 8 & 9
\\end{array}\\right\]
](https://latex.codecogs.com/png.latex?%5Cmathbf%7BX%7D%20%3D%20%5Cleft%5B%5Cbegin%7Barray%7D%0A%7Brrr%7D%0A1%20%26%202%20%26%203%20%5C%5C%0A4%20%26%205%20%26%206%20%5C%5C%0A7%20%26%208%20%26%209%0A%5Cend%7Barray%7D%5Cright%5D%0A "\mathbf{X} = \left[\begin{array}
{rrr}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{array}\right]
")

![\\frac{4z^3}{16}](https://latex.codecogs.com/png.latex?%5Cfrac%7B4z%5E3%7D%7B16%7D "\frac{4z^3}{16}")

![\\sum\_{i=1}^{n}\\left( \\frac{X\_i}{Y\_i} \\right)](https://latex.codecogs.com/png.latex?%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft%28%20%5Cfrac%7BX_i%7D%7BY_i%7D%20%5Cright%29 "\sum_{i=1}^{n}\left( \frac{X_i}{Y_i} \right)")

![\\frac{4z^3}{16}](https://latex.codecogs.com/png.latex?%5Cfrac%7B4z%5E3%7D%7B16%7D "\frac{4z^3}{16}")

![\\sqrt{b^2 - 4ac}](https://latex.codecogs.com/png.latex?%5Csqrt%7Bb%5E2%20-%204ac%7D "\sqrt{b^2 - 4ac}")

Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot. try

one ![e^{i\\pi} = -1](https://latex.codecogs.com/png.latex?e%5E%7Bi%5Cpi%7D%20%3D%20-1 "e^{i\pi} = -1") two

asd cf <img src="https://math.now.sh?inline=\log\prod^N_{i}x_{i}=\sum^N_i\log{x_i}" style="vertical-align:baseline"> rsd
