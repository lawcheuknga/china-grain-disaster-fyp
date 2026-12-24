# Replication Package

**Thesis Title:** *The Mitigating Role of Agricultural Infrastructure and Productive Capacity in the Effects of Flood and Drought Exposure on Grain Productivity*  
**Author:** Law Cheuk Nga (SID: 23232307)  
**Course:** MATH 4998 Mathematical Science Project I  
**Institution:** Department of Mathematics, Hong Kong Baptist University  
**Supervisor:** Dr. Xiong, Zewei

## Contents

| File / Folder | Description |
| --- | --- |
| `china_provincial_panel_analysis.Rmd` | Complete R Markdown replication script (Parts 1–11): data checks, variable construction, descriptive statistics, baseline TWFE (`M1`), lag/persistence models (`M2`–`M3d`), contemporaneous/lagged/dynamic moderation models (`M4`–`M5e`), regional and production-zone heterogeneity, robustness checks (including leave-one-year-out and leave-one-province-out), provincial vulnerability ranking, and spatial analysis (Moran's *I*, SLX, SAR, SEM, SDM). |
| `china_provincial_panel_analysis.html` | Pre-knitted, self-contained HTML report containing all code, regression outputs, tables, and figures. Open directly in any web browser without installing R. |
| `china_31provinces_panel_2011_2022_rebuilt.csv` | Balanced provincial panel dataset covering 31 mainland Chinese provinces over 2011–2022 (*N* = 372), compiled from National Bureau of Statistics of China statistical yearbooks (including 2010 records used to construct 2011 one-year lags). |
| `output/` | Exported CSV tables and PNG figures generated automatically when knitting `china_provincial_panel_analysis.Rmd`. |

## Required R Packages

Install the required packages in R before reproducing the analysis:

```r
install.packages(c("rmarkdown", "tidyverse", "fixest", "spdep", "knitr", "splm", "MASS"))
```

## How to Reproduce

Keep `china_provincial_panel_analysis.Rmd` and `china_31provinces_panel_2011_2022_rebuilt.csv` in the same directory, then either:

- **RStudio:** Open `china_provincial_panel_analysis.Rmd` and click **Knit**, or
- **R / command line:** Run:

```r
rmarkdown::render("china_provincial_panel_analysis.Rmd")
```

This regenerates `china_provincial_panel_analysis.html` and all exported files under `output/`.
