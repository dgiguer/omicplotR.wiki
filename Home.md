# Welcome to omicplotR!

omicplotR is an R package that generates a user interface using `Shiny` to facilitate visual exploration of high-throughput sequencing data without intimate knowledge of the R command line.  

# Getting started

1. Make sure you have the most recent version of R or RStudio installed. Currently, this is 3.4.2. 

For Windows:
* Download the setup file for R from the following link: [R for Windows](https://cran.r-project.org/bin/windows/base/)
* Open the downloaded .exe file and install R

For Mac:
* Download the appropriate version of .pkg file from the following link: [R for Mac](https://cran.r-project.org/bin/macosx/)

Optionally, you can install RStudio, which gives an interface to use R. I recommended this for new users to R. Download from this link: [Download RStudio](https://www.rstudio.com/products/rstudio/download/)

2. Install all required packages by copying the following into your console. If you already have these installed, please reinstall to make sure the packages and R are the most up to date. 

Install Bioconductor and ALDEx2  
Try http:// if https:// URLs are not supported  
`source("https://bioconductor.org/biocLite.R")`  
`biocLite()`  
`biocLite("ALDEx2")`  

`install.packages("shiny")`  
`install.packages("compositions")`  
`install.packages("zCompositions")`  
`install.packages("markdown")`  
`install.packages("propr")`   
`install.packages("igraph")`   
`install.packages("devtools")`  

# Installing omicplotR

For now, you can install omicplotR from my GitHub. Copy this into your R console.

`devtools::install_github("dgiguer/omicplotR_pkg", ref = "3.4")`   
`library(omicplotR)`    
`omicplotr.run()`  

For information, copy this into your R console. 

`?omicplotR`