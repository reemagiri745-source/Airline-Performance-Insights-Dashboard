# Airline Performance Insights Dashboard (Tableau)

A Tableau analysis of **5.8 million U.S. domestic flights from 2015 across 14 airlines**. It finds what drives flight delays and cancellations. **Late-arriving aircraft and airline issues cause 72% of all delay minutes.** Weather causes only 5% of delay minutes but **54% of cancellations**.

## Dataset

- **Source:** [2015 Flight Delays and Cancellations](https://www.kaggle.com/datasets/usdot/flight-delays) (U.S. Department of Transportation, via Kaggle)
- **Size:** 5,819,079 flights × 31 columns
- **Fields used:** airline, flight number, departure and arrival delays, taxi-in time, cancellation status and reason, and five delay causes (air system, security, airline, late aircraft, weather)

The dataset (~590 MB) is too large for GitHub. Download it from the Kaggle link above.

## Dashboard views

| Sheet | What it shows |
| --- | --- |
| **Delay Composition** | Delay minutes by cause for each airline |
| **Cancellation Patterns** | Cancellations by airline and reason (carrier, weather, air system, security) |
| **Delay Correlation** | Average airline delay vs. average weather delay, to test whether the two move together |
| **Flight Number by Taxi In** | Total taxi-in time by flight number, to spot flights with ground congestion |

## Key findings

**Delay minutes by cause**

| Cause | Share of delay minutes |
| --- | --- |
| Late-arriving aircraft | 39.8% |
| Airline (carrier) | 32.2% |
| Air system (NAS) | 22.9% |
| Weather | 4.9% |
| Security | 0.1% |

- **72% of delay minutes are within airlines' control** (late aircraft plus carrier delays). Turnaround and scheduling fixes have the biggest payoff.
- **Weather causes few delays but most cancellations.** It accounts for 4.9% of delay minutes but 54.3% of the 89,884 cancellations. Carrier issues cause 28.1% and air system issues 17.5%.
- **Cancellations are rare overall** (1.5% of flights), but uneven by airline. American Eagle/Envoy (MQ) cancelled 5.1% of flights, more than three times the average.
- **82% of flights arrived on time** (within 15 minutes of schedule).

## Tools

- **Tableau Desktop:** worksheets, aggregations, and filters
- **Data:** CSV extract of U.S. DOT on-time performance data
- **Python (Pandas):** used to cross-check the summary figures in this README

## How to open

1. Install [Tableau Desktop](https://www.tableau.com/products/desktop) or the free [Tableau Public](https://public.tableau.com/app/discover).
2. Download `flights.csv` from the Kaggle dataset.
3. Open `Airline_Performance_Insights_Dashboard.twb`. If Tableau asks for the data, point it to your downloaded `flights.csv`.

## Repository structure

    ├── Airline_Performance_Insights_Dashboard.twb   # Tableau workbook (sheets and logic; data not included)
    └── README.md

## Author

**Reema Giri**, M.S. Data Analytics, Oklahoma City University
