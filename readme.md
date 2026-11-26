# Climate Dashboard · Chakwal Area, Punjab

**Live demo:** https://ubaid-ullah-shah.github.io/climate-dashboard/index.html

A single-page, Power BI style dashboard that explores 25 years of monthly climate data (2000–2024) for the Chakwal area of Punjab, Pakistan. The dashboard runs entirely in the browser as one HTML file with no installation or server.

## Features

- **Year slicers** to filter the full dashboard by a start and end year
- **Six KPI cards:** average temperature, hottest month, average rainfall, average humidity, average wind speed, and temperature trend (°C per decade)
- **Four interactive charts:** yearly rainfall vs. temperature, monthly temperature profile, rainfall by month, and humidity vs. wind over time
- **Yearly summary table** with sortable columns
- **Key insights panel** summarising the main patterns in the data
- **Light, responsive layout** that adapts to desktop, tablet, and mobile, with a print-friendly style

## Key Findings

- June is the hottest month (average daily highs near 48°C); January is the coolest (mean about 13°C).
- About two-thirds of yearly rainfall falls between June and September, peaking in July.
- Average wind speed fell from about 2.0 m/s in 2000 to about 1.7 m/s in 2024.
- Average humidity rose from about 26% in 2000 to about 39% in 2024.
- Rainfall spiked in 2020 and stayed above average from 2022 to 2024.

## Data Source

[NASA POWER](https://power.larc.nasa.gov/) monthly data (MERRA-2 reanalysis), at latitude 30.37°N, longitude 72.85°E, 2000–2024. Parameters: precipitation (PRECTOTCORR), relative humidity (RH2M), temperature (T2M, T2M_MAX, T2M_MIN), and wind speed (WS2M).

> **Note:** These are modelled grid estimates, not station measurements. Rainfall in particular may differ from local gauge readings, so treat trends as directional.

## Tech Stack

- HTML5, CSS3, and vanilla JavaScript
- [Chart.js 4.5.1](https://www.chartjs.org/) for charts (loaded from a CDN)

## Running Locally

1. Clone the repository or download `index.html`.
2. Open `index.html` in any modern browser.

An internet connection is needed only to load Chart.js from the CDN.

## Project Structure

```
climate-dashboard/
├── index.html   # Dashboard (data embedded, no external data files)
└── README.md
```

## Author

**Ubaid Ullah Shah**
GitHub: [@Ubaid-Ullah-shah](https://github.com/Ubaid-Ullah-shah)

## License

This project is shared for learning and portfolio purposes. Add a license if you plan to reuse it.
