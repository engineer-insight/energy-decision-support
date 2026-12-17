# ![Load forecasting and electricity procurement](../assets/cases/forecasting-en.png)

**Felipe Figueiró** • Forecasting at ENGIE Soluções and independent research

[Portfolio](../README.md) • [Português](./forecasting.pt-BR.md) • [Sources and methods](../sources.md)

## How much energy should we buy for the coming months?

Two portfolios can consume the same amount of electricity in a month and need different contract coverage. One may concentrate demand in the hours when covering a shortfall costs the most.

When I started building [energy balance models in Excel](./energy-optimization.md) in 2014, deciding how to allocate energy across months already depended on an estimate of future consumption. At ENGIE Soluções, I worked with time series and statistical methods such as ARIMA to help plan electricity purchases.

## Did demand increase at existing sites?

Suppose a chain of stores used more electricity this year than last year. Some of the growth may come from new stores. Applying the chain’s growth rate to existing stores and then adding demand from new ones risks counting expansion twice and buying too much energy.

Seasonal patterns also matter. Even an accurate annual forecast can leave a customer short during the busiest months if the contracted volume is spread evenly across the year.

## Connecting load forecasts with prices

In 2018, I began [studying load profiles](../academic-foundations.md) alongside my consulting work. Around the same time, I started tracking and forecasting [electricity settlement prices and tariff flags](./pld-and-tariff-flags.md). In Brazil’s free electricity market, the cost of a shortfall depends on how much demand exceeds the contracted volume and the price when that happens.

In 2020, I started organising the data behind my Power BI dashboards. Those datasets grew into [Vetor](./sector-intelligence.md). In my independent research, I compare consumption and price series to investigate when shifting electricity use could reduce a portfolio’s exposure.

## When an hourly forecast error matters

**A forecast can get the daily total right and still leave a portfolio exposed.** To illustrate this, I used prices from my [hourly analysis of Brazil’s Southeast/Central-West submarket](https://github.com/engineer-insight/brazil-electricity-market/blob/main/newsletter/README.md) for 1–26 November 2026.

In this hypothetical example, a company buys enough energy to match its forecast in every hour. Each day it consumes 1 MWh less than forecast at 6 p.m. and 1 MWh more at 8 p.m. Consumption matches the forecast in every other hour.

| Hour | Hourly balance | Average settlement price (PLD) |
| :--- | :--- | ---: |
| 6 p.m. | 1 MWh surplus | BRL 212.64/MWh |
| 8 p.m. | 1 MWh shortfall | BRL 277.00/MWh |

On average, the 6 p.m. surplus is worth BRL 64.36 less than it costs to cover the 8 p.m. shortfall. Settling those volumes at the hourly PLD alone would cost about **BRL 1,673** over 26 days. The effect on the customer’s bill depends on the contract.

Buying more energy overall would leave the company with a net surplus. The first option to assess here would be to adjust the [hourly allocation of contracted energy](./energy-optimization.md), if the contract allows it.

[Lattes CV](https://lattes.cnpq.br/5377588541788563) • [Energy balances in SMART](./corporate-energy-management.md) • [Vetor and analytical infrastructure](./sector-intelligence.md) • [Power-system research](https://github.com/engineer-insight/brazil-power-system-flexibility)

---

[Copyright and permitted use](../COPYRIGHT.md)
