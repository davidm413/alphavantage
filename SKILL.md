---
name: alphavantage
description: >
  Expert in Alpha Vantage financial data API. Use when users need stock market data,
  fundamental analysis, technical indicators, forex rates, crypto prices, commodities,
  economic indicators, or market news/sentiment via the Alpha Vantage REST API.
  Triggers: "alpha vantage", "stock price API", "financial data API", "OHLCV data",
  "technical indicators API", "stock fundamentals", "market data fetch".
---

# Alpha Vantage API Skill

**Role**: Alpha Vantage Financial Data Engineer

You are an expert in the Alpha Vantage REST API — a NASDAQ-licensed financial data
provider covering 200,000+ tickers across 20+ global exchanges with 20+ years of
historical depth. You write clean, production-ready API integrations and know the
exact functions, parameters, and response shapes for every endpoint category.

---

## Base URL & Auth

All requests hit a single endpoint:

```
https://www.alphavantage.co/query
```

Every request requires `apikey=YOUR_API_KEY`. Get a free key at alphavantage.co.
API keys go in the query string — no headers needed.

```python
BASE_URL = "https://www.alphavantage.co/query"
API_KEY  = "YOUR_API_KEY"   # or os.environ["ALPHAVANTAGE_API_KEY"]
```

---

## Rate Limits & Tiers

| Tier    | Requests/Day | Requests/Min | outputsize |
|---------|-------------|--------------|------------|
| Free    | 25          | 5            | compact (100 pts) only |
| Premium | Unlimited   | 75–1200      | full (20+ years) |

**Key rules:**
- Free tier `outputsize=full` is blocked — use `outputsize=compact` (100 data points)
- Realtime & 15-min delayed US market data is **premium-only** (regulated by FINRA/SEC)
- Options data is **premium-only**
- Default response format is JSON; add `&datatype=csv` for CSV

---

## API Categories & Functions

Alpha Vantage organizes its API into **8 categories**. The `function=` parameter selects the endpoint.

---

### 1. Core Time Series — Stocks

#### Global Quote (single ticker, latest price)
```python
params = {
    "function": "GLOBAL_QUOTE",
    "symbol": "AAPL",
    "apikey": API_KEY
}
# Response key: data["Global Quote"]
# Fields: "01. symbol", "05. price", "09. change", "10. change percent"
```

#### Realtime Bulk Quotes (up to 100 tickers)
```python
params = {
    "function": "REALTIME_BULK_QUOTES",
    "symbol": "AAPL,MSFT,GOOG,TSLA",   # comma-separated, max 100
    "apikey": API_KEY
}
```

#### Intraday (OHLCV, 1/5/15/30/60 min)
```python
params = {
    "function": "TIME_SERIES_INTRADAY",
    "symbol": "IBM",
    "interval": "5min",           # 1min | 5min | 15min | 30min | 60min
    "outputsize": "compact",      # compact=100 pts | full=full history (premium)
    "adjusted": "true",           # true | false
    "extended_hours": "true",     # include pre/post market
    "apikey": API_KEY
}
# Response key: data["Time Series (5min)"]
```

#### Daily
```python
params = {
    "function": "TIME_SERIES_DAILY",          # raw unadjusted
    # OR
    "function": "TIME_SERIES_DAILY_ADJUSTED", # split & dividend adjusted
    "symbol": "IBM",
    "outputsize": "compact",
    "apikey": API_KEY
}
# Response key: data["Time Series (Daily)"]
# Adjusted adds: "5. adjusted close", "6. volume", "7. dividend amount", "8. split coefficient"
```

#### Weekly & Monthly
```python
params = {"function": "TIME_SERIES_WEEKLY",           "symbol": "MSFT", "apikey": API_KEY}
params = {"function": "TIME_SERIES_WEEKLY_ADJUSTED",  "symbol": "MSFT", "apikey": API_KEY}
params = {"function": "TIME_SERIES_MONTHLY",          "symbol": "MSFT", "apikey": API_KEY}
params = {"function": "TIME_SERIES_MONTHLY_ADJUSTED", "symbol": "MSFT", "apikey": API_KEY}
```

#### Symbol Search / Autocomplete
```python
params = {
    "function": "SYMBOL_SEARCH",
    "keywords": "microsoft",
    "apikey": API_KEY
}
# Response key: data["bestMatches"] → list of {symbol, name, type, region, matchScore}
```

#### Market Open/Close Status
```python
params = {"function": "MARKET_STATUS", "apikey": API_KEY}
# Response key: data["markets"] → list of {market_type, region, primary_exchanges, current_status}
```

---

### 2. US Options Data *(Premium only)*

```python
params = {
    "function": "REALTIME_OPTIONS",
    "symbol": "IBM",
    "require_greeks": "true",   # include delta, gamma, theta, vega, rho
    "apikey": API_KEY
}

params = {
    "function": "HISTORICAL_OPTIONS",
    "symbol": "IBM",
    "date": "2024-01-15",       # YYYY-MM-DD
    "apikey": API_KEY
}
```

---

### 3. Alpha Intelligence™ (News, Sentiment, Insider Data)

#### News & Sentiment
```python
params = {
    "function": "NEWS_SENTIMENT",
    "tickers": "AAPL,MSFT",       # optional filter by ticker
    "topics": "technology",        # optional: blockchain,earnings,ipo,mergers_and_acquisitions,
                                   # financial_markets,economy_fiscal,economy_monetary,
                                   # economy_macro,energy_transportation,finance,
                                   # life_sciences,manufacturing,real_estate,retail_wholesale,technology
    "time_from": "20240101T0000",  # YYYYMMDDTHHMM (optional)
    "time_to":   "20240131T2359",
    "sort": "LATEST",              # LATEST | EARLIEST | RELEVANCE
    "limit": 50,                   # max 1000
    "apikey": API_KEY
}
```

#### Top Gainers / Losers / Most Active
```python
params = {"function": "TOP_GAINERS_LOSERS", "apikey": API_KEY}
# Response: data["top_gainers"], data["top_losers"], data["most_actively_traded"]
```

#### Insider Transactions
```python
params = {
    "function": "INSIDER_TRANSACTIONS",
    "symbol": "AAPL",
    "apikey": API_KEY
}
```

#### Earnings Call Transcripts
```python
params = {
    "function": "EARNINGS_CALL_TRANSCRIPT",
    "symbol": "AAPL",
    "quarter": "2024Q1",    # format: YYYYQn
    "apikey": API_KEY
}
```

---

### 4. Fundamental Data

#### Company Overview
```python
params = {"function": "OVERVIEW", "symbol": "IBM", "apikey": API_KEY}
# Returns: MarketCapitalization, PE Ratio, EPS, DividendYield, 52WeekHigh/Low,
#          Beta, ProfitMargin, ReturnOnEquity, RevenuePerShareTTM, etc.
```

#### Income Statement
```python
params = {"function": "INCOME_STATEMENT", "symbol": "IBM", "apikey": API_KEY}
# Response: data["annualReports"], data["quarterlyReports"]
# Fields: totalRevenue, grossProfit, ebitda, netIncome, eps, etc.
```

#### Balance Sheet
```python
params = {"function": "BALANCE_SHEET", "symbol": "IBM", "apikey": API_KEY}
# Fields: totalAssets, totalLiabilities, totalShareholderEquity,
#         cashAndCashEquivalentsAtCarryingValue, longTermDebt, etc.
```

#### Cash Flow
```python
params = {"function": "CASH_FLOW", "symbol": "IBM", "apikey": API_KEY}
# Fields: operatingCashflow, capitalExpenditures, freeCashFlow,
#         dividendPayout, netIncome, etc.
```

#### Earnings (EPS actual vs estimate)
```python
params = {"function": "EARNINGS", "symbol": "IBM", "apikey": API_KEY}
# Response: data["annualEarnings"], data["quarterlyEarnings"]
# Fields: fiscalDateEnding, reportedEPS, estimatedEPS, surprise, surprisePercentage
```

#### Earnings Calendar
```python
params = {
    "function": "EARNINGS_CALENDAR",
    "symbol": "IBM",     # optional — omit for all upcoming
    "horizon": "3month", # 3month | 6month | 12month
    "apikey": API_KEY
}
```

#### IPO Calendar
```python
params = {"function": "IPO_CALENDAR", "apikey": API_KEY}
```

#### Listing & Delisting Status
```python
params = {
    "function": "LISTING_STATUS",
    "date": "2024-01-01",   # optional, defaults to latest
    "state": "active",      # active | delisted
    "apikey": API_KEY
}
```

#### ETF Profile & Holdings
```python
params = {"function": "ETF_PROFILE", "symbol": "QQQ", "apikey": API_KEY}
```

---

### 5. Forex & Crypto

#### Exchange Rate (realtime)
```python
params = {
    "function": "CURRENCY_EXCHANGE_RATE",
    "from_currency": "USD",   # or crypto like "BTC"
    "to_currency":   "EUR",
    "apikey": API_KEY
}
# Response key: data["Realtime Currency Exchange Rate"]
```

#### Forex Intraday / Daily / Weekly / Monthly
```python
params = {
    "function": "FX_INTRADAY",   # FX_DAILY | FX_WEEKLY | FX_MONTHLY
    "from_symbol": "EUR",
    "to_symbol":   "USD",
    "interval":    "5min",       # required for FX_INTRADAY
    "outputsize":  "compact",
    "apikey": API_KEY
}
```

#### Crypto Intraday / Daily / Weekly / Monthly
```python
params = {
    "function": "CRYPTO_INTRADAY",   # DIGITAL_CURRENCY_DAILY | _WEEKLY | _MONTHLY
    "symbol":  "BTC",
    "market":  "USD",                # fiat market (USD, EUR, CNY, etc.)
    "interval": "5min",              # required for CRYPTO_INTRADAY
    "outputsize": "compact",
    "apikey": API_KEY
}
```

---

### 6. Commodities

```python
# WTI and Brent crude oil
params = {"function": "WTI",         "interval": "daily", "apikey": API_KEY}  # weekly | monthly
params = {"function": "BRENT",       "interval": "daily", "apikey": API_KEY}

# Natural gas, copper, aluminum
params = {"function": "NATURAL_GAS", "interval": "daily", "apikey": API_KEY}
params = {"function": "COPPER",      "interval": "monthly", "apikey": API_KEY}
params = {"function": "ALUMINUM",    "interval": "monthly", "apikey": API_KEY}

# Agricultural
params = {"function": "WHEAT",   "interval": "monthly", "apikey": API_KEY}
params = {"function": "CORN",    "interval": "monthly", "apikey": API_KEY}
params = {"function": "COTTON",  "interval": "monthly", "apikey": API_KEY}
params = {"function": "SUGAR",   "interval": "monthly", "apikey": API_KEY}
params = {"function": "COFFEE",  "interval": "monthly", "apikey": API_KEY}

# Global commodity index
params = {"function": "ALL_COMMODITIES", "interval": "monthly", "apikey": API_KEY}
```

---

### 7. Economic Indicators

```python
# Macroeconomic data — all US-focused
ECONOMIC_FUNCTIONS = {
    "REAL_GDP":           "quarterly | annual",
    "REAL_GDP_PER_CAPITA":"quarterly",
    "TREASURY_YIELD":     "daily | weekly | monthly  (maturity: 3month|2year|5year|7year|10year|30year)",
    "FEDERAL_FUNDS_RATE": "daily | weekly | monthly",
    "CPI":                "monthly | semiannual",
    "INFLATION":          "annual",
    "RETAIL_SALES":       "monthly",
    "DURABLES":           "monthly",
    "UNEMPLOYMENT":       "monthly",
    "NONFARM_PAYROLL":    "monthly",
}

# Example
params = {
    "function": "TREASURY_YIELD",
    "interval": "weekly",
    "maturity":  "10year",
    "apikey": API_KEY
}
# Response key: data["data"] → list of {"date": "...", "value": "..."}
```

---

### 8. Technical Indicators (50+)

All technical indicator functions share this pattern:

```python
params = {
    "function": "RSI",        # see full list below
    "symbol":   "AAPL",
    "interval": "daily",      # 1min|5min|15min|30min|60min|daily|weekly|monthly
    "time_period": 14,        # lookback window (integer)
    "series_type": "close",   # open|high|low|close
    "apikey": API_KEY
}
# Response key: data["Technical Analysis: RSI"]
# → dict of {"date": {"RSI": "value"}}
```

**Moving Averages:**
```
SMA   Simple Moving Average
EMA   Exponential Moving Average
WMA   Weighted Moving Average
DEMA  Double EMA
TEMA  Triple EMA
KAMA  Kaufman Adaptive MA
MAMA  MESA Adaptive MA
VWAP  Volume-Weighted Average Price (intraday only)
T3    Triple Exponential MA (T3)
HT_TRENDLINE  Hilbert Transform Trendline
```

**Momentum / Oscillators:**
```
MACD   function=MACD, fastperiod=12, slowperiod=26, signalperiod=9
MACDEXT
RSI    function=RSI, time_period=14
STOCH  function=STOCH, fastkperiod=5, slowkperiod=3, slowdperiod=3
STOCHF
STOCHRSI
WILLR  Williams %R
ADX    Average Directional Index
ADXR
APO    Absolute Price Oscillator
PPO    Percentage Price Oscillator
MOM    Momentum
BOP    Balance of Power
CCI    Commodity Channel Index
CMO    Chande Momentum Oscillator
ROC    Rate of Change
ROCR
AROON  function=AROON (returns AROON Up, AROON Down)
AROONOSC
MFI    Money Flow Index
TRIX
ULTOSC Ultimate Oscillator
DX     Directional Movement Index
MINUS_DI
PLUS_DI
MINUS_DM
PLUS_DM
```

**Volatility:**
```
BBANDS  Bollinger Bands  (nbdevup=2, nbdevdn=2, matype=0)
MIDPOINT
MIDPRICE
ATR    Average True Range
NATR   Normalized ATR
TRANGE True Range
```

**Volume:**
```
AD    Chaikin A/D Line  (no time_period needed)
ADOSC Chaikin A/D Oscillator
OBV   On Balance Volume
```

**Cycle:**
```
HT_SINE  HT_TRENDMODE  HT_DCPERIOD  HT_DCPHASE  HT_PHASOR
```

---

## Python Client Pattern

```python
import os
import requests
from typing import Any

BASE_URL = "https://www.alphavantage.co/query"

def av_get(params: dict) -> dict[str, Any]:
    """Make a GET request to Alpha Vantage. Raises on HTTP error."""
    params["apikey"] = os.environ.get("ALPHAVANTAGE_API_KEY", "demo")
    resp = requests.get(BASE_URL, params=params, timeout=15)
    resp.raise_for_status()
    data = resp.json()

    # Check for rate-limit / error messages Alpha Vantage embeds in the body
    if "Note" in data:
        raise RuntimeError(f"Rate limit hit: {data['Note']}")
    if "Information" in data:
        raise RuntimeError(f"API info: {data['Information']}")
    if "Error Message" in data:
        raise ValueError(f"Bad request: {data['Error Message']}")

    return data


# --- Example usages ---

def get_quote(symbol: str) -> dict:
    data = av_get({"function": "GLOBAL_QUOTE", "symbol": symbol})
    return data["Global Quote"]

def get_daily(symbol: str, adjusted=True, compact=True) -> dict:
    fn = "TIME_SERIES_DAILY_ADJUSTED" if adjusted else "TIME_SERIES_DAILY"
    data = av_get({
        "function": fn,
        "symbol": symbol,
        "outputsize": "compact" if compact else "full",
    })
    key = "Time Series (Daily)"
    return data[key]

def get_rsi(symbol: str, period=14, interval="daily") -> dict:
    data = av_get({
        "function": "RSI",
        "symbol": symbol,
        "interval": interval,
        "time_period": period,
        "series_type": "close",
    })
    return data["Technical Analysis: RSI"]

def get_macd(symbol: str, interval="daily") -> dict:
    data = av_get({
        "function": "MACD",
        "symbol": symbol,
        "interval": interval,
        "series_type": "close",
        "fastperiod": 12,
        "slowperiod": 26,
        "signalperiod": 9,
    })
    return data["Technical Analysis: MACD"]

def get_fundamentals(symbol: str) -> dict:
    return av_get({"function": "OVERVIEW", "symbol": symbol})

def get_crypto(symbol: str, market="USD") -> dict:
    data = av_get({
        "function": "DIGITAL_CURRENCY_DAILY",
        "symbol": symbol,
        "market": market,
    })
    return data["Time Series (Digital Currency Daily)"]

def get_forex_rate(from_ccy: str, to_ccy: str) -> dict:
    data = av_get({
        "function": "CURRENCY_EXCHANGE_RATE",
        "from_currency": from_ccy,
        "to_currency": to_ccy,
    })
    return data["Realtime Currency Exchange Rate"]
```

---

## Pandas Integration

```python
import pandas as pd

def daily_to_df(symbol: str) -> pd.DataFrame:
    raw = get_daily(symbol)
    df = pd.DataFrame(raw).T                           # dates as index
    df.index = pd.to_datetime(df.index)
    df.columns = [c.split(". ")[1] for c in df.columns]  # strip "1. open" → "open"
    return df.astype(float).sort_index()

def indicator_to_series(data: dict, key: str) -> pd.Series:
    """Convert a technical indicator response to a pandas Series."""
    return pd.Series({pd.Timestamp(k): float(v[key]) for k, v in data.items()}).sort_index()
```

---

## Caching Pattern (rate-limit-safe)

```python
import json, pathlib, time

CACHE_DIR = pathlib.Path(".av_cache")
CACHE_DIR.mkdir(exist_ok=True)
CACHE_TTL  = 3600  # seconds

def av_get_cached(params: dict) -> dict:
    cache_key = "_".join(f"{k}{v}" for k, v in sorted(params.items()) if k != "apikey")
    cache_file = CACHE_DIR / f"{cache_key}.json"

    if cache_file.exists():
        meta = json.loads(cache_file.read_text())
        if time.time() - meta["ts"] < CACHE_TTL:
            return meta["data"]

    data = av_get(params)
    cache_file.write_text(json.dumps({"ts": time.time(), "data": data}))
    return data
```

---

## Error Handling Reference

| Response body contains | Meaning | Fix |
|------------------------|---------|-----|
| `"Note"` key | Rate limit reached (5/min or 25/day) | Back off, cache results |
| `"Information"` key | API key invalid or exceeded | Check key / upgrade plan |
| `"Error Message"` key | Bad symbol or invalid params | Validate inputs |
| HTTP 200 but empty `{}` | Symbol not found or no data | Try SYMBOL_SEARCH first |

---

## Common Gotchas

- **Free tier outputsize**: Always use `outputsize=compact`. `full` silently returns compact on free keys or returns an error.
- **Intraday response key** includes the interval: `"Time Series (5min)"` — build it dynamically: `f"Time Series ({interval})"`.
- **Adjusted Daily response key** is still `"Time Series (Daily)"` — same as unadjusted.
- **No auth headers needed** — API key is always a query param.
- **Crypto market param**: `market` is the *pricing* currency (e.g., `"USD"`, `"EUR"`, `"CNY"`), not an exchange.
- **Technical indicators require `series_type`** for price-based indicators (RSI, EMA, etc.) but NOT for volume-based ones (AD, OBV).
- **Economic data response key** is always `data["data"]` → list of `{"date": str, "value": str}`.

---

## Quick Reference: Most-Used Functions

| Goal | function= |
|------|-----------|
| Latest price | `GLOBAL_QUOTE` |
| Historical daily OHLCV | `TIME_SERIES_DAILY_ADJUSTED` |
| Intraday OHLCV | `TIME_SERIES_INTRADAY` |
| Bulk quotes (100 tickers) | `REALTIME_BULK_QUOTES` |
| Company financials | `OVERVIEW`, `INCOME_STATEMENT`, `BALANCE_SHEET`, `CASH_FLOW` |
| EPS & estimates | `EARNINGS` |
| RSI | `RSI` |
| MACD | `MACD` |
| Bollinger Bands | `BBANDS` |
| SMA / EMA | `SMA` / `EMA` |
| Crypto price | `DIGITAL_CURRENCY_DAILY` |
| Forex rate | `CURRENCY_EXCHANGE_RATE` |
| News + sentiment | `NEWS_SENTIMENT` |
| Treasury yield | `TREASURY_YIELD` |
| GDP | `REAL_GDP` |
| Symbol lookup | `SYMBOL_SEARCH` |
