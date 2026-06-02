# Polyphenol Estimator: A Demonstratation with NHANES 2021-2023 Dietary Data 
This repository contains scripts for the descriptive analysis of polyphenol intakes and dietary inflammatory index (DII) scores from adults in the 2021-2023 cycle of What We Eat in America (WWEIA), National Health and Nutrition Examination Survey (NHANES). Polyphenol intake and DII data were derived by running "Individual Foods Files" from Automated Multiple-Pass Method (AMPM) recalls through [Polyphenol Estimator](https://swi1.github.io/polyphenol_estimator/). 

## Check Out Our Preprint!
The preprint for "Polyphenol Estimator: A New Tool to Estimate Dietary Polyphenol Intake from ASA24 and NHANES Dietary Data" is available on [*medRxiv*](https://doi.org/10.64898/2026.05.27.26353727).

The preprint can be cited as follows:
```
Wilson SMG, Oliver A, Lemay DG. Polyphenol Estimator: A New Tool to Estimate Dietary Polyphenol Intake from ASA24 and NHANES Dietary Data. medRxiv. 2026:2026.05.27.26353727. doi: 10.64898/2026.05.27.26353727.
```
## Required Input Files
To recreate the analysis used use the R scripts provided in this repository, interested users should first prepare dietary and demographic data from the 2021-2023 cycle of What We Eat in America (WWEIA), National Health and Nutrition Examination Survey (NHANES). Our NHANES data preprocessing script is provided on the Polyphenol Estimator Tutorial here: [NHANES data preprocessing script](https://swi1.github.io/polyphenol_estimator/webpages/preparing_diet_data_NHANES.html).

## Overview of R Scripts
1. **A1_NHANES_Demographic_Summary.Rmd**
    - Provides in-line summaries for NHANES demographic variables (age, sex, ethnicity).
2. **A2_NHANES_Food_Contributors.Rmd**
    - Examines the top food contributors to total polyphenol intake and generates Manuscript Table 1
3. **A3_NHANES_Dietary_Visualizations.Rmd**
    - Generates data visualizations of each primary output from Polyphenol Estimator (Manuscript Figure 2)
4. **A4_NHANES_DII_visuals.Rmd**
    - Calculates the 28-component DII, generates visualizations of DII scores (Manuscript Figure 3), and performs analyses to examine differences between DII calculations (28- vs 42-component DII).