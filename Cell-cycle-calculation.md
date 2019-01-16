Not the fastest computation, but you only have to do it once.

``` r
library(scrunchy)
library(dplyr)
#> 
#> Attaching package: 'dplyr'
#> The following objects are masked from 'package:stats':
#> 
#>     filter, lag
#> The following objects are masked from 'package:base':
#> 
#>     intersect, setdiff, setequal, union

# takes about ~10 minutes for full data set
fsce_small <- calc_cell_cycle(fsce_small)

df <- left_join(tidy_dims(fsce_small), tidy_coldata(fsce_small))
#> Joining, by = "cell_id"

plot_dims(df, UMAP1, UMAP2, cell_cycle, size = 1)
```

![](https://i.imgur.com/yvjoC8y.png)

<sup>Created on 2019-01-15 by the [reprex package](https://reprex.tidyverse.org) (v0.2.1)</sup>