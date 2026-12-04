# Gearbox Export Prototype (HS 848340)

An interactive export-planning tool for **gear boxes and transmissions** (HS 848340) exported from India. 

**Live demo:** https://claude.ai/artifact/BjzXtxW1dxkiq5xTUZvvED

Pick a target country from the dropdown at the top and every page recalculates for that country.

## What it covers

The tool follows the six steps of the course brief:

1. **Product and code:** HS 848340, and how it splits into national tariff lines in each country.
2. **Edge:** India's export value, world share and rank, RCA, unit values, and the main rival suppliers.
3. **Market:** a weighted scorecard for five markets (United States, United Kingdom, Germany, Italy, Mexico) on size, growth, India's share, price and access, with a robustness check under four different weight sets.
4. **How much:** bottom-up volume against a top-down check on market size.
5. **Money and risk:** margin, break-even, and two stress tests (freight shock and rejection of a lot).
6. **Access:** duty, non-tariff measures, trade remedies, logistics route, and a readiness checklist.

It also has a map with an animated shipping route from Chennai, an XP and badge system, and a table comparing all five countries side by side. Each country keeps its own price, cost, volume and checklist.

## Data sources

- ITC Trade Map, HS 848340, 2016 to 2025 (values and quantities)
- ITC Market Access Map, tariff year 2026 

## How to run

It is a single self-contained file. Open `index.html` in a browser. No install or server is needed.

## Assumptions and limits

- Price, cost per unit, fixed costs, capacity and the exchange rate are **illustrative placeholders**, not real company data.
- RCA uses an assumed world export total of US$25,000 bn.
- Unit values are computed only where Trade Map reports tonnes. The US and India report in units, and Mexico has no usable quantity.
- Rival suppliers are the top suppliers in each market, used instead of a full export-similarity index.
- Market Access Map results used the first national tariff line it offered, which is not always the gear-box line. They need re-checking on the correct line.
- Market Access Map has no measures data for the UK.

## Author

DM274078_Shubham Kumar Singh
