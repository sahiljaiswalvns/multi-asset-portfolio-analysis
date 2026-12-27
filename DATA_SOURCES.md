# Data Sources and Validation Log

## Series

| Asset | File | Column used | Meaning | Source and provenance |
|---|---|---|---|---|
| Equity | `data/NIFTY50_TRI_2014-12-01_to_2025-12-31.csv` | `Total Returns Index` | NIFTY 50 price change plus reinvested dividends | Nifty Indices historical data merged from yearly downloads |
| Government securities | `data/NIFTY_Composite_GSec_TRI_2014-12-01_to_2025-12-31.csv` | `Close` | Closing level of the NIFTY Composite G-Sec total-return index; not a single bond clean price | Dec 2014-Dec 2017 from an NSE historical-data source because Nifty Indices history began later; Jan 2018-Dec 2025 from Nifty Indices |
| Gold | `data/GoldBeES_NAV_2014-12-01_to_2025-12-31.csv` | `NAV_adjusted_split` | Nippon India ETF Gold BeES NAV adjusted for the Dec 2019 unit split | AMFI NAV history; ISIN INF204KB17I5; early period under predecessor R*Shares Gold ETF name |

## Coverage

- Daily raw data: 1 December 2014 to 31 December 2025.
- Month-end panel: 133 observations, December 2014 to December 2025.
- Monthly returns: 132 observations, January 2015 to December 2025.
- Month-end value is each asset's last available observation in that month.

## Validation performed

The notebook asserts, for each raw series:

- no missing dates or values;
- no duplicate dates;
- no zero or negative values;
- dates sorted ascending.

It also reports row counts, coverage and largest absolute daily move in `outputs/data_validation.csv`. The G-Sec splice was checked for continuity around 29 Dec 2017 to 1 Jan 2018. Gold pre-split NAV was divided by 100 to create `NAV_adjusted_split`.

## Limitations

- Historical index/NAV data may be revised by providers.
- The G-Sec early segment comes from a different historical source, so splice risk cannot be eliminated completely.
- Gold BeES NAV is not spot gold and includes fund-level effects.
- Index returns are not directly investable without tracking error, costs and taxes.
