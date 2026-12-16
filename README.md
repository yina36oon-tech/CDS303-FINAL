# Final Project CDS303 FALL2026
## Anza Amatya and Yina Yoon

## Project Overview

This project examines where and when crime was reported in Washington, DC in 2025, and how those patterns relate to the economic characteristics of the neighborhoods where the incidents occurred. The main dataset is Crime Incidents in 2025 from Open Data DC, which records the location, offense type and police shift (day, evening or midnight) of each reported incident. Each incident was assigned to its census tract using the 2020 census tract boundaries, and the tract-level crime data was merged with the American Community Survey (ACS) 5-Year Economic Characteristics data on household income, poverty and employment.

For each of 202 census tracts, we built eight variables: violent and property crime rates, the share of crime in each police shift, mean household income, poverty rate and employment rate. We used PCA to see how these variables move together, then grouped the tracts into four neighborhood types with K-means clustering. A Random Forest classifier was trained to predict each tract's cluster, and SHAP was used to explain which variables distinguish each cluster.

The analysis found four types of neighborhoods: wealthy areas where crime happens mostly during the day, average mixed neighborhoods, busy areas with high evening property crime, and high-poverty, low-employment areas with the most violent crime, much of it late at night.

### Initial Research Question
How do spatial and temporal patterns of crime in Washington DC relate to the economic characteristics of the regions where the incidents occur?

### Final Research Question
Where and when does crime happen across Washington, DC census tracts in 2025, and how do employment, poverty and household income relate to those patterns?

### Sessions
[Session1](Session1.md)

[Session2](FinalProject2.ipynb)

[Report on Session2](ProjectReport.md)

[Final Project Report](<Final Project Report.md>)

### Generative AI Disclosure

We used AI to help interpret our clustering and SHAP results, find background sources, and edit this report. All data processing, analysis and code were done by our team, and we reviewed and verified all AI-assisted content against our notebook results.
