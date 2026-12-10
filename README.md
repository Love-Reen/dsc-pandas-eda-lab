# Exploratory Data Analysis: Ames, Iowa Housing Prices

![Price by condition](images/price_by_condition.png)

An exploratory analysis of **1,460 home sales in Ames, Iowa (2006–2010)**, 80 features per home, looking at what goes with higher sale prices.

## Key findings

| Question | Finding |
|---|---|
| What does a typical home sell for? | Median **\$163,000**. Prices are right-skewed (mean \$180,921, max \$755,000) |
| Size | Most homes have 5–8 rooms above grade (mean 6.5) |
| Does condition matter? | Below-average condition → lower prices (median \$108k). **But average-condition homes (median \$185k) outsell above-average ones (\$144.5k)**, because "average" homes are mostly new builds (median year 1998), while high-condition homes are well-kept older houses (median 1957) |
| Strongest price driver | **Overall quality (r = 0.79)**. Median price climbs from ~\$50k (quality 1) to ~\$432k (quality 10) |
| Most negative correlate | Number of kitchens (r = −0.14, weak). Two-kitchen homes are almost all duplexes or two-family conversions, which sell for less |
| Engineered feature: age at sale | r = −0.52. Homes ≤ 5 years old: median ~\$226k; homes over 50 years old: ~\$127k. The decline flattens after a few decades |

**Takeaway:** quality and age explain price far better than the condition rating. Condition is confounded with age and should be treated as categorical.

![Quality and kitchens](images/correlations_boxplots.png)

## Data
`data/ames.csv` contains the Ames Housing dataset (De Cock, 2011), and `data/data_description.txt` documents every field.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook index.ipynb
```

*Originally a Flatiron School / Moringa School cumulative lab, completed with written interpretations.*
