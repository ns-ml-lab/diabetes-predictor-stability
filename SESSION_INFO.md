# Software versions

## Report build (`report/report.pdf`)

The PDF in this repository was rendered on December 19, 2026 with:

| Software | Version |
|---|---|
| R | 4.3.3 |
| Quarto | 1.6.43 |
| XeTeX (TeX Live) | 2023 |
| tidyverse | 2.0.0 |
| dplyr | 1.1.4 |
| tidyr | 1.3.1 |
| readr | 2.1.5 |
| purrr | 1.0.2 |
| stringr | 1.5.1 |
| forcats | 1.0.0 |
| tibble | 3.2.1 |
| scales | 1.3.0 |
| flextable | 0.9.4 |
| knitr | 1.45 |
| rmarkdown | 2.25 |

Operating system: Ubuntu 24.04.

## Analysis (`analysis/*.qmd`)

The analysis files were rendered in November 2026 with Quarto 1.9.36. The R
version and the versions of `haven`, `grpreg`, `ranger`, `ggplot2` and the
other packages used for the analysis were not recorded at the time, so no
`renv.lock` is provided.

To record them on the machine that ran the analysis, run in R from the
repository root:

```r
writeLines(capture.output(sessionInfo()), "analysis_session_info.txt")
# or, for a lockfile:
# install.packages("renv"); renv::init(bare = TRUE); renv::snapshot()
```
