\# Airbnb Listing Analysis — Paris



\## Project Overview



An exploratory data analysis project examining Airbnb listings in Paris using Python. The project investigates neighbourhood pricing, accommodation capacity and listing distribution across host registration years.



\## Project Objectives



\- Identify the most and least expensive neighbourhoods in Paris.

\- Analyze the relationship between accommodation capacity and nightly prices.

\- Examine listing counts and pricing patterns across host registration years.

\- Explore patterns around the 2015 regulatory milestone.

\- Translate analytical findings into business insights.



\## Tools and Technologies



\- Python

\- Pandas — Data manipulation and aggregation

\- NumPy — Numerical operations

\- Matplotlib — Data visualization

\- Seaborn — Visualization styling

\- Jupyter Notebook — Interactive data analysis

\- Git and GitHub — Version control



\## Dataset



\- Source: \[Maven Analytics Data Playground](https://mavenanalytics.io/data-playground)

\- Dataset: Airbnb Listings \& Reviews

\- Geographic scope: Paris, France

\- Records analyzed: 64,690 listings



Dataset download and setup instructions are available in \[data/README.md](data/README.md).



\## Analytical Workflow



1\. Data loading

2\. Data preparation and filtering

3\. Data quality assessment

4\. Exploratory data analysis

5\. Data visualization

6\. Business insights and interpretation



\## Key Findings



| Metric | Result |

|---|---|

| Most expensive neighbourhood | Elysee |

| Highest neighbourhood average price | €210.54 |

| Least expensive neighbourhood | Menilmontant |

| Lowest neighbourhood average price | €74.94 |

| Price difference | €135.59 |

| Highest-priced guest capacity in Elysee | 14 guests |

| Average nightly price for 14 guests | €971.00 |

| Peak host registration cohort by listing count | 2016 |



\## Data Visualizations



\### 1. Average Nightly Price by Neighbourhood



!\[Neighbourhood Pricing](visualizations/neighbourhood\_prices.png)



\### 2. Average Nightly Price by Accommodation Capacity



!\[Accommodation Pricing](visualizations/accommodation\_prices.png)



\### 3. Listing Count by Host Registration Year



!\[Listing Count](visualizations/listing\_count\_by\_year.png)



\### 4. Average Nightly Price by Host Registration Year



!\[Average Nightly Price](visualizations/average\_price\_by\_year.png)



\### 5. Combined Listing Count and Pricing Analysis



!\[Combined Analysis](visualizations/listing\_count\_and\_price.png)



\## Business Insights



\- Neighbourhood-level pricing can help hosts establish initial pricing benchmarks.

\- Budget-conscious travellers can identify more affordable neighbourhoods.

\- Accommodation capacity is an important consideration in property pricing.

\- Host registration cohort analysis can help identify listing distribution and pricing patterns.



\## Analytical Limitations



\- Missing dates and potentially invalid zero-price and zero-capacity records were identified.

\- Extreme prices may influence average price calculations.

\- Listing counts do not represent unique host counts.

\- Prices grouped by host registration year do not represent historical price changes.

\- The analysis does not establish the causal impact of the 2015 regulations.

\- Listed prices do not represent actual booking revenue or profitability.



\## Project Structure



```text

AirbnbListingAnalysis

