# ![Vetor and power system operations](../assets/cases/sector-intelligence-en.png)

**Felipe Figueiró** | Integrated database for Brazil’s electricity sector  
[Portfolio](../README.md) • [Português](./sector-intelligence.pt-BR.md) • [Sources and methods](../sources.md)

## The datasets behind Vetor

In 2020, I began collecting electricity sector data for my Power BI dashboards. Each update required checking that dates, measurement intervals and units were comparable across sources.

Over time, I refined the connectors and brought those records together in a single database, **Vetor**. I could then compare each region’s demand with generation by source and power flows between regions over the same interval.

## How I use the data in research

Today, Vetor brings together time series from ONS, CCEE, ANEEL and EPE. I use these data in my power system models and in the analyses I publish in research papers and technical studies.

One question I investigate is how much other generators need to adjust their output as solar production falls in the late afternoon. The answer also depends on how demand and power flows between regions change over that interval.

When preparing a study, I check the version of each series, the sampling interval and regional coverage. These details determine, for example, whether I can measure a one-hour ramp or only the cumulative change over a longer period.

## What happened between readings?

Residual load is the demand that remains after subtracting generation from selected sources. Consider two days on which it rises by 600 MW over three hours. On the first day, the entire increase occurs in one hour. On the second, load rises by 200 MW each hour. If I compare only the first and last readings, the two days look the same.

![Hypothetical example. The steepest one-hour ramp is 600 MW per hour on the first day and 200 MW per hour on the second.](../figures/ramp-en.svg)

The steepest hourly ramp on the first day is three times as large as on the second. To understand how the system responded, I need to examine generation and power exchanges between regions over the same hours.

## How I investigate changes in load

I use **Vetor Radar SIN** to track demand and generation by source in Brazil’s interconnected power system. One way to assess how much demand other sources need to meet is to subtract wind and solar generation from total demand. The difference is residual load under this definition.

| Observation | What I check |
| :--- | :--- |
| Residual load rose sharply | How much of the change came from demand and how much from a drop in generation from the sources I subtracted? |
| Generation increased in another region | How did power flows between regions change during the same interval? |
| Prices also rose | Did the price increase occur in the same hour and submarket? What other operating conditions might explain it? |

These comparisons help me select periods for closer investigation. A price increase coinciding with a ramp is insufficient to establish what drove the price change.

In my [curtailment research](./curtailment-and-distribution.md), I use operating data to put events in context. The project has its own database of curtailment records. In my [price analysis](./pld-and-tariff-flags.md), I compare hourly prices across submarkets.

[Sector studies](https://axionnenergia.com/intelligence) • [Power-system and flexibility research](https://github.com/engineer-insight/brazil-power-system-flexibility) • [ONS open data](https://dados.ons.org.br/) • [ANEEL open data](https://dadosabertos.aneel.gov.br/)

---

[Copyright and permitted use](../COPYRIGHT.md)
