# Multi-Asset Financial Market Intelligence & Risk Analytics System

**A Five-Year Financial Market Data Analytics, Performance Monitoring and Risk Assessment Project**

**Author:** Aminu Abdulrasheed  
**Project Category:** Financial Analytics | Business Intelligence | Market Risk Analytics  
**Historical Period:** December 2021 – November 2026  
**Assets:** Apple (AAPL), Microsoft (MSFT), Amazon (AMZN), Alphabet (GOOGL)  
**Data Frequency:** Daily  
**Project Status:** Python data collection, preparation and preliminary EDA completed; SQL Server, Excel and Power BI development planned/in progress.

---

# 1. Executive Summary

The Multi-Asset Financial Market Intelligence & Risk Analytics System is a financial data analytics project developed to investigate historical stock market performance, trading activity, investment risk and relationships between multiple financial assets.

The project examines five years of daily historical market data from four major publicly traded technology companies: Apple, Microsoft, Amazon and Alphabet.

Using Python, Pandas, NumPy and Matplotlib, the project transforms raw historical market data into a structured analytical dataset and applies financial analysis techniques to identify price movements, measure returns, compare trading activity, assess historical risk and investigate relationships between assets.

The analytical framework is designed to support financial market monitoring, investment performance evaluation, risk assessment and portfolio intelligence.

The project also establishes a foundation for integrating financial datasets into SQL Server and developing an interactive Power BI dashboard for financial reporting and decision support.

### Key Dataset Statistics

| Metric | Result |
|---|---:|
| Companies analysed | 4 |
| Historical trading observations per company | 1,254 |
| Total observations | 5,016 |
| Original market fields per company | 5 |
| Unified dataset columns | 7 |
| Missing values in original dataset | 0 |
| Duplicate date-and-asset records | 0 |
| Historical frequency | Daily |

The analysis provides an initial view of how the selected stocks performed during the observation period, how their daily returns varied and how their trading volumes differed.

---

# 2. Business Problem

Financial markets generate substantial volumes of historical data every trading day. However, raw market data alone does not provide sufficient information for understanding investment performance, monitoring risk or comparing multiple assets.

Investors, financial analysts and portfolio managers need structured analytical information to answer questions such as:

- Which assets delivered stronger historical price appreciation?
- How did stock prices respond to periods of market uncertainty?
- Which assets exhibited greater daily price variability?
- How did trading activity change over time?
- Were there unusually high-volume trading sessions?
- How closely did the selected assets move together?
- What historical downside risks were associated with each asset?
- How can historical performance and risk information be presented through a business intelligence dashboard?

This project addresses these questions by building a structured financial market analytics workflow that converts historical stock market observations into measurable indicators and visual insights.

---

# 3. Project Objectives

The main objective is to develop a multi-asset financial intelligence solution that supports historical market analysis and risk monitoring.

Specific objectives include:

1. Collect five years of daily historical market data for four technology stocks.
2. Clean, validate and standardise the collected market data.
3. Calculate daily returns and cumulative price performance.
4. Compare relative stock performance using normalised price indices.
5. Examine daily return distributions and historical variability.
6. Analyse trading volume patterns and unusual trading activity.
7. Calculate financial risk indicators, including volatility, maximum drawdown, Value at Risk and Expected Shortfall.
8. Examine correlations between asset returns.
9. Integrate the analytical dataset into a relational database.
10. Develop an interactive Power BI dashboard for financial performance and risk reporting.
11. Document the analytical process and communicate findings through a reproducible portfolio project.

---

# 4. Assets Under Analysis

The project focuses on four large publicly traded US technology companies.

| Ticker | Company | Analytical Focus |
|---|---|---|
| AAPL | Apple Inc. | Consumer technology and stock performance |
| MSFT | Microsoft Corporation | Software, cloud and technology market performance |
| AMZN | Amazon.com, Inc. | E-commerce and cloud-related market performance |
| GOOGL | Alphabet Inc. | Digital advertising, internet services and technology |

The selected companies provide an opportunity to compare the historical performance and risk characteristics of different businesses within the technology sector.

**Important:** These four companies do not represent the entire stock market. Findings should therefore be interpreted within the context of this selected asset universe.

---

# 5. Data Collection

## 5.1 Data Source

Historical stock market data was collected using the Python `yfinance` library, which provides access to Yahoo Finance market data.

The collection process retrieved daily historical observations for the four selected ticker symbols.

## 5.2 Historical Period

- Requested start date: 30 November 2021
- Requested end date: 30 November 2026
- First available observation: 1 December 2021
- Last available observation: 30 November 2026

The first available observation was 1 December 2021 because the requested starting date was not present in the returned dataset.

## 5.3 Data Fields

The original dataset contained five market variables for each company:

| Field | Description |
|---|---|
| Open | Opening price for the trading session |
| High | Highest recorded price during the session |
| Low | Lowest recorded price during the session |
| Close | Adjusted closing price returned by the download configuration |
| Volume | Number of shares traded during the session |

The download used daily frequency and `auto_adjust=True`. Therefore, the returned OHLC price fields are adjusted for relevant corporate actions according to Yahoo Finance's adjustment methodology.

The volume field represents reported share volume; it should not be interpreted as monetary turnover.

## 5.4 Data Collection Configuration

The collection process used:

- Ticker symbols: AAPL, MSFT, AMZN and GOOGL
- Frequency: Daily
- Period: Five years
- Price adjustment: Automatic adjustment enabled
- Data format: Pandas DataFrame
- Export format: CSV

The original dataset was saved as:

`01_Data/raw_stock_market_data.csv`

---

# 6. Data Cleaning and Quality Assurance

Data quality is important in financial analytics because missing observations, duplicate records and invalid numerical values can distort calculations and conclusions.

The collected dataset was subjected to a series of validation checks.

## 6.1 Dataset Restructuring

The original downloaded dataset contained a multi-level column structure organised by ticker and price field.

The data was transformed into a unified tabular structure with one observation per trading date and asset.

The resulting dataset contains:

| Column | Data Type | Description |
|---|---|---|
| Date | DateTime | Trading date |
| Ticker | String | Stock identifier |
| Open | Numeric | Adjusted opening price |
| High | Numeric | Adjusted highest price |
| Low | Numeric | Adjusted lowest price |
| Close | Numeric | Adjusted closing price |
| Volume | Integer | Shares traded |

## 6.2 Data Quality Results

| Validation Test | Result |
|---|---|
| Missing values in original market data | 0 |
| Duplicate trading dates in original dataset | 0 |
| Duplicate rows in original dataset | 0 |
| Duplicate date-and-ticker records | 0 |
| Non-positive OHLC prices | 0 |
| Negative trading volume records | 0 |
| Date sequence correctly sorted | Yes |

## 6.3 Final Dataset

The final cleaned dataset contains:

- 5,016 observations.
- 1,254 observations for each company.
- Seven standardised columns.
- No missing values in the original market fields.
- No duplicate date-and-ticker records.

The cleaned dataset was saved as:

`01_Data/cleaned_stock_market_data.csv`

This structured format supports further analysis using Python, SQL Server, Excel and Power BI.

---

# 7. Exploratory Data Analysis

Exploratory Data Analysis was conducted to understand historical price behaviour, relative performance, daily return distributions and trading activity.

The analysis used Python, Pandas, NumPy and Matplotlib.

## 7.1 Historical Closing Price Analysis

**Business question:** How did the adjusted closing prices of the four companies change over the five-year period?

A time-series line chart was developed to compare the historical adjusted closing prices of AAPL, MSFT, AMZN and GOOGL.

### Observations

**Microsoft (MSFT)**

Microsoft maintained the highest nominal share price among the four assets in the observed chart. Its adjusted closing price experienced substantial fluctuations, including a significant decline around late 2022, followed by a recovery during subsequent years.

**Apple (AAPL)**

Apple demonstrated a broadly upward price trajectory, increasing from approximately $160 at the beginning of the observation period to around $360 near the end.

**Alphabet (GOOGL)**

Alphabet experienced a substantial decline around late 2022, followed by a strong recovery and appreciation during 2025 and 2026. The chart showed a peak near $400 before a subsequent pullback.

**Amazon (AMZN)**

Amazon experienced a pronounced decline around late 2022, with its adjusted closing price falling from approximately $170 to around $85 before recovering during the later observation period.

### Business Interpretation

The price chart demonstrates that the four technology stocks experienced different historical price trajectories.

However, nominal share prices alone cannot determine which stock delivered the strongest investment performance because companies have different starting price levels.

A normalised performance analysis is therefore required for a fairer comparison.

**Visualisation:** Historical Closing Prices of Four Technology Stocks.

---

## 7.2 Normalised Stock Performance Analysis

**Business question:** Which asset generated the strongest relative price appreciation over the observation period?

To compare the four companies on a common basis, each asset's initial adjusted closing price was converted into an index value of 100.

The calculation was:

Normalised Price Index = (Current Adjusted Closing Price / Initial Adjusted Closing Price) × 100

### Observations

**GOOGL**

Alphabet reached an approximate peak index value of 285 during mid-2026 before ending near 210.

This indicates a substantial period of appreciation, although the final value was below its observed peak.

**AAPL**

Apple showed consistent relative price appreciation and finished near an index value of 220.

**MSFT**

Microsoft recorded a more moderate relative performance compared with the strongest-performing assets in the normalised chart.

**AMZN**

Amazon experienced a pronounced early decline, with its normalised index falling to approximately 50 around late 2022, followed by a subsequent recovery.

### Comparative Interpretation

The initial visual comparison suggests that GOOGL and AAPL delivered stronger relative price appreciation than MSFT and AMZN over the observation period.

The normalised chart is more appropriate than the nominal price chart for comparing percentage price movements across assets.

### Important Validation Note

The visual estimates should be checked against the exact calculated ending index values before publishing definitive performance rankings. Total price return is calculated separately in the risk summary.

**Visualisation:** Normalised Stock Performance (Starting Value = 100).

---

## 7.3 Daily Stock Returns Distribution

**Business question:** Which stocks exhibited greater day-to-day price variability?

Daily percentage returns were calculated to measure changes in adjusted closing prices between consecutive trading sessions.

Daily Return (%) = ((Current Adjusted Close / Previous Adjusted Close) − 1) × 100

A box plot was developed to compare the distribution of daily returns across the four assets.

### Observations

**Amazon (AMZN)**

AMZN displayed the widest interquartile range in the initial box plot, suggesting greater variability in its daily returns.

**Alphabet (GOOGL)**

GOOGL displayed the second-widest return distribution among the four stocks.

**Microsoft (MSFT) and Apple (AAPL)**

MSFT and AAPL showed comparatively narrower daily return distributions.

The median daily returns for all four assets were positioned close to zero.

### Business Interpretation

The differences in daily return distributions indicate that the selected stocks did not experience identical levels of short-term price variability.

The wider distribution observed for AMZN suggests greater historical day-to-day fluctuations in the sample.

This provides an initial reason to investigate volatility and downside risk using more formal financial risk measures.

**Visualisation:** Daily Stock Returns Distribution.

---

## 7.4 Daily Trading Volume Analysis

**Business question:** How did trading activity differ among the four stocks?

Daily trading volume was examined to understand the number of shares traded during each trading session.

A time-series chart was created to compare daily trading volume across the four assets.

### Observations

**Apple (AAPL)**

AAPL recorded relatively high daily share volume, with several significant spikes during the observation period.

**Amazon (AMZN)**

AMZN also displayed comparatively high daily trading activity, including occasional substantial volume spikes.

**Microsoft (MSFT) and Alphabet (GOOGL)**

These stocks generally displayed lower absolute daily share volumes than AAPL and AMZN in the initial chart.

### Business Interpretation

Trading volume provides useful information about market participation and the level of share-trading activity.

Significant increases in volume may coincide with major market events, company announcements or changes in investor activity.

However, trading volume alone is not a complete measure of market liquidity.

A more comprehensive liquidity analysis would require bid–ask spreads, order-book depth, trade sizes and market impact information.

**Visualisation:** Daily Trading Volume Across Four Stocks.

---

## 7.5 Average Trading Volume Comparison

The project also calculates average, median and maximum daily trading volume for each asset.

This comparison provides a summary of typical and peak trading activity.

The following measures are used:

- Average daily volume: Arithmetic mean of daily share volume.
- Median daily volume: Middle value of daily share volume observations.
- Maximum daily volume: Highest recorded daily share volume.

These indicators help identify differences in absolute trading activity.

The final numerical comparison is stored in:

`01_Data/trading_volume_summary.csv`

---

## 7.6 Unusually High-Volume Activity Detection

**Business question:** Which trading sessions experienced unusually high volume?

The project uses the 95th percentile of each asset's historical trading volume to identify unusually high-volume observations.

For each ticker:

High-Volume Threshold = 95th Percentile of Historical Daily Volume

An observation is flagged when:

Daily Volume > Asset-Specific 95th Percentile Threshold

### Analytical Purpose

This method identifies trading sessions with volume substantially higher than the historical distribution for the same asset.

Using a separate threshold for each company avoids applying the same absolute share-volume threshold to stocks with different normal trading activity.

### Business Applications

- Monitoring unusual trading activity.
- Identifying periods for further market investigation.
- Supporting event-based market analysis.
- Prioritising observations for additional research.

### Interpretation Limitation

A high-volume flag does not automatically indicate manipulation, insider activity, abnormal returns or a trading opportunity.

It is a statistical screening indicator that requires further investigation.

The flagged observations are saved in:

`01_Data/high_volume_observations.csv`

---

# 8. Financial Performance and Risk Analytics

The next analytical stage evaluates historical performance and risk using quantitative financial indicators.

The following indicators form the project's risk-analysis framework.

## 8.1 Cumulative Price Return

Cumulative price return measures the percentage change between the first and last adjusted closing prices in the observation period.

Formula:

Cumulative Return (%) = ((Final Adjusted Close / Initial Adjusted Close) − 1) × 100

This measure provides a straightforward comparison of historical price appreciation.

It does not include dividends paid to investors.

## 8.2 Compound Annual Growth Rate (CAGR)

CAGR estimates the annualised compounded rate of price growth over the observation period.

Formula:

CAGR = (Final Value / Initial Value)^(252 / Number of Return Observations) − 1

The result is multiplied by 100 to express it as a percentage.

The use of approximately 252 trading days per year provides an annualised estimate based on daily trading observations.

CAGR helps compare historical growth rates across assets.

It does not imply that the same growth rate will continue in future years.

## 8.3 Annualised Historical Volatility

Volatility measures the variability of historical daily returns.

The project estimates annualised volatility using:

Annualised Volatility = Standard Deviation of Daily Returns × √252

The result is expressed as a percentage.

Higher historical volatility indicates greater variability in daily returns.

Volatility is not the same as the probability of loss, and it does not distinguish between positive and negative price movements.

## 8.4 Maximum Drawdown

Maximum drawdown measures the largest percentage decline from a previous historical price peak to a subsequent trough.

Formula:

Drawdown = (Current Price / Previous Running Peak) − 1

Maximum Drawdown = Minimum Historical Drawdown

This indicator provides information about the largest historical peak-to-trough decline observed in the selected period.

It is particularly useful for understanding downside exposure and historical capital-loss severity.

## 8.5 Value at Risk (VaR)

The project estimates historical daily Value at Risk at the 95% confidence level using the fifth percentile of daily returns.

Historical VaR (95%) = −Fifth Percentile of Daily Returns

The output is presented as a positive percentage loss threshold.

For example, a hypothetical daily VaR of 2% would indicate that approximately 5% of historical daily returns were worse than a loss of 2%, subject to the historical sample and methodology.

This is an illustration of interpretation, not an actual result from this project.

VaR does not measure the full size of losses beyond the estimated threshold.

## 8.6 Expected Shortfall (ES)

Expected Shortfall estimates the average loss among observations in the worst 5% of daily returns.

Formula:

Expected Shortfall (95%) = −Average Return of Observations at or Below the Fifth Percentile

This provides additional information about downside losses beyond the VaR threshold.

Expected Shortfall is useful because two assets may have similar VaR estimates but different average losses during their worst-performing trading sessions.

## 8.7 Risk Comparison Framework

The risk summary will contain:

| Indicator | Analytical Purpose |
|---|---|
| Total Return | Historical price appreciation |
| CAGR | Annualised compounded price growth |
| Annualised Volatility | Historical return variability |
| Maximum Drawdown | Largest peak-to-trough decline |
| Daily VaR (95%) | Historical downside threshold |
| Expected Shortfall (95%) | Average loss in the worst return tail |

The calculated results will be stored in:

`01_Data/asset_risk_summary.csv`

---

# 9. Portfolio Correlation and Diversification Analysis

**Business question:** How closely did the selected stocks move together?

The project calculates the Pearson correlation coefficient between daily percentage returns for all four assets.

Correlation ranges from -1 to +1.

| Correlation | Interpretation |
|---|---|
| +1.00 | Perfect positive linear relationship |
| Close to +1 | Strong positive relationship |
| Around 0 | Weak linear relationship |
| Close to -1 | Strong negative relationship |
| -1.00 | Perfect negative linear relationship |

### Analytical Purpose

Correlation analysis helps evaluate how the assets behaved relative to one another.

It can support:

- Portfolio diversification research.
- Identification of highly related assets.
- Examination of shared market behaviour.
- Historical portfolio risk analysis.

### Important Interpretation

A low correlation does not guarantee portfolio protection during market stress.

Correlations can change over time, and assets that appear diversified under normal conditions may become more strongly related during periods of market disruption.

The correlation matrix will be saved as:

`01_Data/asset_correlation_matrix.csv`

---

# 10. Data Visualisation Summary

The project includes the following core visualisations:

| Visualisation | Business Question |
|---|---|
| Historical Closing Prices | How did stock prices change over time? |
| Normalised Performance | Which assets appreciated most relative to their starting values? |
| Daily Returns Box Plot | Which stocks experienced wider daily return variation? |
| Daily Trading Volume | How did trading activity change over time? |
| Average Volume Comparison | Which assets recorded greater average share volume? |
| Annualised Volatility | Which assets experienced greater historical volatility? |
| Maximum Drawdown | Which assets experienced deeper historical declines? |
| Correlation Heatmap | How closely did daily asset returns move together? |

These visualisations provide complementary views of financial market performance and risk.

---

# 11. Technology Stack and Tools

| Technology | Application |
|---|---|
| Python | Main analytical programming language |
| Jupyter Notebook | Interactive analysis and development |
| yfinance | Historical market data collection |
| Pandas | Data cleaning, transformation and aggregation |
| NumPy | Numerical and statistical calculations |
| Matplotlib | Financial data visualisation |
| SQL Server | Planned relational data storage and querying |
| Microsoft Excel | Planned supplementary analysis and reporting |
| Power BI | Planned interactive dashboard |
| Git | Version control |
| GitHub | Project hosting and documentation |

---

# 12. Project Architecture and Folder Structure

The project follows a modular structure to separate raw data, processed datasets, code, database scripts, dashboards and documentation.

```text
Multi-Asset-Financial-Market-Intelligence/
│
├── 01_Data/
│   ├── raw_stock_market_data.csv
│   ├── cleaned_stock_market_data.csv
│   ├── financial_eda_dataset.csv
│   ├── asset_risk_summary.csv
│   ├── asset_correlation_matrix.csv
│   ├── trading_volume_summary.csv
│   └── high_volume_observations.csv
│
├── 02_SQL/
│   ├── create_tables.sql
│   ├── data_validation.sql
│   └── financial_analysis.sql
│
├── 03_Python/
│   └── Multi_Asset_Financial_Market_Analysis.ipynb
│
├── 04_Excel/
│
├── 05_PowerBI/
│   └── Financial_Market_Dashboard.pbix
│
├── 06_Reports/
│   └── Financial_Market_Analysis_Report.pdf
│
├── 07_Documentation/
│   ├── Project_Methodology.md
│   └── Data_Dictionary.md
│
├── requirements.txt
├── .gitignore
└── README.md
```

*This represents the intended final structure. Only add files to the repository when they have actually been created.*

---

# 13. Project Limitations

Several limitations should be considered when interpreting the results.

### 13.1 Historical Data

The project uses historical observations and does not forecast future stock prices or investment returns.

### 13.2 Limited Asset Universe

The analysis covers four technology companies and does not represent the full US equity market.

### 13.3 Price Return Versus Total Return

The analysis compares adjusted closing prices but does not explicitly calculate a dividend-reinvested total return series.

### 13.4 Trading Volume Versus Liquidity

Trading volume measures the number of shares traded, not the full cost or ease of executing a transaction.

Bid–ask spreads, order-book depth, execution costs and market impact are not included.

### 13.5 Historical Risk Estimates

Volatility, VaR, Expected Shortfall and maximum drawdown are based on historical observations. They may not accurately represent future market conditions.

### 13.6 Correlation Instability

Historical correlations can change over time, especially during periods of financial stress.

### 13.7 Data Provider Considerations

Historical market data obtained through Yahoo Finance is subject to the provider's coverage, adjustments and data availability.

The analysis is therefore intended for educational and analytical purposes rather than official exchange reporting.

---

# 14. Future Development

The project is designed to expand beyond initial Python-based exploratory analysis.

The planned development stages include:

## Stage 1: Python Data Collection and Preparation

- Historical market data extraction.
- Data validation and cleaning.
- Financial feature engineering.
- Exploratory data analysis.
- Risk and performance calculations.

## Stage 2: SQL Server Integration

- Design relational database tables.
- Import cleaned stock market observations.
- Create primary and foreign key relationships where appropriate.
- Develop SQL queries for price performance, returns, trading activity and risk analysis.
- Validate database records against the Python dataset.

## Stage 3: Excel Analysis

- Develop supplementary financial summaries.
- Create PivotTables and analytical reports.
- Compare financial indicators.
- Prepare supporting analysis for dashboard development.

## Stage 4: Power BI Dashboard

Develop an interactive dashboard containing:

**Market Overview**
- Latest available adjusted closing prices.
- Historical price trends.
- Selected asset performance.
- Trading volume summaries.

**Performance Analysis**
- Cumulative price returns.
- Normalised performance comparison.
- Historical growth indicators.
- Moving-average trends.

**Risk Monitoring**
- Annualised volatility.
- Maximum drawdown.
- Historical VaR.
- Expected Shortfall.

**Portfolio Intelligence**
- Correlation heatmap.
- Asset comparison.
- Historical diversification analysis.

**Trading Activity**
- Daily volume trends.
- Average trading volume.
- High-volume observations.

## Stage 5: Advanced Financial Analytics

Potential enhancements include:

- Rolling correlation analysis.
- Rolling volatility monitoring.
- Portfolio weighting and return calculations.
- Portfolio-level VaR and Expected Shortfall.
- Benchmark comparison against a broad market index.
- Scenario and sensitivity analysis.
- Automated data refresh and reporting.

---

# 15. Business Value and Applications

The project demonstrates how financial market data can be transformed into structured analytical information.

Potential applications include:

**Financial Performance Monitoring**

Comparing historical asset returns and identifying differences in price appreciation.

**Risk Assessment**

Measuring historical volatility, downside exposure and drawdown severity.

**Trading Activity Monitoring**

Identifying unusual changes in share volume and prioritising observations for further analysis.

**Portfolio Intelligence**

Investigating historical correlations and understanding how selected assets behaved relative to one another.

**Business Intelligence Reporting**

Consolidating financial indicators into interactive dashboards for monitoring and reporting.

---

# 16. Professional Skills Demonstrated

This project demonstrates practical capabilities in:

- Financial data collection and management.
- Data cleaning and validation.
- Python-based data analysis.
- Pandas and NumPy data manipulation.
- Financial return calculations.
- Historical risk measurement.
- Statistical analysis.
- Trading-volume monitoring.
- Correlation and diversification analysis.
- Data visualisation.
- SQL database development (planned).
- Business intelligence dashboard development (planned).
- Technical documentation and analytical communication.

These capabilities are relevant to financial data analytics, market intelligence, investment research support, risk analytics and business intelligence roles.

---

# 17. Reproducibility

To reproduce the Python analysis, the required dependencies include:

```bash
pip install yfinance pandas numpy matplotlib openpyxl
```

The analysis workflow follows these steps:

1. Install the required Python libraries.
2. Download historical stock market data.
3. Validate the downloaded dataset.
4. Transform the data into a unified structure.
5. Calculate financial performance indicators.
6. Perform exploratory data analysis.
7. Generate financial visualisations.
8. Export analytical datasets and summary tables.

The project is developed using Jupyter Notebook to support interactive execution and transparent analysis.

---

# 18. Conclusion

The Multi-Asset Financial Market Intelligence & Risk Analytics System establishes a structured approach to analysing historical stock market data across four major technology companies.

The initial analysis demonstrates the value of combining historical price movements, normalised performance comparisons, daily return distributions and trading-volume observations to understand differences in market behaviour.

The project also establishes a quantitative framework for measuring historical financial risk through volatility, maximum drawdown, Value at Risk and Expected Shortfall, alongside correlation analysis for investigating portfolio relationships.

By extending the Python analysis into SQL Server and Power BI, the project aims to create an integrated financial intelligence workflow that combines data management, quantitative analysis and business intelligence reporting.

The overall objective is to demonstrate practical financial data analytics capabilities and the ability to convert raw market observations into structured, interpretable and decision-supporting information.

---

# 19. Author

**Aminu Abdulrasheed**

Data Analyst | Business Intelligence | Financial Data Analytics

- **GitHub Portfolio:** https://github.com/Abdulrasheed055/Data-analyst-portfolio
- **LinkedIn:** https://www.linkedin.com/in/aminu-abdulrasheed-747597232/
- **YouTube:** https://www.youtube.com/@AminuAnalyst

---

**Disclaimer:** This project is developed for educational, analytical and portfolio demonstration purposes. It does not constitute investment advice, financial advice or a recommendation to buy or sell any security.
