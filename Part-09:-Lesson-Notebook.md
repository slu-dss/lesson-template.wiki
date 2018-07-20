The `notebook/` directory should contain two notebooks. The primary notebook should introduce two data sets to illustrate the concepts covered in the lesson. One data set should be used for examples, and one data set should be used for giving participants an opportunity to practice. 

Both notebooks should adhere to the Markdown and `R` standards covered in parts 3 and 4.

## Basic Format
The notebook should include a short introduction block that provides an overview of the lesson. The dependencies should then be loaded followed by data used in the lesson. For both the dependencies and the data, there should be code blocks that are completed that illustrate the process of loading packages or data. There should then be empty code blocks that give participants an opportunity to practice copying the syntax. All code chunks should be named.

## Completed Notebook
A second copy of the lesson notebook should be included that contains completed R syntax. This notebook should be tested manually to make sure that it knits without error, and it should be added to the continuous integration builds for both Travis and Appveyor.