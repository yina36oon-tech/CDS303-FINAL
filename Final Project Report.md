# Final Project Report: Characterization of DC Neighbourhoods

## 1. Research Question and Intended Audience

### Research question
Where and when does crime happen across Washington, DC census tracts in 2025, and how do employment, poverty and household income relate to those patterns?

### Intended audience

1. **DC Metropolitan Police Department (MPD):** district commanders and crime analysts
2. **DC government agencies that run workforce and anti-poverty programs:** the Department of Employment Services (DOES) and the Office of Neighborhood Safety and Engagement (ONSE)
3. **Nonprofits that run violence-prevention or youth programs**
4. **Small business owners**

## 2. Data Integration and PCA Summary

### 2.1 Data integration

We used three public datasets from Open Data DC: Crime Incidents in 2025 from the Metropolitan Police Department (MPD), ACS 5-Year Economic Characteristics by census tract (Table DP03), and the 2020 census tract boundaries. Each incident was assigned to a tract with a spatial join and grouped into violent crime (homicide, robbery, assault with a dangerous weapon, sex abuse) and property crime (burglary, motor vehicle theft, theft from auto, other theft). The ACS data was merged on GEOID.

1. **Counts became rates.** In the first PCA, all crime counts loaded on one component, which mainly measured how large or busy a tract is. We now divide by the population aged 16 and over (DP03_0001E) and express crime as incidents per 1,000 residents.
2. **Time of day was added.** For each tract we computed the share of its crime reported in each MPD shift: day, evening and midnight.
3. **Employment was added**, as employed residents per 1,000 residents aged 16 and over (DP03_0004E / DP03_0001E).
4. **Four tracts were excluded.** They reported a mean household income of 0, which we treat as missing rather than as zero income. The final dataset has **202 of 206 tracts**.

**Table 1. The eight variables used for PCA, clustering and classification (202 tracts)**

| Variable | Definition | Mean |
|---|---|--:|
| violent_rate | Violent crimes per 1,000 residents 16+ | 4.53 |
| property_rate | Property crimes per 1,000 residents 16+ | 38.62 |
| mean_income | Mean household income ($) | 163,471 | 
| employment_rate | Employed per 1,000 residents 16+ | 665.56 | 
| povertylvl | Poverty rate (%) | 14.28 | 
| midnight_share | Share of crime in midnight shift | 0.17 | 
| evening_share | Share of crime in evening shift | 0.41 |
| day_share | Share of crime in day shift | 0.43 |

### 2.2 PCA results

All eight variables were standardized to mean 0 and standard deviation 1, because their units range from shares between 0 and 1 to incomes in the hundreds of thousands. Three components have eigenvalues above 1. Together they explain **75.1% of the variation** (PC1 38.9%, PC2 20.9%, PC3 15.3%). 

<img width="718" height="527" alt="image" src="https://github.com/user-attachments/assets/b70de694-aec8-46d3-a9d3-0b3175bcc604" />

- Mean income and employment point the same way, and poverty points the opposite way.
- Violent crime and the midnight share point toward poverty.
- Property crime and the evening share point upward, mostly separate from income. The day share points the opposite way.

So violent crime follows economic hardship and happens later at night, while property crime follows a different pattern that income does not explain.

## 3. Clustering Methodology and Evaluation

### 3.1 Inputs, algorithm and parameters

**Inputs:** We clustered on the eight standardized original variables rather than on the principal components. With only eight variables, clustering on the originals keeps each cluster easy to describe in plain terms (for example, "high poverty, low employment"), which matters for a non-technical audience. 

PCA guided the interpretation: it showed which variables move together before we grouped the tracts. Standardizing first was essential, because K-means uses distances and would otherwise be driven by income alone.

### 3.2 Choosing the number of clusters

We compared two criteria:

- **Silhouette score** for k = 2 to 13. It measures how close each tract is to its own cluster compared with the nearest other cluster, from −1 to 1. k = 2 scored highest (0.27), k = 3 scored 0.21 and k = 4 about 0.15.
- **Elbow plot** of within-cluster distortion for k = 2 to 20. It suggested k = 8.

We chose **k = 4** because two clusters only split the rich tracts from the poor ones, which PCA already showed. Eight clusters are too many to describe and interpret. Four clusters are fairly balanced in size, each has a clear profile, and four is the smallest number that separates the lower-crime tracts by time of day, one of our main findings. The cost is a lower silhouette score, which we discuss as a limitation.

### 3.3 Evaluation and cluster sizes

A silhouette score of 0.15 means the clusters are real but overlap so many tracts sit between two groups. That fits the data, since neighborhoods change gradually rather than at sharp borders. We therefore read the clusters as tendencies. 

**Table 2. Number and share of tracts in each cluster**

| Cluster | Name | Tracts | Share |
|---|---|--:|--:|
| 1 | Wealthy, Quiet Daytime Areas | 53 | 26.2% |
| 2 | Average, Mixed Neighborhoods | 61 | 30.2% |
| 3 | Busy Evening Property-Crime Areas | 43 | 21.3% |
| 4 | High Poverty, Low Employment, Late-Night Violence | 45 | 22.3% |
| | **Total** | **202** | **100%** |

<img width="780" height="619" alt="image" src="https://github.com/user-attachments/assets/df2c4395-8590-4653-a2fd-7578ab7a7906" />

## 4. Cluster Profiles and Interpretation

### Cluster 4: High Poverty, Low Employment, Late-Night Violence (45 tracts, 22%)

Cluster 4 has the highest poverty (+1.38), the lowest employment (−1.28), and the lowest income. It has the highest violent crime rate (+1.01) and the largest midnight share (+0.78).

Here we see that the poorest area where the fewest people work, have the most violence, mostly late at night. It is the only cluster where hardship and violence coincide. Its property crime rate is close to average (−0.11), so its crime problem is violence, not theft. Most of these tracts lie east of the Anacostia River (Wards 7 and 8).

### Cluster 3: Busy Evening Property-Crime Areas (43 tracts, 21%)

Cluster 3 has the highest property crime rate (+1.01) and the highest evening share (+0.89), with the lowest day share (−0.68).

These are not poor areas as income is slightly above average (+0.20), poverty below average (−0.31) and employment the highest of all clusters (+0.61). Violent crime is also above average (+0.39). The cluster runs through central DC and busy corridors. One possible explanation is that these are commercial areas with shops, restaurants and nightlife, where many visitors offer targets in the evening. However, this is only a speculation and our data cannot confirm this.

### Cluster 1: Wealthy, Quiet Daytime Areas (53 tracts, 26%)

Cluster 1 has the highest income (+1.01), low poverty (−0.72) and the lowest violent crime (−0.83). Almost no crime happens at midnight (−1.10), and the largest share happens during the day (+0.93).

It has the lowest crime overall and a daytime crime pattern. A possible explanation is that homes are empty while residents are at work hence the high share of day crimes.

### Cluster 2: Average, Mixed Neighborhoods (61 tracts, 30%)

Cluster 2 is close to average on almost every variable. Its clearest traits are a lower evening share (−0.49) and a higher midnight share (+0.46). Violent and property crime are slightly below average.

It is the largest group and has no strong pattern. It is spread across the city and acts partly as a middle group for tracts that do not fit the other three profiles.

### Unexpected and interesting patterns

- **Property crime does not follow poverty.** It peaks in Cluster 3, where income is above average and employment is the highest, not in the poorest cluster.
- **The richest areas are not crime-free but their crime just happens at a different time.** Cluster 1 has the lowest midnight share and the highest day share.
- **Each type of area has its own crime clock:** daytime in Cluster 1, evening in Cluster 3, and midnight in Cluster 4 (and to a lesser degree Cluster 2).

## 5. Classification Methodology and Performance

### 5.1 Model choice and setup

We used a **Random Forest** classifier.

- **Target:** the K-means cluster label (1 to 4).
- **Inputs:** the eight standardized variables in Table 1. No cluster labels, tract identifiers or variables derived from cluster membership were used.
- **Split:** 80% training (161 tracts) and 20% test (41 tracts) with `random_state = 42`.
- **Settings:** 100 trees (`n_estimators = 100`), `random_state = 42`, other parameters at defaults.

### 5.2 Performance

The model classified **36 of 41 test tracts correctly (88% accuracy)**, with macro-average precision 0.91, recall 0.87 and F1-score 0.87. Training precision was 1.00, so the model fits the training data perfectly.

**Table 2. Confusion matrix on the test set (rows = actual, columns = predicted; correct predictions in bold)**

| Actual \ Predicted | 1 | 2 | 3 | 4 |
|---|--:|--:|--:|--:|
| 1 · Wealthy daytime | **11** | 0 | 0 | 0 |
| 2 · Average, mixed | 0 | **11** | 0 | 1 |
| 3 · Evening property | 0 | 4 | **5** | 0 |
| 4 · Late-night violence | 0 | 0 | 0 | **9** |

Clusters 1 and 4, the two extremes, were classified almost perfectly. Four of the five errors were Cluster 3 tracts predicted as Cluster 2, and one Cluster 2 tract was predicted as Cluster 4. This can be connected to the cluster interpretation earlier, since Cluster 2 had no specific pattern the two clusters could have similarities that led to the incorrect predictions. This overlap is also shown by the silhouette score: some busy tracts are only moderately busy and sit near the average profile.

High accuracy here is expected, because the model uses the same variables that produced the clusters. We therefore treat it as a check that the clusters are separable.

## 6. SHAP Analysis and Interpretation

We applied SHAP to the trained Random Forest, explaining the 41 test tracts.

<img width="784" height="433" alt="image" src="https://github.com/user-attachments/assets/0141302f-4bf5-4fbc-9bd2-118741003b17" />

### 6.A Global feature importance

Ranked by mean absolute SHAP value across all clusters, **midnight share and mean income are the most influential variables overall**, followed by employment rate and violent crime rate, then poverty, property crime, evening share and day share. The last few matter less overall, but some of them matter strongly for one cluster.

### 6.B Cluster-specific feature importance

The per-cluster SHAP summary plots show how each variable pushes a tract toward (positive SHAP) or away from (negative SHAP) each cluster.

- **Cluster 1 (Wealthy daytime).** A **low midnight share** is the strongest signal. High mean income, a low violent crime rate, a high day share and low poverty also push tracts into this cluster.
- **Cluster 2 (Average, mixed).** A **higher midnight share** pushes toward it and a low midnight share pushes away. Very high income pushes away, while low-to-moderate income and fairly high employment push toward it. High violent or property crime and a high evening share push away. The cluster is defined mostly by *not* having any extreme value.
- **Cluster 3 (Evening property).** A **high property crime rate** is by far the strongest signal, followed by a high evening share and a low day share. Higher employment and above-average violent crime also push toward this cluster.
- **Cluster 4 (Late-night violence).** **Low employment** is the strongest signal, followed by high poverty, high violent crime and low income. A high midnight share pushes toward it only a little.

So the clusters depend on different sets of variables: income and timing for Cluster 1, property crime and the evening for Cluster 3, and employment and poverty for Cluster 4.

### 6.C Comparison with the cluster profiles

The SHAP results agree with the clusters profiles in Section 4. The variables with the most extreme cluster means (Cluster 4's poverty and employment, Cluster 3's property crime and evening share, Cluster 1's income and midnight share) are also the variables the model relies on most for those clusters.

Three patterns were not obvious from the profiles alone:

- For Cluster 4, **employment matters more than violent crime or even poverty**. The profile shows all three are extreme, but the model separates this cluster mainly by low employment.
- Midnight share is the most important variable overall mainly because of its **absence** in Cluster 1, rather than its presence in Cluster 4, where it ranks only fifth.
- Cluster 2, which looks featureless in the profile table, is recognized by a specific combination: moderate income, decent employment and relatively more midnight than evening crime.

**Variables that matter for one cluster but not others.** Property crime is decisive for Cluster 3 but plays a small role elsewhere. Employment is the top signal for Cluster 4 but nearly irrelevant for Cluster 1. Day share matters for Clusters 1 and 3 and hardly at all for Cluster 4.

SHAP explains the predictions of our model. It shows which variables the model uses to tell the clusters apart, not what causes crime in any neighborhood.

## 7. Key Findings and Practical Implications

### 7.1 Key findings

1. **Poverty, low employment and late-night violence go together.** The most disadvantaged cluster has the highest violent crime rate, the lowest employment and the largest share of crime at midnight. SHAP identifies low employment as this cluster's strongest signal.
2. **Property crime peaks in busy working areas, not in the poorest ones.** Theft is highest in Cluster 3, where income is slightly above average and employment is the highest.
3. **Each type of area has its own crime clock.** Crime in wealthy areas happens mostly by day, in busy areas in the evening and in the poorest areas at midnight. Midnight share is the most important variable in the SHAP analysis.

These findings agree with outside evidence. DC's Building Blocks gun violence program found that 151 blocks, 2% of the city's blocks, accounted for 41% of violent offenses involving gunshots (Executive Office of the Mayor, 2021). Our Cluster 4 shows the same result of presence of violence in the high-poverty tracts. 

Routine activity theory, which explains crime as the meeting of an offender and a target with no one watching (Cohen & Felson, 1979), fits findings 2 and 3: busy areas offer more targets, and timing follows when homes are empty or crowds gather.

### 7.3 Practical implications

**DC Metropolitan Police Department:** The clusters give each tract a profile of crime type and time, not just a crime count. The MPD could compare their district's tracts by cluster and schedule accordingly: violence-focused coverage at midnight in Cluster 4 tracts, theft-focused presence in the evening in Cluster 3 corridors. Tracts that the classifier finds hard to place are candidates for further review.

**DOES and ONSE:** Cluster 4 is where low employment, high poverty and violent crime overlap, and SHAP shows employment is its strongest marker. This supports combining job programs and violence-prevention outreach in the Cluster 4 tracts rather than running them separately. Comparing these tracts with where programs already operate would show gaps in coverage.

**Nonprofits:** The cluster labels let a nonprofit find tracts with the same profile as one where a program already works, and use the tract-level statistics in Tables 3 and 4 as evidence of need in grant applications.

**Small business owners:** A tract's cluster tells an owner what kind of incident is most common and when. In Cluster 3, evening theft is the main risk, so security spending would focus on theft prevention during evening hours rather than on overall crime counts.

## 8. Limitations

- **Data:** One year of reported crime only, so unreported crime is missing. ACS values are five-year estimates with sampling error and cover a different period than the 2025 crime data. Four tracts were excluded for missing income.
- **Clustering:** The silhouette score of 0.15 shows overlapping clusters, and the choice of k = 4 was partly a judgment about interpretability. 
- **Classification:** The classifier uses the same variables that created the clusters, so its accuracy is partly circular. The test set has only 41 tracts, so accuracy could change by several points with a different split. Perfect training precision indicates some overfitting.
- **Interpretation:** SHAP explains the model's predictions, not causes. It was computed on 41 test tracts, so the per-cluster results rest on 9 to 12 tracts each.

## 9. Future Improvements

Our research explores the patterns between crime incidents and the socioeconomic status of DC neighborhoods. Each cluster we obtained has its own distinct pattern that demonstrates the observed relationship between the variables; however, the relationship between only two datasets isn't sufficient to explain other variables that lead to such results, such as offenders' motivations and environmental factors like public resources. Additional datasets on security cameras in DC neighborhoods, care and support communities (such as shelters), and addiction or other mental health issues could have added more insight into the crime patterns in DC, giving more details on each neighborhood's circumstances. We also could have considered the density of each neighborhood during feature selection so that we would have had more context on urban conditions. A possible analytical approach is deriving density by merging population data from the ACS dataset on census tracts with land size data from another dataset.

## References

- Cohen, L. E., & Felson, M. (1979). Social change and crime rate trends: A routine activity approach. *American Sociological Review, 44*(4), 588–608. https://doi.org/10.2307/2094589
- DC GIS. (2020). *Census Tracts in 2020* [Data set]. Open Data DC. https://opendata.dc.gov/datasets/DCGIS::census-tracts-in-2020
- DC Office of Planning. *ACS 5-Year Economic Characteristics DC Census Tract* (Table DP03) [Data set]. Open Data DC. https://opendata.dc.gov/datasets/DCGIS::acs-5-year-economic-characteristics-dc-census-tract
- Executive Office of the Mayor. (2021). *Mayor Bowser launches first-of-its-kind Gun Violence Prevention Emergency Operations Center* [Press release]. https://mayor.dc.gov/release/mayor-bowser-launches-first-its-kind-gun-violence-prevention-emergency-operations-center
- Metropolitan Police Department. (2025). *Crime Incidents in 2025* [Data set]. Open Data DC. https://opendata.dc.gov/datasets/DCGIS::crime-incidents-in-2025
