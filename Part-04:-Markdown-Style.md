The following elements of Markdown style should be used across all `.Rmd` files and `.md` files except for the `YAML` format, which is specific to `.Rmd` files.

## YAML Heading
The `YAML ` heading should contain the following default syntax, which mirrors other lesson notebooks in style and substance.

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

## Headers
Limit the use of headers in both documentation and lesson notebooks to the second and third level markdown headers (i.e. `##` and `###`). Also use unclosed atx style headers:

```
## Use this format for headers

And not this format
-------------------
```

Finally, do not use `typewriter` text in headers.

## Typewriter Text
Use `typewriter` text for file names, lesson names, and function/command names.