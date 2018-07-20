The following elements of `R` style should be used across all `.Rmd` files.

## Tidyverse-centric Style
Where possible, `tidyverse` packages are preferred over other approaches. This means that we prioritize teaching `dplyr` for cleaning data, `ggplot2` for plotting, and `readr` for loading `.csv` data. In all of these cases, other solutions exist in `R`. Instructors can refer minimally to `base` approaches or other common ways of working with data, but should keep the focus on `tidyverse` packages. For example, `readr` package's `read_csv()` function should be used rather than `read.csv()`. Instructors can (and should) note that the common approach of `read.csv()` has some drawbacks that the tidyverse version overcomes.

## Loading Tidyverse Packages
The syntax `load(tidyverse)` should _not_ be used in lessons - it is preferable to load individual `tidyverse` packages instead:

```r
library(dplyr)    # data wrangling
library(ggplot2)  # plotting
```

Note also that packages are loaded along with a quick description of their _function_.

## Pipelines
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