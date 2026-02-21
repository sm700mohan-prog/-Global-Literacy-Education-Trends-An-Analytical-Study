# Project: Global Literacy and GDP Analysis

## Overview
This project explores the intricate relationships between global literacy rates, economic development (GDP per capita), and average years of schooling. It involves data collection, cleaning, exploratory data analysis (EDA), and the development of an interactive Streamlit dashboard.

## Data Sources
Data was sourced from Our World in Data, covering various aspects of literacy, population, GDP per capita, and schooling. The datasets include:
- Adult literacy rates (population 15+ years)
- Youth literacy rates (population 15-24 years, male and female)
- Literate and illiterate world population
- GDP per capita
- Literacy rates vs. average years of schooling

## Data Preprocessing and Cleaning
The data preprocessing steps involved:
1.  **Merging DataFrames:** All individual datasets were merged into a single comprehensive DataFrame (`df_merged`) using `outer` merges on 'entity', 'code', and 'year'.
2.  **Renaming Columns:** Columns were renamed for consistency and clarity.
3.  **Handling Missing Values:**
    -   A consolidated `region` column was created from multiple `owid_region` variants, filling remaining NaNs with 'Unknown'.
    -   `code` column NaNs were filled using forward-fill (`ffill`) and backward-fill (`bfill`) within each `country` group, then any remaining NaNs were filled with 'UNK'.
    -   Numerical column NaNs were filled using `ffill` and `bfill` within each `country` group, followed by filling any global remaining NaNs with the column's median.
4.  **Removing Duplicates:** Duplicate rows were checked and removed (though none were found in the final merged data).
5.  **Standardizing Country Names:** Country names were converted to uppercase and whitespace stripped. Non-country entities (e.g., continents, economic groupings, territories) were filtered out to focus on sovereign states.
6.  **Filtering Data by Year:** The dataset was filtered to include only years between 1990 and 2023 (inclusive) to focus on more recent and relevant data.

## Exploratory Data Analysis (EDA)
Detailed EDA was conducted to understand the data's structure, distributions, and relationships:
1.  **Univariate Analysis:** Histograms and box plots were generated for key numerical variables (`adult_literacy_rate`, `gdp_per_capita`, `mf_youth_and_adults__15_64_years__average_years_of_education`) to examine their distributions and identify outliers. A bar chart visualized the distribution of data points across different `regions`.
2.  **Bivariate Analysis:** Scatter plots were created to explore relationships between `gdp_per_capita` and various literacy metrics (`adult_literacy_rate`, `literacy_rate_population`, `literacy_rate_schooling`).
3.  **Correlation Analysis:** A heatmap of the correlation matrix for all numerical features identified strong positive and negative linear relationships between variables.
4.  **Time-Series Trends:** Line plots illustrated the evolution of `adult_literacy_rate` and `gdp_per_capita` over time for selected countries (e.g., India, China, USA, Germany) to observe trends.
5.  **Regional Disparities:** Box plots visualized the differences in `adult_literacy_rate` and `gdp_per_capita` across various regions, highlighting inequalities.

## SQLite Database Integration
To facilitate interactive querying, the processed data was stored in an SQLite database (`literacy_gdp.db`). Three tables were created:
-   `literacy_rates_table`: Contains country, year, and various literacy rates.
-   `illiteracy_population_table`: Stores country, year, and illiteracy/literacy rates for the population.
-   `gdp_schooling_table`: Includes country, year, GDP per capita, and average years of schooling.

Data from the cleaned pandas DataFrames was inserted into these respective tables.

## Streamlit Dashboard
An interactive Streamlit web application (`app.py`) was developed to present the data and insights. The dashboard features:
-   **Overview Page:** A general introduction to the dashboard.
-   **Exploratory Data Analysis & Visualizations Page:** Displays the key plots and analyses from the EDA phase, allowing users to visually grasp the data characteristics and relationships.
-   **Interactive SQL Queries Page:** Provides a selection of predefined SQL queries that users can execute against the SQLite database to retrieve specific data points and insights. This allows for dynamic exploration without needing to write SQL manually.

The dashboard is designed to be user-friendly, offering an accessible way to explore global literacy and economic data.

## How to Run the Project (Local)
1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-name>
    ```
2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
    (Note: `requirements.txt` should contain `pandas`, `matplotlib`, `seaborn`, `streamlit`, `requests`, `pyarrow`).
3.  **Run the Streamlit app:**
    ```bash
    streamlit run app.py
    ```
    This will open the dashboard in your web browser.

## Deployment (Cloudflare Tunnel)
The project includes functionality to deploy the Streamlit app via a Cloudflare Tunnel, making it publicly accessible for sharing and demonstration purposes.

## Major Insights & Further Investigations
(This section would typically be filled after a thorough analysis of the EDA findings and SQL query results. Example insights might include:)
-   Strong positive correlation between GDP per capita and adult literacy rates.
-   Significant regional disparities in both literacy and GDP, with certain regions consistently showing lower rates.
-   General upward trend in literacy rates globally over the last few decades.
-   Identification of countries that buck trends (e.g., high schooling years but low literacy, or high GDP with relatively lower schooling).
-   Further investigation could involve more sophisticated statistical modeling to understand causal relationships, predicting future literacy trends, or analyzing the impact of specific policies.

