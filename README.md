## Dropwise — Rainwater Harvesting & Savings Calculator

**Dropwise** is an interactive web application that helps households and planners estimate how much rainwater can be harvested from a rooftop, size a storage tank, calculate potential savings against water tanker costs in PKR, and evaluate system payback periods.

## Key Features

* **Flexible Catchment Area Input:** Enter roof size in **Marla**, **Square Feet**, or **Square Metres** and automatically convert it to metric square metres.
* **Roof Material Efficiency:** Choose between **Metal Sheet (90%)**, **Concrete / RCC (85%)**, **Clay / Concrete Tiles (80%)**, and **Asphalt Shingles (75%)**, with a **10% first-flush loss** deduction.
* **City Rainfall Profiles:** Explore monthly and annual rainfall estimates across **Islamabad**, **Lahore**, **Karachi**, **Peshawar**, and **Quetta**.
* **Storage & Demand Estimation:** Calculate recommended tank capacity (rounded to the nearest 500 L) based on household size, daily water use (135 L/person/day), and dry days to cover.
* **Financial Savings & ROI:** Estimate annual savings in **PKR** based on tanker rates and calculate the estimated payback period from your system setup cost.
* **Visual Comparisons & Charts:** View Low (50%), Normal (100%), and Heavy (150%) rainfall scenario bars alongside a 12-month yield chart.

## How It Works

* **Area to Metric Conversion:** Converts Marla (`25.2929 m²`) and Square Feet (`0.092903 m²`) into square metres (`m²`), where `1 mm` of rain over `1 m²` equals `1 litre` of water.
* **Harvest Formula:** Calculates collected water using `Area (m²) × Rainfall (mm) × Runoff Coefficient × (1 - First-Flush Loss)`.
* **Tank & Payback Sizing:** Multiplies household size, daily consumption, and dry days for storage demand, and divides setup cost by annual PKR savings for payback years.

## Project Structure

* `index.html` — Complete standalone web interface containing the layout, styles (`CSS`), and calculation/chart logic (`JavaScript`).

## Getting Started & Deployment

* **Run Locally:** Download or clone the repository and open `index.html` in any web browser (or run it via VS Code's **Live Server** extension).
* **Deploy on GitHub Pages:** Upload `index.html` to your repository root, go to **Settings > Pages**, select your branch (such as `main`) and `/ (root)` folder, and save to publish a live link.

## Sustainability Impact

* Reduces rooftop runoff during heavy rain to ease local drainage pressure.
* Supports groundwater recharge and lowers reliance on paid water tankers.
* 
