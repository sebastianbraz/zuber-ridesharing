# Zuber Ride-Sharing — Chicago Market Entry Analysis

Exploratory data analysis and hypothesis testing to help Zuber, a new ride-sharing company, understand the Chicago taxi market, passenger preferences, and the effect of weather on trip duration ahead of its market launch.

## Business Problem

Zuber is entering the competitive Chicago ride-sharing market and needs to understand the existing taxi landscape before launch: which companies dominate the market, which neighborhoods generate the most drop-offs, and whether external factors like weather meaningfully affect trip times. These insights inform pricing, driver allocation, and route planning strategy.

## Dataset

Data pulled and combined from a taxi trip database plus external weather records:

| Source | Contents |
|---|---|
| Taxi company trips | Company name, number of trips (Nov 15–16, 2017) |
| Neighborhood drop-offs | Destination neighborhood, average number of trips per day (November 2017) |
| Loop → O'Hare trips | Pickup datetime, weather conditions ("Good"/"Bad"), trip duration in seconds |

## Techniques Applied

- **Data cleaning**: parsing datetime fields, standardizing company and neighborhood names, checking for duplicates and outliers
- **Exploratory Data Analysis (EDA)**: identifying the top taxi companies by trip volume and the top 10 neighborhoods by average drop-offs, visualized with bar charts
- **Data visualization**: comparative charts of company market share and neighborhood popularity to surface patterns at a glance for non-technical stakeholders
- **Hypothesis testing** (t-test for independent samples, α = 0.05):
  - H₀: The average trip duration from the Loop to O'Hare Airport does not change on rainy Saturdays

## Key Results

- **Flash Cab** leads the Chicago taxi market with 19,558 trips in the analyzed period, far ahead of any competitor — highlighting where Zuber will face its strongest competition.
- The top destination neighborhoods by average daily drop-offs are the **Loop** (10,727), **River North** (9,524), and **Streeterville** (6,665), pointing to the highest-demand zones for driver positioning at launch.
- The hypothesis test **rejected the null hypothesis** (t = 7.186, p < 0.0001): average trip duration from the Loop to O'Hare is **significantly longer on rainy Saturdays** than on clear ones, confirming that weather has a measurable operational impact.
- **Recommendation**: build weather-adjusted ETAs and dynamic pricing logic into the app, and prioritize driver density in the Loop, River North, and Streeterville during peak and bad-weather conditions.

## Repository Structure

```
zuber-ridesharing/
├── README.md
├── Notebooks/
│   └── zuber_analysis.ipynb
├── data/
│   ├── project_sql_result_01.csv
│   ├── project_sql_result_04.csv
│   └── project_sql_result_07.csv
└── requirements.txt
```

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/zuber-ridesharing.git
   cd zuber-ridesharing
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook Notebooks/zuber_analysis.ipynb
   ```
4. Run all cells in order. The notebook expects the CSV files to be present in the `data/` folder.

## Tools & Libraries

`Python` · `pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `SciPy` (statistical testing)

## Author

Sebastian Brazile — Data Analyst
[LinkedIn](https://www.linkedin.com/in/sebastianbrazile/) · [GitHub](https://github.com/sebastianbraz) · [sebastianbrazile@gmail.com](mailto:sebastianbrazile@gmail.com)
