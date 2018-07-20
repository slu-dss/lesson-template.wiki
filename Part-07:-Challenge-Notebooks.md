The `challenge/` directory should contain two notebooks. The primary challenge notebook should introduce a new data set not otherwise used during the lesson and provide some initial prompts for how it should be analyzed. Unlike the lesson notebooks, it should not give extensive headings or pre-made code blocks. This gives students the opportunity to develop literature programming and notebook development skills. The instructions, however, should follow carefully the workflows presented in the accompanying lesson.

Both notebooks should adhere to the Markdown and `R` standards covered in [Part 3 for `R` code](https://github.com/slu-dss/lesson-template/wiki/Part-03:-R-Code-Style) and [Part 4 for Markdown](https://github.com/slu-dss/lesson-template/wiki/Part-04:-Markdown-Style).

## Heading
The `yaml` heading should contain the following default syntax, which mirrors other lesson notebooks in style and substance.

```yaml
---
title: "<LESSON> Challenge"
author: "<STUDENT NAME>"
date: '(`r format(Sys.time(), "%B %d, %Y")`)'
output:
  github_document: default
  html_notebook: default
---
```

## Basic Format
The notebook should include a short instruction block as well as a numerical listing of the major tasks to be accomplished. The dependencies should then be loaded - this area can be used as a reminder of the the literate programming style and should contain a pre-formatted code chunk for loading packages. A basic outline of headers for the first task should follow as a reminder of how Markdown headers are formatted.

```markdown
## Instructions
This is the challenge notebook for the... DSS lesson. We've provided a little bit of structure, including a short example of the literate programming style, to help get you started!

### Tasks

1. major task 1
2. major task 2
3. major task 3

## Load Dependencies
The following code loads the package dependencies.

<SAMPLE CODE CHUNK>

We now have the packages needed for our analyses.

## Load Data

## Major Task 1
### Minor Task 1a
### Minor Task 1b

## Major Task 2
```

## Completed Notebook
A second copy of the challenge notebook should be included that contains completed `R` syntax and literate programming narrative. Please see Part 8 for a description of the programming practices to be followed in the completed notebook. This notebook should be tested manually to make sure that it knits without error, and it should be added to the continuous integration builds for both Travis and Appveyor.