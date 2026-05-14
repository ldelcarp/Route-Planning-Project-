# Product Requirements Document
## United Airlines Route Intelligence Dashboard
**Version:** 1.0  
**Author:** Luciano  
**Date:** May 2026  
**Status:** Draft

---

## 1. Overview

### 1.1 Problem Statement

United Airlines network planners face a core challenge: deciding which routes to add, cut, resize, or reprice requires synthesizing massive, disparate datasets across demand history, operational costs, competitor behavior, and macroeconomic signals. Current internal tools are either locked behind proprietary systems or require manual data pulls from BTS and external APIs. There is no lightweight, open-architecture tool that lets a planner interactively model a route's demand forecast, profitability estimate, and sensitivity to external shocks in one place.

### 1.2 Solution

A web-based Route Intelligence Dashboard that ingests public BTS T-100 Domestic Segment data, applies a multi-variable linear regression model to forecast passenger demand, and visualizes profitability estimates at the route level. The tool includes an animated interactive globe, filterable route search, scenario modeling for external factors, and side-by-side route comparison.

### 1.3 Target Audience

- United Airlines Network Planning analysts
- Operations Research / IOE practitioners
- Recruiting-facing portfolio demonstration for roles in Network Planning, Resource Planning, and Tech Ops

---

## 2. Goals and Success Metrics

| Goal | Metric |
|------|--------|
| Demonstrate working demand forecast | R² > 0.70 on held-out test set |
| Render animated route map | Flight animation loads in < 2 seconds |
| Return route profitability estimate | Estimate visible within 3 seconds of route selection |
| Scraper refreshes BTS data on demand | Full scrape and DB update completes in < 60 seconds |
| External factor scenario updates model output live | Regression recalculates in < 1 second |

---

## 3. Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, Recharts, Mapbox GL JS or Deck.gl (globe + flight animation) |
| Backend | Python, FastAPI |
| Database | PostgreSQL (Railway) |
| ML / Data | pandas, scikit-learn (LinearRegression, Ridge), statsmodels |
| Scraper | Python, BeautifulSoup / requests / BTS direct CSV API |
| Deployment | Vercel (frontend), Railway (backend + DB) |
| Airport Data | OurAirports open dataset (CSV: IATA code, name, city, country, lat, lon) |

---

## 4. Data Sources

### 4.1 Primary: BTS T-100 Domestic Segment Data

- **URL:** https://www.transtats.bts.gov/Fields.asp?gnoyr_VQ=FMF
- **Format:** CSV, downloadable by month/year/carrier
- **Key fields:** ORIGIN, DEST, PASSENGERS, SEATS, FREIGHT, MAIL, DISTANCE, MONTH, YEAR, CARRIER
- **Volume:** ~500K rows per year for all carriers; ~80K for United specifically
- **Update cadence:** Monthly (2-3 month lag)
- **How it loads:** Backend scraper downloads CSV files per year, parses into PostgreSQL `flights` table

### 4.2 Airport Coordinates: OurAirports

- **URL:** https://ourairports.com/data/airports.csv
- **Key fields:** ident (IATA), name, municipality, iso_country, latitude_deg, longitude_deg, type
- **Use:** Powers the animated globe and route path rendering
- **Update cadence:** Static; re-pull annually
- **Notes:** Filter to `type = large_airport` and `scheduled_service = yes` for United-relevant airports

### 4.3 External Factor Data (for regression predictors)

| Factor | Source | URL / API |
|--------|--------|-----------|
| Jet fuel price index | EIA (Energy Information Administration) | https://www.eia.gov/petroleum/gasdiesel/ |
| US GDP quarterly index | FRED (Federal Reserve Economic Data) | https://fred.stlouisfed.org/series/GDP |
| Consumer Confidence Index | FRED | https://fred.stlouisfed.org/series/UMCSENT |
| Monthly US CPI | FRED | https://fred.stlouisfed.org/series/CPIAUCSL |

All FRED data is available via free API (`https://api.stlouisfed.org/fred/series/observations`).

### 4.4 Profitability Cost Assumptions

The following cost benchmarks come from BTS Form 41 Schedule P-5.2 (publicly available) and IATA cost indices:

| Cost Item | Benchmark | Source |
|-----------|-----------|--------|
| Fuel cost per gallon | ~$2.80-3.20 (2024 avg) | EIA / IATA |
| Fuel burn (per seat per 1000 mi) | ~5-6 gallons | FAA performance data |
| Crew cost per block hour | ~$400-600 | BTS Form 41 P-5.2 |
| Airport landing fee (avg) | ~$500-2000 per landing | Airport authority data |
| Aircraft ownership/lease (per block hour) | ~$1500-3000 | BTS Form 41 |
| Average fare per passenger (domestic) | ~$290-340 (2024) | BTS DB1B Market data |

**Better estimation approach:** A web scraper targeting BTS Form 41 Schedule P-5.2 returns carrier-specific operating cost breakdowns by cost category per available seat mile (CASM). This is the standard industry metric. The backend will scrape and store CASM by carrier and quarter, then apply it per route based on distance and seat capacity.

---

## 5. Regression Model Specification

### 5.1 Target Variable

`PASSENGERS_MONTHLY` — total passengers on a given origin-destination pair for a given carrier and month

### 5.2 Predictors

#### Core Predictors (from BTS data)

| Predictor | Type | Encoding |
|-----------|------|----------|
| Month (1-12) | Cyclical | sin/cos encoding to capture seasonality |
| Year | Continuous | Integer |
| Route distance (miles) | Continuous | From OurAirports haversine calculation |
| Is hub route | Binary | 1 if origin or destination is a United hub |
| Seats available | Continuous | From BTS SEATS field |

#### Research-Backed External Predictors

The following three additional predictors are supported by published research:

**1. Jet Fuel Price Index**
Load factor and fuel cost together explain ~75% of variation in airline profitability (Western Michigan University, Honors Thesis, aviation profitability regression study). Fuel price affects both operating cost and fare pricing decisions, which in turn shifts passenger demand elasticity. Source: BTS Form 41; EIA weekly retail prices.

**2. Consumer Confidence Index (CCI)**
IATA's 20-Year Passenger Forecast cites consumer spending and employment as primary near-term demand drivers. The CCI (University of Michigan Sentiment Survey, via FRED) is a leading indicator of discretionary travel spending. A 10-point drop in CCI correlates historically with 1-3% demand softening on leisure routes. Source: IATA Economic Performance Report 2024; FRED UMCSENT series.

**3. GDP Growth Rate (quarterly, YoY)**
GDP is described by IATA as "the traditional driver of airline economics." Historically, airline revenue passenger kilometers (RPKs) grow at approximately 1.5-2x the rate of GDP growth globally. For domestic US routes, this relationship is somewhat weaker but remains statistically significant. Source: IATA Airline Profitability Stabilizes 2025 report; Frontiers in AI passenger demand forecasting study (2024).

#### Optional Predictors (user-addable via UI)

| Predictor | Quantification Method |
|-----------|-----------------------|
| New competitor entry on route | Binary flag (0/1) added by user |
| Major event at destination (conference, Olympics) | Binary flag for affected months |
| COVID / pandemic shock period | Binary flag (historical backtesting) |
| New aircraft type deployment | Categorical (narrow/widebody) encoded as dummy variable |
| Airspace restriction / geopolitical disruption | Severity score 1-5, user-entered |

**Note on qualitative-to-quantitative encoding:** You do not need Markov chains or probability distributions for this. Qualitative factors become binary flags (0/1) or ordinal scores (1-5) added as columns in the regression design matrix X. The model returns a coefficient for each: positive means demand increases, negative means it falls. Magnitude of the coefficient tells you how much. This is clean, explainable, and directly maps to what you covered in IOE 373.

**Markov chains as a future extension:** A Markov model is better suited for modeling route lifecycle states (e.g., "new route" → "growing" → "mature" → "at risk" → "suspended"). This is a natural v2 feature for the route health panel.

### 5.3 Model Architecture

- **Base model:** OLS Linear Regression (scikit-learn `LinearRegression`)
- **Validation:** 80/20 train/test split, report R², RMSE, and MAE on held-out data
- **Feature importance:** Display standardized coefficients (beta coefficients) so all predictors are on the same scale and directly comparable
- **Confidence intervals:** Use statsmodels `OLS` to return 95% CI on predictions
- **Optimal timing output:** After fitting, the model evaluates all 12 months at fixed route/external conditions and returns the month(s) with the highest predicted demand and lowest cost per seat

---

## 6. Feature Specifications

### 6.1 Animated Route Map (Globe)

**Description:** An interactive 3D globe rendered via Mapbox GL JS or Deck.gl. All United Airlines airports (sourced from OurAirports CSV, filtered to United's ~391 served airports) appear as dots. When a user selects a route, an animated plane icon travels along a great-circle arc from origin to destination.

**Animation details:**
- Dashed arc line renders first, showing the full route path
- Plane icon animates along the arc at a speed proportional to actual flight time
- A countdown timer in the top-right starts from the scheduled flight duration and counts down as the plane moves
- On arrival, the destination marker pulses

**Airport data file needed:**
The OurAirports `airports.csv` file (free, public domain) covers every airport worldwide with IATA code, city, country, latitude, and longitude. The backend filters this to United's active routes by cross-referencing IATA codes present in the BTS T-100 dataset. No manual airport list required.

**User controls:**
- Click any airport dot to see all routes from that origin
- Click a destination to confirm the route pair and load all other modules

### 6.2 Route Search and Filters

**Search input:** Autocomplete on airport name or IATA code (e.g., "ORD" or "Chicago O'Hare")

**Available filters:**

| Filter | Type | Description |
|--------|------|-------------|
| Most profitable months | Date range selector | Ranks months by predicted revenue per seat |
| Hub status | Toggle | Show only routes where origin or destination is a United hub (ORD, EWR, IAH, DEN, SFO, LAX, IAD, CLE) |
| Seasonality pattern | Dropdown | Peak summer, peak winter, year-round, leisure, business |
| Competitor intensity | Slider 1-5 | Number of competing non-stop carriers on route |
| Load factor threshold | Slider | Filter to routes above a minimum historical load factor |
| Distance band | Range | Short-haul (<500 mi), medium (500-1500 mi), long (>1500 mi) |

### 6.3 Historical Demand Charts

**Chart types:**
- Line chart: monthly passengers over time for selected route (up to 10 years of history)
- Bar chart: year-over-year comparison by month
- Heatmap: demand intensity by month and year (useful for spotting seasonality)

**Filters on historical view:**
- Date range (by month/year)
- Direction (bidirectional or one-way)
- Compare up to 3 routes on the same chart

### 6.4 Regression Model Panel

**Displayed after route selection:**

- Scatter plot with regression line: actual passengers (x) vs predicted passengers (y)
- Coefficient table: each predictor with its standardized beta coefficient, p-value, and a plain-English interpretation (e.g., "A 10-point drop in Consumer Confidence reduces predicted monthly passengers by ~2,400")
- R², RMSE, MAE displayed prominently
- Prediction band: 12-month forward forecast with 95% confidence interval shaded
- Optimal window callout: highlights the 1-3 month window with highest predicted demand and best projected revenue per seat

### 6.5 External Factor Scenario Builder

**Description:** A sidebar panel where users add new external variables and immediately see how they shift the regression forecast.

**Workflow:**
1. User clicks "Add Factor"
2. Selects from a dropdown of pre-built factors (fuel price spike, recession flag, new competitor, major event) or enters a custom factor name
3. Enters a value (binary 0/1, ordinal 1-5, or continuous numeric index)
4. Backend re-runs regression with the new column appended to X
5. Forecast chart updates live with the new prediction line vs the baseline

**Modeling note:** This does not require probabilities. Each factor is a column in the regression matrix. The model returns a new coefficient and a new predicted demand series. The delta between baseline and new prediction is shown as "impact of this factor: ±X passengers/month."

### 6.6 Profitability Estimate Panel

**Inputs (auto-populated from BTS + EIA, user-adjustable):**
- Average fare per passenger (from BTS DB1B, scraper-updated)
- Load factor assumption (from historical BTS data or user override)
- Fuel cost per gallon (from EIA scraper)
- Aircraft type (user selects; populates fuel burn and seat capacity from a lookup table)
- Crew cost per block hour (from BTS Form 41 P-5.2 scraper)
- Airport fees (lookup table by airport from published fee schedules)

**Outputs:**
- Revenue per flight = avg fare × passengers
- Operating cost per flight = fuel + crew + airport fees + aircraft ownership
- Contribution margin per flight
- Monthly and annual profitability projection
- Break-even load factor

**Cost scraper:** A dedicated scraper button ("Refresh Cost Data") pulls the latest BTS Form 41 P-5.2 data and EIA jet fuel prices and updates the cost assumptions table. This is more accurate than static assumptions because it uses United-specific reported costs by quarter.

### 6.7 Route Comparison Panel

**Description:** Side-by-side comparison of two routes going to the same destination.

**Comparable dimensions:**

| Dimension | Data Source |
|-----------|-------------|
| Aircraft type | BTS T-100 + user input |
| Hub vs non-hub origin | OurAirports + United hub list |
| Historical demand (monthly) | BTS T-100 |
| Projected demand (12-month) | Regression model |
| Estimated profitability | Profitability module |
| Average connection time (for connecting routes) | User input |
| Seasonal demand index | Derived from BTS history |
| Competitor count | User input or scraped |
| Load factor (historical avg) | BTS T-100 |
| Weather severity index at origin | OpenWeatherMap historical API (free tier) |

### 6.8 BTS Data Scraper

**Trigger:** "Refresh Data" button in the top navigation bar

**Process:**
1. Frontend sends POST to `/api/scrape/bts`
2. Backend scraper downloads latest BTS T-100 CSV files (by year/carrier = UA)
3. Parses and upserts rows into PostgreSQL `flights` table
4. Triggers re-fit of regression models for all cached routes
5. Returns status: rows added, rows updated, time elapsed

**Progress:** A live progress bar shows scrape status. Button is disabled during active scrape.

---

## 7. Database Schema

```sql
-- Core flight data from BTS T-100
CREATE TABLE flights (
    id SERIAL PRIMARY KEY,
    origin VARCHAR(3),
    dest VARCHAR(3),
    year INTEGER,
    month INTEGER,
    passengers INTEGER,
    seats INTEGER,
    distance_miles FLOAT,
    carrier VARCHAR(10),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Airport reference data from OurAirports
CREATE TABLE airports (
    iata_code VARCHAR(3) PRIMARY KEY,
    name VARCHAR(200),
    city VARCHAR(100),
    country VARCHAR(100),
    latitude FLOAT,
    longitude FLOAT,
    is_united_hub BOOLEAN DEFAULT FALSE
);

-- External factor time series
CREATE TABLE external_factors (
    id SERIAL PRIMARY KEY,
    factor_name VARCHAR(100),
    year INTEGER,
    month INTEGER,
    value FLOAT,
    source VARCHAR(200)
);

-- Cached regression results per route
CREATE TABLE route_models (
    id SERIAL PRIMARY KEY,
    origin VARCHAR(3),
    dest VARCHAR(3),
    r_squared FLOAT,
    rmse FLOAT,
    coefficients JSONB,
    last_fit TIMESTAMP
);

-- Operating cost benchmarks (from BTS Form 41)
CREATE TABLE cost_benchmarks (
    id SERIAL PRIMARY KEY,
    carrier VARCHAR(10),
    year INTEGER,
    quarter INTEGER,
    casm_cents FLOAT,
    fuel_cost_per_gallon FLOAT,
    crew_cost_per_block_hour FLOAT
);
```

---

## 8. API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/routes` | List all United routes with passenger totals |
| GET | `/api/routes/{origin}/{dest}` | Get historical data for a specific route |
| GET | `/api/airports` | Return all airports with lat/lon |
| POST | `/api/forecast` | Run regression for a route; returns predictions + coefficients |
| POST | `/api/forecast/scenario` | Re-run forecast with added external factor |
| GET | `/api/profitability/{origin}/{dest}` | Return profitability estimate |
| POST | `/api/scrape/bts` | Trigger BTS data scrape |
| POST | `/api/scrape/costs` | Trigger BTS Form 41 cost data scrape |
| GET | `/api/compare` | Return side-by-side comparison for two routes |

---

## 9. Pages and Navigation

```
/ (Home)
  └── Globe map with all United airports
  └── Search bar

/route/{origin}/{dest}
  └── Animated flight path
  └── Historical demand chart
  └── Regression panel
  └── Profitability estimate
  └── External factor scenario builder

/compare/{origin}/{dest1}/{dest2}
  └── Side-by-side route comparison table + charts

/search
  └── Filterable route list

/settings
  └── Data refresh controls
  └── Cost assumption overrides
```

---

## 10. Out of Scope (v1)

- International routes (BTS T-100 International data is a separate dataset; good v2 feature)
- Real-time flight tracking integration
- Revenue management (fare class optimization)
- Markov route lifecycle model (strong v2 addition)
- Crew scheduling / pairing optimization
- User authentication

---

## 11. Open Questions (Clarify Before Building)

1. **Map library:** Mapbox GL JS requires a free API key but has the best 3D globe and animation support. Deck.gl is fully open-source but has a steeper setup curve. Preference?

2. **Database on Railway:** Railway's free tier gives 500MB PostgreSQL. The full BTS T-100 UA-only dataset (2010-2024) is approximately 200-300MB as CSV, less when stored in PostgreSQL with proper types. This fits within the free tier. Confirm this is acceptable.

3. **BTS scraper authentication:** BTS allows direct CSV downloads with no login required. The scraper will hit `https://www.transtats.bts.gov/DownLoad_Table.asp` with POST parameters. This works reliably. No API key needed.

4. **FRED API key:** FRED requires a free API key for programmatic access. You need to register at https://fred.stlouisfed.org/docs/api/api_key.html. Takes 2 minutes. Confirm you want to use FRED for macroeconomic predictors.

5. **Mapbox token:** Mapbox free tier covers 50,000 map loads per month. For a portfolio project this is more than sufficient. Register at https://account.mapbox.com/.

---

## 12. Development Phases

| Phase | Scope | Est. Time |
|-------|-------|-----------|
| 1 | DB setup, BTS scraper, airport data load, FastAPI skeleton | Days 1-2 |
| 2 | Regression pipeline, forecast endpoint, coefficient output | Days 3-4 |
| 3 | Globe map + animated flight path (React + Mapbox) | Days 5-6 |
| 4 | Route search, filters, historical demand charts | Day 7 |
| 5 | Regression panel + scenario builder UI | Day 8 |
| 6 | Profitability module + cost scraper | Day 9 |
| 7 | Route comparison panel | Day 10 |
| 8 | Polish, Vercel deploy, Railway deploy, README | Days 11-14 |
