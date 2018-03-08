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

The `challenge/`, `docs/`, and `notebook/` folders are described in other parts of the wiki along with the `README.md` file. All other elements are described below. 

## File Formats
In general, all files within a lesson should use plain text. For text documents, markdown or Rmarkdown files are preferred because they can be rendered online by GitHub and are supported by RStudio. RStudio has [excellent resources](https://rmarkdown.rstudio.com/lesson-1.html) for learning Rmarkdown and for working with it in RStudio. Data files should be provided in `.csv` format unless a specific type of data, like GIS shape files, are required for a particular lesson. **Our older lessons use `.R` scripts exclusively. These need to be converted to `.Rmd` files.**

## .gitignore
Each lesson **must** include a `.gitignore` file that matches the file included in the [lesson template](https://github.com/slu-dss/lesson-template/blob/master/.gitignore). A `.gitignore` file prevents certain file types from being tracked by Git. This particular `.gitignore` file excludes problematic files (like `.exe`, `.dmg`, or `.zip`), files specific to certain operating systems (like macOS `.DS_Store` files), and a range of temporary `R` files. **Our older lessons use a different `.gitignore` file structure that needs to be updated.**

## CONDUCT.md
Our lessons should all include a contributor code of conduct, which is adapted from the [Contributor Covenant](https://www.contributor-covenant.org). This is an explicit statement on our part that participants from any background are welcome at our sessions and in our GitHub organization. **None of our lessons contain this text file currently.** 

## CONTRIBUTORS.md
Our lessons should also acknowledge anyone who has contributed either to the original development of the lesson or its subsequent maintenance. **None of our lessons contain this text file currently.** 

## Lesson Handout
We have recently started providing handouts during the meeting for each lesson. A `.pdf` version of these handouts should be made available. It should be named in the same way as the repository - i.e. the handout for the `getting-started-01` lesson should be named `getting-started-01.pdf`. **Our older lessons do not have handouts at all, and the newer lesson handouts need to be renamed. The handout template needs to be made available.**

