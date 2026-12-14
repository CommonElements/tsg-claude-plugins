---
name: trade-and-freight
description: Use when the user asks about official trade statistics, commodity volumes or prices, or freight cost indices ("UK crude imports by port", "EU imports of HS 2709 from Norway", "US LNG export cargoes", "how have sea freight costs moved this year"). Checks which datasets are served first, then reads trade flows, commodity series or freight indices through the Voydar connector, keeping each source's figures, units and caveats separate.
---

# Trade, commodity and freight data (Voydar)

## 1. See what is served

Always call `voydar:list_data_sources` first (it uses no credits). For each relevant source note: whether it is `exposed` (served), its newest data period and last successful load, its licence and required attribution. A registered source is not necessarily loaded; a source marked `exposed: false` is never served. Government statistics lag their reference month by weeks, so give the newest period, not "this month".

If these tools are not available on the connection, say the trade tools are not enabled for this account rather than answering from memory.

## 2. Read the data

- **Trade flows**: `voydar:get_trade_flows` with `hs` (2, 4 or 6 digits), `reporter`, `country` (ISO alpha-2), `port` (UN/LOCODE), `direction`, `months`. EU data (Eurostat Comext) needs at least one of `hs`, `reporter` or `country` and is held at HS4. UK data (HMRC) is by port and HS2 chapter. Canada's trade by water (Statistics Canada) uses product groups, not HS codes.
- **A commodity**: `voydar:get_commodity` with a key such as `lng`, `crude_oil`, `us_petroleum_stocks`, `canada_grain_exports`, `gasoline`, `diesel` or `raw_materials`. Volumes are under `summary`; price and price-index series are under `prices`, each with unit, currency, basis and source. `price` is always null: there is no single price for a commodity.
- **Freight**: `voydar:get_freight_rate` with a `series`, a mode (`sea`, `inland-water`, `rail`, `air`, `truck`, `port`, `logistics`) or nothing for all served series. Commercial indices (Baltic, Drewry, SCFI) are not held.

## 3. Rules for presenting figures

- **Never add, average or net figures across sources.** Each source keeps its own currency, unit and weight basis; present them side by side, each labelled with its source.
- **An index is not a price.** Index values are unitless against a base date; describe their change in percent, not as a cost in money.
- The latest months of a series may be preliminary; say so when the result marks them.
- For a freight series carrying a `signal`, call a month unusual only when `firstMonthOutside` is true; otherwise say it has been outside its usual range since `outsideSince`. It is arithmetic on published values, not a forecast.
- These are reported government statistics. Never present them as what a particular ship carries.
- Repeat the caveats each source carries (for example, EIA company-level imports are not total US imports; Comext figures are aggregated from CN8 and include intra-EU trade).
- An empty result, a source under `noData`, an entry under `hints` or a source under `withheld` means nothing was served for that request: say which and why instead of guessing.
- Show the attribution each source requires.

If the server offers the `commodity_briefing` or `freight_market_snapshot` prompt, it follows the same shape.
