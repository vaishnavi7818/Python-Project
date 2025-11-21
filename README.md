# Used Car Market Analysis & Price Driver Identification

## Project Overview
This project involves a comprehensive Exploratory Data Analysis (EDA) of a large dataset of used car listings (over 550,000 records). The objective was to clean the raw data, identify key statistical properties, and extract actionable business insights into the primary determinants of a used car's selling price and market demand.

## Technologies Used
- **Python**
- **Pandas** & **NumPy** (Data Manipulation)
- **Matplotlib** & **Seaborn** (Data Visualization)

## Key Findings & Business Insights
The analysis revealed several core insights critical for market strategy:

1.  **Price Determinants:** The selling price is most heavily influenced by **car age** and **odometer reading** (mileage). This relationship is validated by the near-perfect correlation (0.98) between the `sellingprice` and the wholesale estimate (`mmr`).
2.  **Top Markets:** Sales volume is concentrated in a few key regions. **Florida, California, and Pennsylvania** are the top three states for used car sales in this dataset.
3.  **Color's Minimal Role:** After removing extreme high-priced outliers, car **exterior color does not materially affect the median selling price**, suggesting it is not a primary factor for the average buyer.

## Methodology Highlights
* **Data Cleaning:** Used **median imputation** for highly skewed numerical features (`sellingprice`, `odometer`) and categorical imputation (e.g., filling null `transmission` values with 'Unknown').
* **Visualizations:** Created a **Correlation Heatmap** to show feature relationships and used **Box Plots** to analyze price distribution by color.
