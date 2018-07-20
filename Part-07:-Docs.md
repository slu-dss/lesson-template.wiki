The `docs/` subdirectory is used because GitHub pages can build and serve a site if its source files are housed within this specific subdirectory. For lessons, this allows us to serve overview slides created with the [`xaringan` package](https://github.com/yihui/xaringan), making them available to participants online.

## Goal
The goal of the slides is to visually introduce concepts relevant to a particular lesson. These may include links to other DSS content, definitions of basic terms, examples of relevant function syntax, sample plots, and example output. If there are elements of a lesson that are "overview" or that do not neatly fit into the narrative of the lesson's notebooks, the slides are a great place for that content to live.

## `xaringan`
[Yihui Xie](https://yihui.name/en/), the developer of `knitr` and other literate programming tools, has created a development package for creating `remark.js` slides from RMarkdown. The [`xaringan` package](https://github.com/yihui/xaringan) therefore fits nicely into our RMarkdown based workflow for lesson development and dissemination. It is only available via GitHub:

```r
remotes::install_github("yihui/xaringan")
```

Here are a few examples of structuring `xaringan` slides:

* Yihui's [sample slides](https://slides.yihui.name/xaringan/#1)
* [Sample slides](https://slu-dss.github.io/lesson-template/#1) from the DSS lesson template ([source](https://github.com/slu-dss/lesson-template/blob/master/docs/index.Rmd))

## Serving Slides
When you create a slide deck, be sure to name it `index.Rmd` and place it in the `docs/` subfolder. When rendered, this will allow you to serve the deck using GitHub pages. When it is ready to serve, go to the `Settings` tab and scroll down to the `GitHub Pages` section. Make sure `master branch /docs folder` is selected as the source. You'll want to copy to the html link provided here into the website field for your repo's metadata.