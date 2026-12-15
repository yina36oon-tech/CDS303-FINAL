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

