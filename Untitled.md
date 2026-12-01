```python

```


```python
%pip install yfinance pandas numpy matplotlib openpyxl
```

    Collecting yfinanceNote: you may need to restart the kernel to use updated packages.
    
      Using cached yfinance-1.8.0-py3-none-any.whl.metadata (6.8 kB)
    Requirement already satisfied: pandas in c:\users\dell\anaconda3\lib\site-packages (2.2.3)
    Requirement already satisfied: numpy in c:\users\dell\anaconda3\lib\site-packages (2.1.3)
    Requirement already satisfied: matplotlib in c:\users\dell\anaconda3\lib\site-packages (3.10.0)
    Requirement already satisfied: openpyxl in c:\users\dell\anaconda3\lib\site-packages (3.1.5)
    Requirement already satisfied: beautifulsoup4>=4.11.1 in c:\users\dell\anaconda3\lib\site-packages (from yfinance) (4.12.3)
    Collecting curl_cffi>=0.17 (from yfinance)
      Using cached curl_cffi-0.17.0-cp310-abi3-win_amd64.whl.metadata (19 kB)
    Requirement already satisfied: lxml>=4.9.0 in c:\users\dell\anaconda3\lib\site-packages (from yfinance) (5.3.0)
    Collecting peewee>=3.16.2 (from yfinance)
      Using cached peewee-4.5.3-py3-none-any.whl.metadata (10 kB)
    Requirement already satisfied: platformdirs>=2.0.0 in c:\users\dell\anaconda3\lib\site-packages (from yfinance) (4.3.7)
    Requirement already satisfied: protobuf>=3.19.0 in c:\users\dell\anaconda3\lib\site-packages (from yfinance) (5.29.3)
    Requirement already satisfied: pytz>=2022.5 in c:\users\dell\anaconda3\lib\site-packages (from yfinance) (2024.1)
    Requirement already satisfied: requests>=2.31 in c:\users\dell\anaconda3\lib\site-packages (from yfinance) (2.32.3)
    Collecting websockets>=13.0 (from yfinance)
      Downloading websockets-17.4-cp313-cp313-win_amd64.whl.metadata (6.5 kB)
    Requirement already satisfied: python-dateutil>=2.8.2 in c:\users\dell\anaconda3\lib\site-packages (from pandas) (2.9.0.post0)
    Requirement already satisfied: tzdata>=2022.7 in c:\users\dell\anaconda3\lib\site-packages (from pandas) (2025.2)
    Requirement already satisfied: contourpy>=1.0.1 in c:\users\dell\anaconda3\lib\site-packages (from matplotlib) (1.3.1)
    Requirement already satisfied: cycler>=0.10 in c:\users\dell\anaconda3\lib\site-packages (from matplotlib) (0.11.0)
    Requirement already satisfied: fonttools>=4.22.0 in c:\users\dell\anaconda3\lib\site-packages (from matplotlib) (4.55.3)
    Requirement already satisfied: kiwisolver>=1.3.1 in c:\users\dell\anaconda3\lib\site-packages (from matplotlib) (1.4.8)
    Requirement already satisfied: packaging>=20.0 in c:\users\dell\anaconda3\lib\site-packages (from matplotlib) (24.2)
    Requirement already satisfied: pillow>=8 in c:\users\dell\anaconda3\lib\site-packages (from matplotlib) (11.1.0)
    Requirement already satisfied: pyparsing>=2.3.1 in c:\users\dell\anaconda3\lib\site-packages (from matplotlib) (3.2.0)
    Requirement already satisfied: et-xmlfile in c:\users\dell\anaconda3\lib\site-packages (from openpyxl) (1.1.0)
    Requirement already satisfied: soupsieve>1.2 in c:\users\dell\anaconda3\lib\site-packages (from beautifulsoup4>=4.11.1->yfinance) (2.5)
    Collecting cffi>=2.1.1 (from curl_cffi>=0.17->yfinance)
      Downloading cffi-2.1.1-cp313-cp313-win_amd64.whl.metadata (2.6 kB)
    Collecting certifi>=2026.10.19 (from curl_cffi>=0.17->yfinance)
      Using cached certifi-2026.11.20-py3-none-any.whl.metadata (2.5 kB)
    Requirement already satisfied: pycparser in c:\users\dell\anaconda3\lib\site-packages (from cffi>=2.1.1->curl_cffi>=0.17->yfinance) (2.21)
    Requirement already satisfied: six>=1.5 in c:\users\dell\anaconda3\lib\site-packages (from python-dateutil>=2.8.2->pandas) (1.17.0)
    Requirement already satisfied: charset-normalizer<4,>=2 in c:\users\dell\anaconda3\lib\site-packages (from requests>=2.31->yfinance) (3.3.2)
    Requirement already satisfied: idna<4,>=2.5 in c:\users\dell\anaconda3\lib\site-packages (from requests>=2.31->yfinance) (3.7)
    Requirement already satisfied: urllib3<3,>=1.21.1 in c:\users\dell\anaconda3\lib\site-packages (from requests>=2.31->yfinance) (2.3.0)
    Using cached yfinance-1.8.0-py3-none-any.whl (158 kB)
    Using cached curl_cffi-0.17.0-cp310-abi3-win_amd64.whl (2.1 MB)
    Using cached certifi-2026.11.20-py3-none-any.whl (127 kB)
    Downloading cffi-2.1.1-cp313-cp313-win_amd64.whl (185 kB)
    Using cached peewee-4.5.3-py3-none-any.whl (194 kB)
    Downloading websockets-17.4-cp313-cp313-win_amd64.whl (219 kB)
    Installing collected packages: websockets, peewee, cffi, certifi, curl_cffi, yfinance
    
       ---------------------------------------- 0/6 [websockets]
       ---------------------------------------- 0/6 [websockets]
       ---------------------------------------- 0/6 [websockets]
       ---------------------------------------- 0/6 [websockets]
       ------ --------------------------------- 1/6 [peewee]
       ------ --------------------------------- 1/6 [peewee]
       ------ --------------------------------- 1/6 [peewee]
       ------ --------------------------------- 1/6 [peewee]
       ------ --------------------------------- 1/6 [peewee]
       ------ --------------------------------- 1/6 [peewee]
      Attempting uninstall: cffi
       ------ --------------------------------- 1/6 [peewee]
        Found existing installation: cffi 1.17.1
       ------ --------------------------------- 1/6 [peewee]
       ------------- -------------------------- 2/6 [cffi]
        Uninstalling cffi-1.17.1:
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
          Successfully uninstalled cffi-1.17.1
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
       ------------- -------------------------- 2/6 [cffi]
      Attempting uninstall: certifi
       ------------- -------------------------- 2/6 [cffi]
        Found existing installation: certifi 2025.4.26
       ------------- -------------------------- 2/6 [cffi]
        Uninstalling certifi-2025.4.26:
       ------------- -------------------------- 2/6 [cffi]
          Successfully uninstalled certifi-2025.4.26
       ------------- -------------------------- 2/6 [cffi]
       -------------------- ------------------- 3/6 [certifi]
       -------------------- ------------------- 3/6 [certifi]
       -------------------------- ------------- 4/6 [curl_cffi]
       -------------------------- ------------- 4/6 [curl_cffi]
       -------------------------- ------------- 4/6 [curl_cffi]
       -------------------------- ------------- 4/6 [curl_cffi]
       --------------------------------- ------ 5/6 [yfinance]
       --------------------------------- ------ 5/6 [yfinance]
       --------------------------------- ------ 5/6 [yfinance]
       --------------------------------- ------ 5/6 [yfinance]
       --------------------------------- ------ 5/6 [yfinance]
       --------------------------------- ------ 5/6 [yfinance]
       --------------------------------- ------ 5/6 [yfinance]
       --------------------------------- ------ 5/6 [yfinance]
       ---------------------------------------- 6/6 [yfinance]
    
    Successfully installed certifi-2026.11.20 cffi-2.1.1 curl_cffi-0.17.0 peewee-4.5.3 websockets-17.4 yfinance-1.8.0
    

    
    [notice] A new release of pip is available: 25.2 -> 26.3
    [notice] To update, run: python.exe -m pip install --upgrade pip
    


```python
import yfinance as yf
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

print("All libraries imported successfully!")
print("yfinance version:", yf.__version__)
print("pandas version:", pd.__version__)
```

    All libraries imported successfully!
    yfinance version: 1.8.0
    pandas version: 2.2.3
    


```python
from pathlib import Path

# Main project directory
PROJECT_DIR = Path(
    r"C:\Users\Dell\Desktop\Multi-Asset-Financial-Market-Intelligence"
)

# Data directory
DATA_DIR = PROJECT_DIR / "01_Data"

# Create data folder if necessary
DATA_DIR.mkdir(parents=True, exist_ok=True)

print("Project folder exists:", PROJECT_DIR.exists())
print("Data folder exists:", DATA_DIR.exists())
print("Data directory:", DATA_DIR)
```

    Project folder exists: True
    Data folder exists: True
    Data directory: C:\Users\Dell\Desktop\Multi-Asset-Financial-Market-Intelligence\01_Data
    


```python
# Define selected financial assets

tickers = ["AAPL", "MSFT", "AMZN", "GOOGL"]

# Define historical period
end_date = pd.Timestamp.today().normalize()
start_date = end_date - pd.DateOffset(years=5)

print("Selected stocks:", tickers)
print("Start date:", start_date.date())
print("End date:", end_date.date())
print("Historical period: 5 years")
```

    Selected stocks: ['AAPL', 'MSFT', 'AMZN', 'GOOGL']
    Start date: 2021-12-01
    End date: 2026-12-01
    Historical period: 5 years
    


```python
# ==========================================================
# STEP 4: DOWNLOAD HISTORICAL STOCK MARKET DATA
# ==========================================================

# Download five years of daily historical data
# auto_adjust=True adjusts historical prices for stock splits
# and dividends.

stock_data = yf.download(
    tickers=tickers,
    start=start_date.strftime("%Y-%m-%d"),
    end=end_date.strftime("%Y-%m-%d"),
    interval="1d",
    group_by="ticker",
    auto_adjust=True,
    progress=True,
    threads=False
)

# Check whether the download was successful
if stock_data.empty:
    print("Download failed. Please check your internet connection.")
else:
    print("Download successful!")
    print("Dataset shape:", stock_data.shape)
```

    [*********************100%***********************]  4 of 4 completed

    Download successful!
    Dataset shape: (1254, 20)
    

    
    


```python
# ==========================================================
# STEP 5: INITIAL DATASET INSPECTION
# ==========================================================

# Display the number of rows and columns
print("Dataset dimensions:", stock_data.shape)

# Display the first five records
print("\nFirst five records:")
display(stock_data.head())

# Display the last five records
print("\nLast five records:")
display(stock_data.tail())

# Display the column structure
print("\nDataset columns:")
print(stock_data.columns)
```

    Dataset dimensions: (1254, 20)
    
    First five records:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead tr th {
        text-align: left;
    }

    .dataframe thead tr:last-of-type th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr>
      <th>Ticker</th>
      <th colspan="5" halign="left">AAPL</th>
      <th colspan="5" halign="left">AMZN</th>
      <th colspan="5" halign="left">MSFT</th>
      <th colspan="5" halign="left">GOOGL</th>
    </tr>
    <tr>
      <th>Price</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2021-12-01</th>
      <td>163.469344</td>
      <td>166.221821</td>
      <td>160.589991</td>
      <td>160.824249</td>
      <td>152052500</td>
      <td>177.250000</td>
      <td>177.994003</td>
      <td>172.080002</td>
      <td>172.186005</td>
      <td>74916000</td>
      <td>321.600633</td>
      <td>325.583089</td>
      <td>316.092369</td>
      <td>316.754486</td>
      <td>33337600</td>
      <td>142.642648</td>
      <td>144.574763</td>
      <td>139.583758</td>
      <td>139.721939</td>
      <td>34020000</td>
    </tr>
    <tr>
      <th>2021-12-02</th>
      <td>154.938679</td>
      <td>160.267921</td>
      <td>154.021187</td>
      <td>159.838455</td>
      <td>136739200</td>
      <td>173.000000</td>
      <td>174.634995</td>
      <td>171.187500</td>
      <td>171.867996</td>
      <td>64726000</td>
      <td>316.965530</td>
      <td>320.026749</td>
      <td>314.566457</td>
      <td>316.188232</td>
      <td>30766000</td>
      <td>139.918565</td>
      <td>142.508422</td>
      <td>138.892818</td>
      <td>141.618393</td>
      <td>29194000</td>
    </tr>
    <tr>
      <th>2021-12-03</th>
      <td>160.092204</td>
      <td>161.009696</td>
      <td>155.895174</td>
      <td>157.964401</td>
      <td>118023100</td>
      <td>172.750000</td>
      <td>173.493500</td>
      <td>166.929993</td>
      <td>169.489502</td>
      <td>80712000</td>
      <td>318.587300</td>
      <td>319.268658</td>
      <td>305.190884</td>
      <td>309.969849</td>
      <td>41779300</td>
      <td>142.326668</td>
      <td>143.038885</td>
      <td>138.978523</td>
      <td>140.662994</td>
      <td>41230000</td>
    </tr>
    <tr>
      <th>2021-12-06</th>
      <td>160.355766</td>
      <td>163.859808</td>
      <td>160.346011</td>
      <td>161.361115</td>
      <td>107497000</td>
      <td>169.649994</td>
      <td>173.695496</td>
      <td>166.934494</td>
      <td>171.368500</td>
      <td>68860000</td>
      <td>310.871954</td>
      <td>314.230657</td>
      <td>306.342502</td>
      <td>313.021515</td>
      <td>30032600</td>
      <td>141.692180</td>
      <td>142.496523</td>
      <td>138.828924</td>
      <td>141.805603</td>
      <td>30618000</td>
    </tr>
    <tr>
      <th>2021-12-07</th>
      <td>165.031032</td>
      <td>167.471164</td>
      <td>164.308747</td>
      <td>167.080734</td>
      <td>120405400</td>
      <td>174.600006</td>
      <td>177.499496</td>
      <td>173.334503</td>
      <td>176.164505</td>
      <td>66410000</td>
      <td>318.251495</td>
      <td>322.243528</td>
      <td>316.773658</td>
      <td>321.399078</td>
      <td>31021900</td>
      <td>144.224083</td>
      <td>146.140357</td>
      <td>143.858558</td>
      <td>145.881317</td>
      <td>32240000</td>
    </tr>
  </tbody>
</table>
</div>


    
    Last five records:
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead tr th {
        text-align: left;
    }

    .dataframe thead tr:last-of-type th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr>
      <th>Ticker</th>
      <th colspan="5" halign="left">AAPL</th>
      <th colspan="5" halign="left">AMZN</th>
      <th colspan="5" halign="left">MSFT</th>
      <th colspan="5" halign="left">GOOGL</th>
    </tr>
    <tr>
      <th>Price</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2026-11-23</th>
      <td>347.869995</td>
      <td>352.600006</td>
      <td>345.440002</td>
      <td>349.079987</td>
      <td>58588700</td>
      <td>260.260010</td>
      <td>262.480011</td>
      <td>251.250000</td>
      <td>255.389999</td>
      <td>53277400</td>
      <td>506.059998</td>
      <td>509.149994</td>
      <td>492.019989</td>
      <td>492.500000</td>
      <td>30404400</td>
      <td>284.279999</td>
      <td>285.140015</td>
      <td>275.359985</td>
      <td>282.100006</td>
      <td>44375600</td>
    </tr>
    <tr>
      <th>2026-11-24</th>
      <td>348.059998</td>
      <td>354.399994</td>
      <td>345.880005</td>
      <td>354.070007</td>
      <td>41270400</td>
      <td>252.289993</td>
      <td>255.559998</td>
      <td>250.529999</td>
      <td>252.289993</td>
      <td>33920700</td>
      <td>490.130005</td>
      <td>501.820007</td>
      <td>488.429993</td>
      <td>496.130005</td>
      <td>23104500</td>
      <td>281.600006</td>
      <td>281.779999</td>
      <td>276.029999</td>
      <td>279.049988</td>
      <td>33924200</td>
    </tr>
    <tr>
      <th>2026-11-25</th>
      <td>353.480011</td>
      <td>356.750000</td>
      <td>345.130005</td>
      <td>355.579987</td>
      <td>54285300</td>
      <td>243.130005</td>
      <td>246.559998</td>
      <td>235.960007</td>
      <td>244.429993</td>
      <td>62479500</td>
      <td>485.230011</td>
      <td>493.440002</td>
      <td>477.390015</td>
      <td>489.929993</td>
      <td>26759500</td>
      <td>265.100006</td>
      <td>273.619995</td>
      <td>262.730011</td>
      <td>273.100006</td>
      <td>41283700</td>
    </tr>
    <tr>
      <th>2026-11-27</th>
      <td>358.209991</td>
      <td>359.500000</td>
      <td>355.640015</td>
      <td>358.540009</td>
      <td>22683900</td>
      <td>250.449997</td>
      <td>255.279999</td>
      <td>248.449997</td>
      <td>254.119995</td>
      <td>27263100</td>
      <td>499.760010</td>
      <td>500.470001</td>
      <td>488.829987</td>
      <td>492.850006</td>
      <td>12489400</td>
      <td>279.140015</td>
      <td>279.579987</td>
      <td>270.029999</td>
      <td>274.959991</td>
      <td>22623000</td>
    </tr>
    <tr>
      <th>2026-11-30</th>
      <td>359.049988</td>
      <td>359.440002</td>
      <td>352.109985</td>
      <td>354.000000</td>
      <td>62154800</td>
      <td>256.690002</td>
      <td>261.190002</td>
      <td>255.630005</td>
      <td>258.739990</td>
      <td>45621600</td>
      <td>494.000000</td>
      <td>495.899994</td>
      <td>485.790009</td>
      <td>487.200012</td>
      <td>40253000</td>
      <td>278.459991</td>
      <td>296.000000</td>
      <td>278.299988</td>
      <td>295.160004</td>
      <td>70342500</td>
    </tr>
  </tbody>
</table>
</div>


    
    Dataset columns:
    MultiIndex([( 'AAPL',   'Open'),
                ( 'AAPL',   'High'),
                ( 'AAPL',    'Low'),
                ( 'AAPL',  'Close'),
                ( 'AAPL', 'Volume'),
                ( 'AMZN',   'Open'),
                ( 'AMZN',   'High'),
                ( 'AMZN',    'Low'),
                ( 'AMZN',  'Close'),
                ( 'AMZN', 'Volume'),
                ( 'MSFT',   'Open'),
                ( 'MSFT',   'High'),
                ( 'MSFT',    'Low'),
                ( 'MSFT',  'Close'),
                ( 'MSFT', 'Volume'),
                ('GOOGL',   'Open'),
                ('GOOGL',   'High'),
                ('GOOGL',    'Low'),
                ('GOOGL',  'Close'),
                ('GOOGL', 'Volume')],
               names=['Ticker', 'Price'])
    


```python
# ==========================================================
# STEP 6: CHECK DATA AVAILABILITY FOR EACH STOCK
# ==========================================================

# Loop through each selected stock
for ticker in tickers:

    print(f"\n========== {ticker} ==========")

    # Extract the individual stock data
    individual_stock = stock_data[ticker]

    # Display the first three records
    display(individual_stock.head(3))

    # Count available closing prices
    available_prices = individual_stock["Close"].count()

    # Count available trading volumes
    available_volumes = individual_stock["Volume"].count()

    print("Available closing prices:", available_prices)
    print("Available trading volumes:", available_volumes)
```

    
    ========== AAPL ==========
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Price</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2021-12-01</th>
      <td>163.469344</td>
      <td>166.221821</td>
      <td>160.589991</td>
      <td>160.824249</td>
      <td>152052500</td>
    </tr>
    <tr>
      <th>2021-12-02</th>
      <td>154.938679</td>
      <td>160.267921</td>
      <td>154.021187</td>
      <td>159.838455</td>
      <td>136739200</td>
    </tr>
    <tr>
      <th>2021-12-03</th>
      <td>160.092204</td>
      <td>161.009696</td>
      <td>155.895174</td>
      <td>157.964401</td>
      <td>118023100</td>
    </tr>
  </tbody>
</table>
</div>


    Available closing prices: 1254
    Available trading volumes: 1254
    
    ========== MSFT ==========
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Price</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2021-12-01</th>
      <td>321.600633</td>
      <td>325.583089</td>
      <td>316.092369</td>
      <td>316.754486</td>
      <td>33337600</td>
    </tr>
    <tr>
      <th>2021-12-02</th>
      <td>316.965530</td>
      <td>320.026749</td>
      <td>314.566457</td>
      <td>316.188232</td>
      <td>30766000</td>
    </tr>
    <tr>
      <th>2021-12-03</th>
      <td>318.587300</td>
      <td>319.268658</td>
      <td>305.190884</td>
      <td>309.969849</td>
      <td>41779300</td>
    </tr>
  </tbody>
</table>
</div>


    Available closing prices: 1254
    Available trading volumes: 1254
    
    ========== AMZN ==========
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Price</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2021-12-01</th>
      <td>177.25</td>
      <td>177.994003</td>
      <td>172.080002</td>
      <td>172.186005</td>
      <td>74916000</td>
    </tr>
    <tr>
      <th>2021-12-02</th>
      <td>173.00</td>
      <td>174.634995</td>
      <td>171.187500</td>
      <td>171.867996</td>
      <td>64726000</td>
    </tr>
    <tr>
      <th>2021-12-03</th>
      <td>172.75</td>
      <td>173.493500</td>
      <td>166.929993</td>
      <td>169.489502</td>
      <td>80712000</td>
    </tr>
  </tbody>
</table>
</div>


    Available closing prices: 1254
    Available trading volumes: 1254
    
    ========== GOOGL ==========
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Price</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2021-12-01</th>
      <td>142.642648</td>
      <td>144.574763</td>
      <td>139.583758</td>
      <td>139.721939</td>
      <td>34020000</td>
    </tr>
    <tr>
      <th>2021-12-02</th>
      <td>139.918565</td>
      <td>142.508422</td>
      <td>138.892818</td>
      <td>141.618393</td>
      <td>29194000</td>
    </tr>
    <tr>
      <th>2021-12-03</th>
      <td>142.326668</td>
      <td>143.038885</td>
      <td>138.978523</td>
      <td>140.662994</td>
      <td>41230000</td>
    </tr>
  </tbody>
</table>
</div>


    Available closing prices: 1254
    Available trading volumes: 1254
    


```python
# ==========================================================
# STEP 7: SAVE RAW HISTORICAL MARKET DATA
# ==========================================================

# Define the output file location
raw_file = DATA_DIR / "raw_stock_market_data.csv"

# Save the downloaded dataset
# Keep the two-level column structure in the CSV
stock_data.to_csv(raw_file)

# Display confirmation
print("RAW DATA SAVED SUCCESSFULLY")
print("--------------------------------")
print("File name:", raw_file.name)
print("Location:", raw_file)
print("Rows:", stock_data.shape[0])
print("Columns:", stock_data.shape[1])
print("File size:", round(raw_file.stat().st_size / 1024, 2), "KB")
```

    RAW DATA SAVED SUCCESSFULLY
    --------------------------------
    File name: raw_stock_market_data.csv
    Location: C:\Users\Dell\Desktop\Multi-Asset-Financial-Market-Intelligence\01_Data\raw_stock_market_data.csv
    Rows: 1254
    Columns: 20
    File size: 417.27 KB
    


```python
# ==========================================================
# STEP 8: RAW DATA QUALITY ASSESSMENT
# ==========================================================

# 1. Check missing values for each stock
print("1. MISSING VALUES")
print("=" * 50)

for ticker in tickers:
    print(f"\n{ticker}")
    print(stock_data[ticker].isnull().sum())


# 2. Check duplicate trading dates
print("\n2. DUPLICATE DATES")
print("=" * 50)

print("Duplicate dates:", stock_data.index.duplicated().sum())


# 3. Check duplicate records
print("\n3. DUPLICATE ROWS")
print("=" * 50)

print("Duplicate rows:", stock_data.duplicated().sum())


# 4. Check data types
print("\n4. DATA TYPES")
print("=" * 50)

print(stock_data.dtypes)


# 5. Check date coverage
print("\n5. DATE COVERAGE")
print("=" * 50)

print("First trading date:", stock_data.index.min())
print("Last trading date:", stock_data.index.max())
print("Total trading dates:", len(stock_data))
```

    1. MISSING VALUES
    ==================================================
    
    AAPL
    Price
    Open      0
    High      0
    Low       0
    Close     0
    Volume    0
    dtype: int64
    
    MSFT
    Price
    Open      0
    High      0
    Low       0
    Close     0
    Volume    0
    dtype: int64
    
    AMZN
    Price
    Open      0
    High      0
    Low       0
    Close     0
    Volume    0
    dtype: int64
    
    GOOGL
    Price
    Open      0
    High      0
    Low       0
    Close     0
    Volume    0
    dtype: int64
    
    2. DUPLICATE DATES
    ==================================================
    Duplicate dates: 0
    
    3. DUPLICATE ROWS
    ==================================================
    Duplicate rows: 0
    
    4. DATA TYPES
    ==================================================
    Ticker  Price 
    AAPL    Open      float64
            High      float64
            Low       float64
            Close     float64
            Volume      int64
    AMZN    Open      float64
            High      float64
            Low       float64
            Close     float64
            Volume      int64
    MSFT    Open      float64
            High      float64
            Low       float64
            Close     float64
            Volume      int64
    GOOGL   Open      float64
            High      float64
            Low       float64
            Close     float64
            Volume      int64
    dtype: object
    
    5. DATE COVERAGE
    ==================================================
    First trading date: 2021-12-01 00:00:00
    Last trading date: 2026-11-30 00:00:00
    Total trading dates: 1254
    


```python
# ==========================================================
# STEP 9: VERIFY DATE INDEX AND FINANCIAL VALUES
# ==========================================================

# 1. Inspect the first five trading dates
print("FIRST FIVE TRADING DATES")
print(stock_data.index[:5])

# 2. Check whether dates are sorted
print("\nDATES SORTED:", stock_data.index.is_monotonic_increasing)

# 3. Check the requested starting date
print("\nNOVEMBER 30, 2021 RECORD")
print(stock_data.loc["2021-11-30":"2021-12-02"])

# 4. Check for zero or negative prices
print("\nNON-POSITIVE PRICE VALUES")

for ticker in tickers:
    prices = stock_data[ticker][["Open", "High", "Low", "Close"]]
    print(ticker, (prices <= 0).sum().sum())

# 5. Check for negative trading volume
print("\nNEGATIVE VOLUME VALUES")

for ticker in tickers:
    print(ticker, (stock_data[ticker]["Volume"] < 0).sum())
```

    FIRST FIVE TRADING DATES
    DatetimeIndex(['2021-12-01', '2021-12-02', '2021-12-03', '2021-12-06',
                   '2021-12-07'],
                  dtype='datetime64[ns]', name='Date', freq=None)
    
    DATES SORTED: True
    
    NOVEMBER 30, 2021 RECORD
    Ticker            AAPL                                                   AMZN  \
    Price             Open        High         Low       Close     Volume    Open   
    Date                                                                            
    2021-12-01  163.469344  166.221821  160.589991  160.824249  152052500  177.25   
    2021-12-02  154.938679  160.267921  154.021187  159.838455  136739200  173.00   
    
    Ticker                                                          MSFT  \
    Price             High         Low       Close    Volume        Open   
    Date                                                                   
    2021-12-01  177.994003  172.080002  172.186005  74916000  321.600633   
    2021-12-02  174.634995  171.187500  171.867996  64726000  316.965530   
    
    Ticker                                                         GOOGL  \
    Price             High         Low       Close    Volume        Open   
    Date                                                                   
    2021-12-01  325.583089  316.092369  316.754486  33337600  142.642648   
    2021-12-02  320.026749  314.566457  316.188232  30766000  139.918565   
    
    Ticker                                                    
    Price             High         Low       Close    Volume  
    Date                                                      
    2021-12-01  144.574763  139.583758  139.721939  34020000  
    2021-12-02  142.508422  138.892818  141.618393  29194000  
    
    NON-POSITIVE PRICE VALUES
    AAPL 0
    MSFT 0
    AMZN 0
    GOOGL 0
    
    NEGATIVE VOLUME VALUES
    AAPL 0
    MSFT 0
    AMZN 0
    GOOGL 0
    


```python
# ==========================================================
# STEP 10: CLEAN, STRUCTURE AND SAVE MARKET DATA
# ==========================================================

# Store each asset's cleaned data in this list
cleaned_frames = []

# Process each ticker
for ticker in tickers:

    # Extract the asset's OHLCV records
    stock = stock_data[ticker].copy()

    # Add the asset symbol
    stock["Ticker"] = ticker

    # Convert the date index into a column
    stock = stock.reset_index()

    # Keep a consistent column order
    stock = stock[
        ["Date", "Ticker", "Open", "High", "Low", "Close", "Volume"]
    ]

    # Add the result to our list
    cleaned_frames.append(stock)

# Combine all four assets into one dataset
cleaned_data = pd.concat(cleaned_frames, ignore_index=True)

# Sort by date and ticker
cleaned_data = cleaned_data.sort_values(
    ["Date", "Ticker"]
).reset_index(drop=True)

# Check for missing values
print("MISSING VALUES:")
print(cleaned_data.isnull().sum())

# Check for duplicate date-and-ticker records
print("\nDUPLICATE RECORDS:")
print(cleaned_data.duplicated(["Date", "Ticker"]).sum())

# Check records per asset
print("\nRECORDS PER ASSET:")
print(cleaned_data["Ticker"].value_counts())

# Save the cleaned dataset
clean_file = DATA_DIR / "cleaned_stock_market_data.csv"
cleaned_data.to_csv(clean_file, index=False)

# Display confirmation and preview
print("\nDATASET SHAPE:", cleaned_data.shape)
print("SAVED TO:", clean_file)

display(cleaned_data.head(10))
```

    MISSING VALUES:
    Price
    Date      0
    Ticker    0
    Open      0
    High      0
    Low       0
    Close     0
    Volume    0
    dtype: int64
    
    DUPLICATE RECORDS:
    0
    
    RECORDS PER ASSET:
    Ticker
    AAPL     1254
    AMZN     1254
    GOOGL    1254
    MSFT     1254
    Name: count, dtype: int64
    
    DATASET SHAPE: (5016, 7)
    SAVED TO: C:\Users\Dell\Desktop\Multi-Asset-Financial-Market-Intelligence\01_Data\cleaned_stock_market_data.csv
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Price</th>
      <th>Date</th>
      <th>Ticker</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2021-12-01</td>
      <td>AAPL</td>
      <td>163.469344</td>
      <td>166.221821</td>
      <td>160.589991</td>
      <td>160.824249</td>
      <td>152052500</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2021-12-01</td>
      <td>AMZN</td>
      <td>177.250000</td>
      <td>177.994003</td>
      <td>172.080002</td>
      <td>172.186005</td>
      <td>74916000</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2021-12-01</td>
      <td>GOOGL</td>
      <td>142.642648</td>
      <td>144.574763</td>
      <td>139.583758</td>
      <td>139.721939</td>
      <td>34020000</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2021-12-01</td>
      <td>MSFT</td>
      <td>321.600633</td>
      <td>325.583089</td>
      <td>316.092369</td>
      <td>316.754486</td>
      <td>33337600</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2021-12-02</td>
      <td>AAPL</td>
      <td>154.938679</td>
      <td>160.267921</td>
      <td>154.021187</td>
      <td>159.838455</td>
      <td>136739200</td>
    </tr>
    <tr>
      <th>5</th>
      <td>2021-12-02</td>
      <td>AMZN</td>
      <td>173.000000</td>
      <td>174.634995</td>
      <td>171.187500</td>
      <td>171.867996</td>
      <td>64726000</td>
    </tr>
    <tr>
      <th>6</th>
      <td>2021-12-02</td>
      <td>GOOGL</td>
      <td>139.918565</td>
      <td>142.508422</td>
      <td>138.892818</td>
      <td>141.618393</td>
      <td>29194000</td>
    </tr>
    <tr>
      <th>7</th>
      <td>2021-12-02</td>
      <td>MSFT</td>
      <td>316.965530</td>
      <td>320.026749</td>
      <td>314.566457</td>
      <td>316.188232</td>
      <td>30766000</td>
    </tr>
    <tr>
      <th>8</th>
      <td>2021-12-03</td>
      <td>AAPL</td>
      <td>160.092204</td>
      <td>161.009696</td>
      <td>155.895174</td>
      <td>157.964401</td>
      <td>118023100</td>
    </tr>
    <tr>
      <th>9</th>
      <td>2021-12-03</td>
      <td>AMZN</td>
      <td>172.750000</td>
      <td>173.493500</td>
      <td>166.929993</td>
      <td>169.489502</td>
      <td>80712000</td>
    </tr>
  </tbody>
</table>
</div>



```python
# ==========================================================
# STEP 12: CALCULATE FINANCIAL PERFORMANCE METRICS
# ==========================================================

# Work with a copy of the validated dataset
eda_data = cleaned_data.copy()

# Ensure records are sorted by asset and date
eda_data = eda_data.sort_values(
    ["Ticker", "Date"]
).reset_index(drop=True)

# Calculate daily percentage returns for each asset
eda_data["Daily_Return"] = (
    eda_data.groupby("Ticker")["Close"]
    .pct_change() * 100
)

# Calculate daily price changes
eda_data["Daily_Price_Change"] = (
    eda_data.groupby("Ticker")["Close"]
    .diff()
)

# Calculate 20-day moving average
eda_data["MA_20"] = (
    eda_data.groupby("Ticker")["Close"]
    .transform(lambda x: x.rolling(20).mean())
)

# Calculate 50-day moving average
eda_data["MA_50"] = (
    eda_data.groupby("Ticker")["Close"]
    .transform(lambda x: x.rolling(50).mean())
)

# Calculate annualised 20-day rolling volatility
# 252 represents the approximate number of trading days per year
eda_data["Volatility_20D"] = (
    eda_data.groupby("Ticker")["Daily_Return"]
    .transform(
        lambda x: x.rolling(20).std() * (252 ** 0.5)
    )
)

# Display a sample of the calculated metrics
print("FINANCIAL METRICS PREVIEW")

display(
    eda_data[
        ["Date", "Ticker", "Close", "Daily_Return",
         "MA_20", "MA_50", "Volatility_20D"]
    ].head(15)
)

# Check missing values created by rolling calculations
print("\nMISSING VALUES IN CALCULATED METRICS")

print(
    eda_data[
        ["Daily_Return", "MA_20", "MA_50", "Volatility_20D"]
    ].isnull().sum()
)

# Save the enhanced dataset
eda_file = DATA_DIR / "financial_eda_dataset.csv"
eda_data.to_csv(eda_file, index=False)

print("\nSAVED TO:", eda_file)
print("FINAL DATASET SHAPE:", eda_data.shape)
```

    FINANCIAL METRICS PREVIEW
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Price</th>
      <th>Date</th>
      <th>Ticker</th>
      <th>Close</th>
      <th>Daily_Return</th>
      <th>MA_20</th>
      <th>MA_50</th>
      <th>Volatility_20D</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2021-12-01</td>
      <td>AAPL</td>
      <td>160.824249</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2021-12-02</td>
      <td>AAPL</td>
      <td>159.838455</td>
      <td>-0.612964</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2021-12-03</td>
      <td>AAPL</td>
      <td>157.964401</td>
      <td>-1.172468</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2021-12-06</td>
      <td>AAPL</td>
      <td>161.361115</td>
      <td>2.150303</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2021-12-07</td>
      <td>AAPL</td>
      <td>167.080734</td>
      <td>3.544608</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>5</th>
      <td>2021-12-08</td>
      <td>AAPL</td>
      <td>170.887329</td>
      <td>2.278297</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>6</th>
      <td>2021-12-09</td>
      <td>AAPL</td>
      <td>170.379852</td>
      <td>-0.296966</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>7</th>
      <td>2021-12-10</td>
      <td>AAPL</td>
      <td>175.152710</td>
      <td>2.801304</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>8</th>
      <td>2021-12-13</td>
      <td>AAPL</td>
      <td>171.531540</td>
      <td>-2.067436</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>9</th>
      <td>2021-12-14</td>
      <td>AAPL</td>
      <td>170.155350</td>
      <td>-0.802296</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>10</th>
      <td>2021-12-15</td>
      <td>AAPL</td>
      <td>175.006332</td>
      <td>2.850914</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>11</th>
      <td>2021-12-16</td>
      <td>AAPL</td>
      <td>168.134903</td>
      <td>-3.926389</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>12</th>
      <td>2021-12-17</td>
      <td>AAPL</td>
      <td>167.041718</td>
      <td>-0.650184</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>13</th>
      <td>2021-12-20</td>
      <td>AAPL</td>
      <td>165.685013</td>
      <td>-0.812195</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>14</th>
      <td>2021-12-21</td>
      <td>AAPL</td>
      <td>168.847412</td>
      <td>1.908682</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
  </tbody>
</table>
</div>


    
    MISSING VALUES IN CALCULATED METRICS
    Price
    Daily_Return        4
    MA_20              76
    MA_50             196
    Volatility_20D     80
    dtype: int64
    
    SAVED TO: C:\Users\Dell\Desktop\Multi-Asset-Financial-Market-Intelligence\01_Data\financial_eda_dataset.csv
    FINAL DATASET SHAPE: (5016, 12)
    


```python
# ==========================================================
# STEP 13: VISUALISE HISTORICAL CLOSING PRICES
# ==========================================================

import matplotlib.pyplot as plt

# Create a figure for the price trend chart
plt.figure(figsize=(15, 7))

# Plot the closing price of each asset
for ticker in tickers:

    # Filter records for the current asset
    asset_data = eda_data[
        eda_data["Ticker"] == ticker
    ]

    # Plot its closing prices over time
    plt.plot(
        asset_data["Date"],
        asset_data["Close"],
        label=ticker,
        linewidth=1.5
    )

# Add chart title and axis labels
plt.title(
    "Historical Closing Prices of Four Technology Stocks",
    fontsize=15
)

plt.xlabel("Trading Date")
plt.ylabel("Adjusted Closing Price (USD)")

# Display legend and grid
plt.legend()
plt.grid(alpha=0.3)

# Improve date formatting
plt.xticks(rotation=45)

# Adjust layout and display chart
plt.tight_layout()
plt.show()
```


    
![png](output_13_0.png)
    



```python
# ==========================================================
# STEP 14: NORMALISED STOCK PERFORMANCE
# ==========================================================

import matplotlib.pyplot as plt

# Create a figure
plt.figure(figsize=(15, 7))

# Process each stock separately
for ticker in tickers:

    # Filter data for the current stock
    asset_data = eda_data[
        eda_data["Ticker"] == ticker
    ].copy()

    # Sort records chronologically
    asset_data = asset_data.sort_values("Date")

    # Set the first closing price to an index value of 100
    asset_data["Normalised_Price"] = (
        asset_data["Close"] / asset_data["Close"].iloc[0]
    ) * 100

    # Plot normalised performance
    plt.plot(
        asset_data["Date"],
        asset_data["Normalised_Price"],
        label=ticker,
        linewidth=1.5
    )

# Add chart information
plt.title(
    "Normalised Stock Performance (Starting Value = 100)",
    fontsize=15
)

plt.xlabel("Trading Date")
plt.ylabel("Normalised Price Index")

plt.axhline(
    y=100,
    linestyle="--",
    linewidth=1,
    alpha=0.7
)

plt.legend()
plt.grid(alpha=0.3)
plt.xticks(rotation=45)

plt.tight_layout()
plt.show()
```


    
![png](output_14_0.png)
    



```python
# ==========================================================
# STEP 15: DAILY RETURNS DISTRIBUTION
# ==========================================================

import matplotlib.pyplot as plt

# Create a figure
plt.figure(figsize=(12, 6))

# Collect daily returns for each asset
return_series = [
    eda_data.loc[
        eda_data["Ticker"] == ticker,
        "Daily_Return"
    ].dropna()
    for ticker in tickers
]

# Create a boxplot to compare return distributions
plt.boxplot(
    return_series,
    tick_labels=tickers,
    showfliers=False
)

# Add chart title and labels
plt.title(
    "Daily Stock Returns Distribution",
    fontsize=15
)

plt.xlabel("Stock Ticker")
plt.ylabel("Daily Return (%)")

plt.axhline(y=0, linestyle="--", linewidth=1)
plt.grid(axis="y", alpha=0.3)

plt.tight_layout()
plt.show()
```


    
![png](output_15_0.png)
    



```python
# ==========================================================
# STEP 16: TRADING VOLUME ANALYSIS
# ==========================================================

import matplotlib.pyplot as plt

# Create a figure
plt.figure(figsize=(15, 7))

# Plot daily trading volume for each asset
for ticker in tickers:

    # Filter records for the selected stock
    asset_data = eda_data[
        eda_data["Ticker"] == ticker
    ]

    # Plot trading volume
    plt.plot(
        asset_data["Date"],
        asset_data["Volume"],
        label=ticker,
        linewidth=1
    )

# Add chart details
plt.title("Daily Trading Volume Across Four Stocks", fontsize=15)
plt.xlabel("Trading Date")
plt.ylabel("Daily Trading Volume (Shares)")

plt.legend()
plt.grid(alpha=0.3)
plt.xticks(rotation=45)

plt.tight_layout()
plt.show()
```


    
![png](output_16_0.png)
    



```python
# ==========================================================
# STEP 17: AVERAGE TRADING VOLUME BY ASSET
# ==========================================================

# Calculate average and median trading volume
volume_summary = (
    eda_data.groupby("Ticker")["Volume"]
    .agg(["mean", "median", "max"])
    .reset_index()
)

# Rename columns
volume_summary.columns = [
    "Ticker",
    "Average_Volume",
    "Median_Volume",
    "Maximum_Volume"
]

# Display results
print("TRADING VOLUME SUMMARY")

display(volume_summary.round(0))

# Plot average trading volume
plt.figure(figsize=(10, 6))

plt.bar(
    volume_summary["Ticker"],
    volume_summary["Average_Volume"]
)

plt.title("Average Daily Trading Volume by Stock")
plt.xlabel("Stock")
plt.ylabel("Average Daily Volume (Shares)")
plt.grid(axis="y", alpha=0.3)

plt.tight_layout()
plt.show()
```

    TRADING VOLUME SUMMARY
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Ticker</th>
      <th>Average_Volume</th>
      <th>Median_Volume</th>
      <th>Maximum_Volume</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>AAPL</td>
      <td>62482972.0</td>
      <td>54077850.0</td>
      <td>318679900</td>
    </tr>
    <tr>
      <th>1</th>
      <td>AMZN</td>
      <td>53596419.0</td>
      <td>46733650.0</td>
      <td>272662000</td>
    </tr>
    <tr>
      <th>2</th>
      <td>GOOGL</td>
      <td>32551154.0</td>
      <td>29154250.0</td>
      <td>139738300</td>
    </tr>
    <tr>
      <th>3</th>
      <td>MSFT</td>
      <td>26881490.0</td>
      <td>24104450.0</td>
      <td>186201600</td>
    </tr>
  </tbody>
</table>
</div>



    
![png](output_17_2.png)
    



```python
# ==========================================================
# STEP 18: HIGH-VOLUME ACTIVITY DETECTION
# ==========================================================

# Calculate the 95th percentile volume threshold per stock
volume_thresholds = (
    eda_data.groupby("Ticker")["Volume"]
    .quantile(0.95)
    .rename("Volume_Threshold")
)

# Attach the thresholds to each observation
eda_data["Volume_Threshold"] = (
    eda_data["Ticker"].map(volume_thresholds)
)

# Flag observations above the threshold
eda_data["High_Volume_Flag"] = (
    eda_data["Volume"] > eda_data["Volume_Threshold"]
)

# Display the number of high-volume days by asset
high_volume_summary = (
    eda_data.groupby("Ticker")["High_Volume_Flag"]
    .sum()
    .reset_index(name="High_Volume_Days")
)

print("HIGH-VOLUME DAYS BY ASSET")
display(high_volume_summary)

# Display the 10 highest-volume observations
print("\nTOP 10 TRADING VOLUME OBSERVATIONS")

display(
    eda_data[
        ["Date", "Ticker", "Volume", "Volume_Threshold"]
    ]
    .sort_values("Volume", ascending=False)
    .head(10)
)
```

    HIGH-VOLUME DAYS BY ASSET
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Ticker</th>
      <th>High_Volume_Days</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>AAPL</td>
      <td>63</td>
    </tr>
    <tr>
      <th>1</th>
      <td>AMZN</td>
      <td>63</td>
    </tr>
    <tr>
      <th>2</th>
      <td>GOOGL</td>
      <td>63</td>
    </tr>
    <tr>
      <th>3</th>
      <td>MSFT</td>
      <td>63</td>
    </tr>
  </tbody>
</table>
</div>


    
    TOP 10 TRADING VOLUME OBSERVATIONS
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Price</th>
      <th>Date</th>
      <th>Ticker</th>
      <th>Volume</th>
      <th>Volume_Threshold</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>704</th>
      <td>2024-09-20</td>
      <td>AAPL</td>
      <td>318679900</td>
      <td>115631480.0</td>
    </tr>
    <tr>
      <th>1357</th>
      <td>2022-04-29</td>
      <td>AMZN</td>
      <td>272662000</td>
      <td>101277615.0</td>
    </tr>
    <tr>
      <th>1145</th>
      <td>2026-06-26</td>
      <td>AAPL</td>
      <td>261775500</td>
      <td>115631480.0</td>
    </tr>
    <tr>
      <th>1299</th>
      <td>2022-02-04</td>
      <td>AMZN</td>
      <td>253456000</td>
      <td>101277615.0</td>
    </tr>
    <tr>
      <th>2399</th>
      <td>2026-06-26</td>
      <td>AMZN</td>
      <td>248372100</td>
      <td>101277615.0</td>
    </tr>
    <tr>
      <th>641</th>
      <td>2024-06-21</td>
      <td>AAPL</td>
      <td>241805100</td>
      <td>115631480.0</td>
    </tr>
    <tr>
      <th>1298</th>
      <td>2022-02-03</td>
      <td>AMZN</td>
      <td>225532000</td>
      <td>101277615.0</td>
    </tr>
    <tr>
      <th>1483</th>
      <td>2022-10-28</td>
      <td>AMZN</td>
      <td>223133400</td>
      <td>101277615.0</td>
    </tr>
    <tr>
      <th>635</th>
      <td>2024-06-12</td>
      <td>AAPL</td>
      <td>198134300</td>
      <td>115631480.0</td>
    </tr>
    <tr>
      <th>12</th>
      <td>2021-12-17</td>
      <td>AAPL</td>
      <td>195432700</td>
      <td>115631480.0</td>
    </tr>
  </tbody>
</table>
</div>



```python
# ==========================================================
# STEP 19: ASSET PERFORMANCE AND RISK SUMMARY
# ==========================================================

import numpy as np
import pandas as pd

# Store results for all assets
risk_results = []

for ticker in tickers:

    # Extract the asset's records
    asset = eda_data[eda_data["Ticker"] == ticker].copy()

    # Remove missing daily returns
    returns = asset["Daily_Return"].dropna() / 100

    # Calculate cumulative return
    cumulative_return = (
        asset["Close"].iloc[-1] / asset["Close"].iloc[0] - 1
    ) * 100

    # Calculate annualised volatility
    annual_volatility = returns.std() * np.sqrt(252) * 100

    # Calculate annualised average return
    annual_return = returns.mean() * 252 * 100

    # Calculate maximum drawdown
    cumulative_growth = (1 + returns).cumprod()
    running_peak = cumulative_growth.cummax()
    drawdown = (cumulative_growth / running_peak) - 1
    max_drawdown = drawdown.min() * 100

    # Calculate historical daily Value at Risk at 95% confidence
    var_95 = np.percentile(returns, 5) * 100

    # Store results
    risk_results.append({
        "Ticker": ticker,
        "Cumulative_Return_%": cumulative_return,
        "Annualised_Return_%": annual_return,
        "Annualised_Volatility_%": annual_volatility,
        "Maximum_Drawdown_%": max_drawdown,
        "Daily_VaR_95_%": var_95
    })

# Create summary table
risk_summary = pd.DataFrame(risk_results)

print("ASSET PERFORMANCE AND RISK SUMMARY")
display(risk_summary.round(2))
```

    ASSET PERFORMANCE AND RISK SUMMARY
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Ticker</th>
      <th>Cumulative_Return_%</th>
      <th>Annualised_Return_%</th>
      <th>Annualised_Volatility_%</th>
      <th>Maximum_Drawdown_%</th>
      <th>Daily_VaR_95_%</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>AAPL</td>
      <td>120.12</td>
      <td>19.80</td>
      <td>28.08</td>
      <td>-33.36</td>
      <td>-2.71</td>
    </tr>
    <tr>
      <th>1</th>
      <td>MSFT</td>
      <td>53.81</td>
      <td>12.69</td>
      <td>28.49</td>
      <td>-37.04</td>
      <td>-2.71</td>
    </tr>
    <tr>
      <th>2</th>
      <td>AMZN</td>
      <td>50.27</td>
      <td>14.97</td>
      <td>36.91</td>
      <td>-53.55</td>
      <td>-3.42</td>
    </tr>
    <tr>
      <th>3</th>
      <td>GOOGL</td>
      <td>111.25</td>
      <td>20.48</td>
      <td>32.98</td>
      <td>-43.70</td>
      <td>-3.14</td>
    </tr>
  </tbody>
</table>
</div>



```python
# ==========================================================
# STEP 20: ASSET CORRELATION ANALYSIS
# ==========================================================

# Create a table of daily returns
returns_matrix = eda_data.pivot(
    index="Date",
    columns="Ticker",
    values="Daily_Return"
)

# Calculate correlations between assets
correlation_matrix = returns_matrix.corr()

print("DAILY RETURN CORRELATION MATRIX")
display(correlation_matrix.round(3))

# Visualise correlation
import matplotlib.pyplot as plt

plt.figure(figsize=(9, 7))

plt.imshow(
    correlation_matrix,
    cmap="coolwarm",
    vmin=-1,
    vmax=1
)

plt.colorbar(label="Correlation")

plt.xticks(
    range(len(tickers)),
    tickers
)

plt.yticks(
    range(len(tickers)),
    tickers
)

# Display correlation values inside the chart
for i in range(len(tickers)):
    for j in range(len(tickers)):
        plt.text(
            j, i,
            f"{correlation_matrix.iloc[i, j]:.2f}",
            ha="center",
            va="center"
        )

plt.title("Correlation Between Daily Stock Returns")
plt.tight_layout()
plt.show()
```

    DAILY RETURN CORRELATION MATRIX
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Ticker</th>
      <th>AAPL</th>
      <th>AMZN</th>
      <th>GOOGL</th>
      <th>MSFT</th>
    </tr>
    <tr>
      <th>Ticker</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>AAPL</th>
      <td>1.000</td>
      <td>0.482</td>
      <td>0.498</td>
      <td>0.530</td>
    </tr>
    <tr>
      <th>AMZN</th>
      <td>0.482</td>
      <td>1.000</td>
      <td>0.622</td>
      <td>0.612</td>
    </tr>
    <tr>
      <th>GOOGL</th>
      <td>0.498</td>
      <td>0.622</td>
      <td>1.000</td>
      <td>0.528</td>
    </tr>
    <tr>
      <th>MSFT</th>
      <td>0.530</td>
      <td>0.612</td>
      <td>0.528</td>
      <td>1.000</td>
    </tr>
  </tbody>
</table>
</div>



    
![png](output_20_2.png)
    



```python
# ==========================================================
# STEP 21: RISK COMPARISON VISUALISATION
# ==========================================================

# Plot annualised volatility
plt.figure(figsize=(10, 6))

plt.bar(
    risk_summary["Ticker"],
    risk_summary["Annualised_Volatility_%"]
)

plt.title("Annualised Historical Volatility by Asset")
plt.xlabel("Stock")
plt.ylabel("Annualised Volatility (%)")
plt.grid(axis="y", alpha=0.3)

plt.tight_layout()
plt.show()

# Plot maximum drawdown
plt.figure(figsize=(10, 6))

plt.bar(
    risk_summary["Ticker"],
    risk_summary["Maximum_Drawdown_%"]
)

plt.title("Maximum Historical Drawdown by Asset")
plt.xlabel("Stock")
plt.ylabel("Maximum Drawdown (%)")
plt.grid(axis="y", alpha=0.3)

plt.tight_layout()
plt.show()
```


    
![png](output_21_0.png)
    



    
![png](output_21_1.png)
    



```python

```


```python
# ==========================================================
# STEP 22: SAVE EDA OUTPUTS
# ==========================================================

# Save the enhanced dataset
eda_data.to_csv(
    DATA_DIR / "financial_eda_dataset.csv",
    index=False
)

# Save the risk summary
risk_summary.to_csv(
    DATA_DIR / "asset_risk_summary.csv",
    index=False
)

# Save the correlation matrix
correlation_matrix.to_csv(
    DATA_DIR / "asset_correlation_matrix.csv"
)

# Save volume summary
volume_summary.to_csv(
    DATA_DIR / "trading_volume_summary.csv",
    index=False
)

# Save high-volume observations
high_volume_data = eda_data[
    eda_data["High_Volume_Flag"]
].copy()

high_volume_data.to_csv(
    DATA_DIR / "high_volume_observations.csv",
    index=False
)

print("EDA EXPORT COMPLETED")

print("\nFILES SAVED:")
for filename in [
    "financial_eda_dataset.csv",
    "asset_risk_summary.csv",
    "asset_correlation_matrix.csv",
    "trading_volume_summary.csv",
    "high_volume_observations.csv"
]:
    print("-", filename)
```

    EDA EXPORT COMPLETED
    
    FILES SAVED:
    - financial_eda_dataset.csv
    - asset_risk_summary.csv
    - asset_correlation_matrix.csv
    - trading_volume_summary.csv
    - high_volume_observations.csv
    


```python

```
