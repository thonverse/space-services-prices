# Thonverse space services prices, edition 2026.12

Public prices for space services, each with its source and the date it was checked. Edition 2026.12 was frozen on 11 December 2026.

- 1,177 offers from 266 providers, of which 1,026 have a public price and 151 are quote only.
- Segments: orbital launch and rideshare, suborbital and parabolic flights, stratospheric balloons, ground station time, satellite imagery, satellite internet (including Starlink's plans in 164 countries).
- Website: https://thonverse.com/data
- DOI (all editions, Zenodo): https://doi.org/10.5281/zenodo.25094742
- Kaggle: https://www.kaggle.com/datasets/thonversedata/space-services-prices
- Method: https://thonverse.com/methodology
- Benchmarks: https://thonverse.com/benchmarks

Thonverse is a neutral price reference. It does not sell launches, seats or plans, and no company pays to be listed or ranked.

## Files

| File | Contents |
|---|---|
| `data/services.csv` | Every offer, one row each (1,177 rows): price, currency, unit, USD value, price type, status, source and date. |
| `data/services.json` | The same rows as JSON, with each offer's price history as a nested array. |
| `data/providers.json` | 266 providers with company facts and the sources behind them. |
| `data/benchmarks.json` | Benchmark values (medians by segment), their constituents and their history across editions. |
| `data/fx.json` | Exchange rates used to convert local prices to US dollars, with date and source. |

## Main columns (`services.csv`)

| Column | Meaning |
|---|---|
| `price_original`, `currency`, `unit` | The price as published, in its own currency and unit. |
| `price_usd`, `fx_rate_to_usd`, `fx_date` | The price in US dollars and the rate and date used. |
| `normalized_value`, `normalized_unit` | The price on a comparable basis, e.g. USD/kg, USD/km², USD/month. |
| `price_type` | `official list` (866), `from price` (65), `press-reported` (95) or `quote only` (151). Press-reported figures come from interviews, investor material or news reports, not from a published price list. |
| `status` | Whether the service is active, announced, paused or retired. |
| `source_url`, `source_title`, `source_date` | Where the price comes from. |
| `last_verified` | The date Thonverse last checked the price at its source. |
| `price_history` | Earlier prices for the same offer, with dates. |

## Limits

- Prices are list or reported prices, not the prices customers actually pay after negotiation.
- Some offers are for vehicles or services that do not operate yet; check `status`.
- US dollar values depend on the exchange rate of the stated date.

## Licence and citation

Creative Commons Attribution 4.0 International (CC BY 4.0). Please credit Thonverse and give the edition.

Suggested citation: Thonverse (2026). *Space services prices*, edition 2026.12, 11 December 2026. https://doi.org/10.5281/zenodo.25094743

Each monthly edition is a tagged release of this repository and has its own DOI on Zenodo.

Contact: data@thonverse.com
