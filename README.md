# Airbnb Listing Analysis — Paris

## Project Overview

An exploratory data analysis project examining Airbnb listings in Paris using Python. The project investigates neighbourhood pricing, accommodation capacity and listing distribution across host registration years.

## Project Objectives

- Identify the most and least expensive neighbourhoods in Paris.
- Analyze the relationship between accommodation capacity and nightly prices.
- Examine listing counts and pricing patterns across host registration years.
- Explore patterns around the 2015 regulatory milestone.
- Translate analytical findings into business insights.

## Tools and Technologies

- Python
- Pandas — Data manipulation and aggregation
- NumPy — Numerical operations
- Matplotlib — Data visualization
- Seaborn — Visualization styling
- Jupyter Notebook — Interactive data analysis
- Git and GitHub — Version control

## Dataset

- Source: [Maven Analytics Data Playground](https://mavenanalytics.io/data-playground)
- Dataset: Airbnb Listings & Reviews
- Geographic scope: Paris, France
- Records analyzed: 64,690 listings

Dataset download and setup instructions are available in [data/README.md](data/README.md).

## Analytical Workflow

1. Data loading
2. Data preparation and filtering
3. Data quality assessment
4. Exploratory data analysis
5. Data visualization
6. Business insights and interpretation

## Key Findings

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

## Data Visualizations

### 1. Average Nightly Price by Neighbourhood

![Neighbourhood Pricing](visualizations/neighbourhood_prices.png)

### 2. Average Nightly Price by Accommodation Capacity

![Accommodation Pricing](visualizations/accommodation_prices.png)

### 3. Listing Count by Host Registration Year

![Listing Count](visualizations/listing_count_by_year.png)

### 4. Average Nightly Price by Host Registration Year

![Average Nightly Price](visualizations/average_price_by_year.png)

### 5. Combined Listing Count and Pricing Analysis

![Combined Analysis](visualizations/listing_count_and_price.png)

## Business Insights

- Neighbourhood-level pricing can help hosts establish initial pricing benchmarks.
- Budget-conscious travellers can identify more affordable neighbourhoods.
- Accommodation capacity is an important consideration in property pricing.
- Host registration cohort analysis can help identify listing distribution and pricing patterns.

## Analytical Limitations

- Missing dates and potentially invalid zero-price and zero-capacity records were identified.
- Extreme prices may influence average price calculations.
- Accommodation capacity analysis is limited to Elysee.
- Sample sizes across accommodation capacity groups were not evaluated.
- Listing counts do not represent unique host counts.
- Prices grouped by host registration year do not represent historical price changes.
- The analysis does not establish the causal impact of the 2015 regulations.
- Listed prices do not represent actual booking revenue or profitability.
- Dataset completeness for the final year has not been verified.

## Project Structure

```text
AirbnbListingAnalysis/
├── Airbnb_Analysis.ipynb
├── data/
│   └── README.md
├── visualizations/
│   ├── neighbourhood_prices.png
│   ├── accommodation_prices.png
│   ├── listing_count_by_year.png
│   ├── average_price_by_year.png
│   └── listing_count_and_price.png
├── requirements.txt
├── .gitignore
└── README.md
```

Raw dataset files are excluded from the repository due to their large file sizes.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/karishmakarnwal/airbnb-listing-analysis.git
cd airbnb-listing-analysis
```

### 2. Install the required dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the dataset

Follow the instructions in [data/README.md](data/README.md) and place `Listings.csv` inside the `data/` directory.

### 4. Launch JupyterLab

If JupyterLab is not already installed, run:

```bash
pip install jupyterlab
```

Launch JupyterLab:

```bash
jupyter lab
```

### 5. Run the analysis

- Open `Airbnb_Analysis.ipynb`.
- Restart the kernel.
- Run all cells.

## Future Enhancements

- Analyze additional pricing factors, including property type and amenities.
- Evaluate booking demand and occupancy rates.
- Compare pricing patterns across multiple cities.
- Investigate historical pricing and regulatory impacts using additional datasets.

## Acknowledgements

This project is based on a Maven Analytics guided project, with additional analytical documentation, data quality assessment, visualization improvements and business interpretation.

## Author

**Karishma Karnwal Mishra**

Senior .NET Engineer | 12+ Years of Professional Experience | Expanding into Data Analytics & Data Engineering

- [GitHub Profile](https://github.com/karishmakarnwal)
- [Data Analytics Portfolio](https://github.com/karishmakarnwal/data-analytics-portfolio)
