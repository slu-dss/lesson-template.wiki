One project we are currently undertaking is to standardize how our lessons are structured and what materials they contain.

## Overview of Lesson Structure
A typical lesson should be structured with the following elements:

```
|-- challenge/
|     |-- challenge.Rmd
|     |-- challengeSolution.Rmd
|
|-- data/
|     |-- data.csv
|
|-- docs/
|     |-- img/ 
|          |-- slide-image.png
|     |-- libs/
|          |-- remark-css/
|                |-- default.css
|                |-- default-fonts.css
|     |-- index.html
|     |-- index.Rmd
|
|-- img/
|     |-- logo.png
|     |-- sluLogo.png
|
|-- notebook/
|     |-- notebook.Rmd
|     |-- notebookSolution.Rmd
|
|-- .gitignore
|-- CONDUCT.md
|-- CONTRIBUTORS.md
|-- lessonName.pdf
|-- lessonName.Rproj
|-- LICENSE
|-- NEWS.md
|-- README.md
```

## File Formats
In general, all files within a lesson should use plain text. For text documents, markdown or Rmarkdown files are preferred because they can be rendered online by GitHub and are supported by RStudio. RStudio has [excellent resources](https://rmarkdown.rstudio.com/lesson-1.html) for learning Rmarkdown and for working with it in RStudio. Data files should be provided in `.csv` format unless a specific type of data, like GIS shape files, are required for a particular lesson.