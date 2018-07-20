The following elements of `R` style should be used across all .Rmd files.

## Tidyverse-centric Style
The syntax `load(tidyverse)` should _not_ be used in lessons - it is preferable to load individual `tidyverse` packages instead:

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