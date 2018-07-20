The `notebook/` directory should contain two notebooks. The primary notebook should introduce two data sets to illustrate the concepts covered in the lesson. One data set should be used for examples, and one data set should be used for giving participants an opportunity to practice.

## Heading
The `yaml` heading should contain the following default syntax, which mirrors other lesson notebooks in style and substance.

```yaml
---
title: "<LESSON>"
author: "<AUTHOR NAME>"
date: '(`r format(Sys.time(), "%B %d, %Y")`)'
output:
  github_document: default
  html_notebook: default
---
```

## Basic Format
The notebook should include a short introduction block that provides an overview of the lesson. The dependencies should then be loaded followed by data used in the lesson. For both the dependencies and the data, there should be code blocks that are completed that illustrate the process of loading packages or data. There should then be empty code blocks that give participants an opportunity to practice copying the syntax. All code chunks should be named.

## Tidyverse-centric Style
For packages, one or two of the lesson's dependencies should be loaded with the provided code and participants should write code to load the remaining dependencies. The syntax `load(tidyverse)` should _not_ be used in lessons - it is preferable to load individual `tidyverse` packages instead:

```r
library(dplyr)    # data wrangling
library(ggplot2)  # plotting
```

Note also that packages are loaded along with a quick description of their _function_.

Since data should be provided as `.csv` files, the `readr` package's `read_csv()` function should be used rather than `read.csv()`. This advice generalizes to other operations as well - where possible, `tidyverse` packages are preferred over other approaches. 

Pipelines (`%>%`) should be used whenever possible but should be kept short. The following pipeline format is preferred:

```r
data %>%
   function() %>%
   function() -> result
```

This encourages participants to read pipelines as "taking data _then_ executing a function _then_ executing another function and writing the results to the object `result`". 

Pipelines written in the following ways should be avoided:

```r
data <- result %>%
   function() %>%
   function()

data %<>%
   function() %>%
   function()
```

They both lack clarity about the order in which functions are executed and results applied to the `data` object.

## Completed Notebook
A second copy of the lesson notebook should be included that contains completed R syntax. This notebook should be tested manually to make sure that it knits without error, and it should be added to the continuous integration builds for both Travis and Appveyor.