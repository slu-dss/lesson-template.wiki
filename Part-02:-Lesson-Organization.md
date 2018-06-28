One project we are currently undertaking is to standardize how our lessons are structured and what materials they contain.

## Overview of Lesson Structure
A typical lesson should be structured with the following elements:

```
|-- .github/
|     |-- CODE_OF_CONDUCT.md
|     |-- CONTRIBUTING.md
|     |-- ISSUE_TEMPLATE.md
|     |-- SUPPORT.md
|
|-- challenge/
|     |-- challenge.Rmd (and output)
|     |-- challenge-complete.Rmd (and output)
|
|-- data/
|     |-- data.csv
|
|-- docs/
|     |-- img/ 
|          |-- slide-image.png
|     |-- libs/ (remark.js documents)
|     |-- index.html (remark.js output)
|     |-- index.Rmd
|
|-- extras/
|     |-- extraNotebook.Rmd (and output)
|
|-- img/
|     |-- logo.png
|     |-- sluLogo.png
|
|-- notebook/
|     |-- notebook.Rmd (and output)
|     |-- notebook-complete.Rmd (and output)
|
|-- references/
|     |-- DATA.md
|     |-- INDEX.md
|     |-- NEWS.md
|     |-- REFERENCE.md
|     |-- SETUP.md
|
|-- .gitignore
|-- .travis.yml
|-- CONTRIBUTORS.md
|-- DESCRIPTION
|-- LICENSE
|-- README.md
|-- appveyor.yml
|-- lessonName.pdf (handout)
|-- lessonName.Rproj

```

The `.github/`, `challenge/`, `docs/`, `notebook/`, and `references/` folders are described in other parts of the wiki along with the `README.md` file. All other elements are described below. 

## File Formats
In general, all files within a lesson should use plain text. For text documents, markdown or Rmarkdown files are preferred because they can be rendered online by GitHub and are supported by RStudio. RStudio has [excellent resources](https://rmarkdown.rstudio.com/lesson-1.html) for learning Rmarkdown and for working with it in RStudio. Data files should be provided in `.csv` format unless a specific type of data, like GIS shape files, are required for a particular lesson. **Our older lessons use `.R` scripts exclusively. These need to be converted to `.Rmd` files.**

## .gitignore
Each lesson **must** include a `.gitignore` file that matches the file included in the [lesson template](https://github.com/slu-dss/lesson-template/blob/master/.gitignore). A `.gitignore` file prevents certain file types from being tracked by Git. This particular `.gitignore` file excludes problematic files (like `.exe`, `.dmg`, or `.zip`), files specific to certain operating systems (like macOS `.DS_Store` files), and a range of temporary `R` files. The `.gitignore` file should explicitly block `.Rbuildignore` from being included in repos. **Our older lessons use a different `.gitignore` file structure that needs to be updated.**

## .travis.yml
This file is required for testing of repositories using [Travis-CI](https://travis-ci.org), which is a [continuous integration](https://en.wikipedia.org/wiki/Continuous_integration) service that offers testing for Linux and macOS. This file should be used to test any complete notebooks (the main lesson notebook, the challenge notebook, and any extra notebooks). We currently allow the `devel` (i.e. development) version of `R` to fail on macOS - there are some issues that are systemic with Travis and `r-devel`. We've retained it, however, so that once those issues are resolved we can integrate it into our testing. The only updates that should be needed to this file are on lines 21 and 22. **This file is not present in any of our lessons.**

## CONTRIBUTORS.md
Our lessons should also acknowledge anyone who has contributed either to the original development of the lesson or its subsequent maintenance. This should be a markdown file. **None of our lessons contain this text file currently.** 

## LICENSE
All of our repositories should be licensed with a Creative Commons [BY-SA 4.0 International license](https://creativecommons.org/licenses/by-sa/4.0/). This should be saved in a text file without a file extension so that GitHub recognizes the license type. Using Creative Commons has its pros and cons - a license like the GPL one we have been using recently is specifically designed for software but does not capture our teaching materials well. Since teaching materials make up more of each repo than code itself, Creative Commons seems like a better fit. **Our older lessons use the MIT license and some our newest lessons do use GPL.**

## appveyor.yml
This file is required for testing of repositories using [AppVeyor](https://www.appveyor.com, which is a [continuous integration](https://en.wikipedia.org/wiki/Continuous_integration) service that offers testing for Windows and Linux (though we only test on Windows). This file should be used to test any complete notebooks (the main lesson notebook, the challenge notebook, and any extra notebooks). The only updates that should be needed to this file are on lines 60 and 61. **This file is not present in any of our lessons.**

## Lesson Handout
We have recently started providing handouts during the meeting for each lesson. A `.pdf` version of these handouts should be made available. It should be named in the same way as the repository - i.e. the handout for the `research-01` lesson should be named `research-01.pdf`. **Our older lessons do not have handouts at all, and the newer lesson handouts need to be renamed. The handout template needs to be made available.**

## Lesson R Project
Each lesson should have a corresponding `R` project (`.Rproj` file). This is done to make both editing and using a lesson as easy as possible. Like lesson handouts, the `R` project should be named in the same way as the repository - i.e. the `R` project for the `research-01` lesson should be named `research-01.Rproj`. **Our older lessons do not have projects at all, and the newer lesson projects need to be renamed.**