# ![Curtailment and revenue exposure by plant and portfolio](../assets/cases/curtailment-and-distribution-en.png)

**How generation restrictions affect delivery forecasts and investment decisions**

Felipe Figueiró | Applied research for generators, asset managers and electricity traders

[Portfolio](../README.md) • [Português](./curtailment-and-distribution.pt-BR.md) • [Sources and methods](../sources.md)

## How do local restrictions affect a plant’s ability to deliver?

In September 2026, wind and solar curtailment in Brazil totalled **5.11 TWh**, down 9.0% from August. When I broke the figures down by source, I found that wind accounted for the entire decline. Solar curtailment rose from 1.60 to 1.65 TWh.

A solar portfolio manager who applied the national decline to expected curtailment could overestimate the energy available for delivery. For a generator operating only a few plants, repeated restrictions at one connection point can affect a substantial share of output.

I use the **Curtailment Index** to identify where and when restrictions recur. I then assess whether the evidence warrants revising delivery forecasts and which contracts merit review.

## Why separate wind and solar?

I grouped records from Brazil’s national system operator (ONS) by generation source and month. Since September had one fewer day than August, I also compared daily averages. Solar curtailment rose from 51.6 to 55.0 GWh per day, an increase of about 6.6%.

| Curtailment rate (p. 1) | Volume by source (p. 3) |
| :---: | :---: |
| [![September curtailment of 5.11 TWh and monthly curtailment rates with the daily P10 to P90 range](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p1.png)](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p1.png) | [![Wind curtailment fell to 3.46 TWh in September while solar rose to 1.65 TWh](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p3.png)](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p3.png) |

*[September 2026 brief](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/curtailment/2026-09_Curtailment_Felipe_Figueiro.pdf) (in Portuguese). ONS wind and solar data exclude distributed microgeneration and minigeneration.*

I calculate the **curtailment rate** by dividing curtailed energy by reference generation for the same period. The chart on page 1 shows the combined monthly rate for wind and solar and the range between the 10th and 90th percentiles of daily rates. Determining whether the solar rate also rose requires the reference generation for solar alone in each month.

[September analysis by source and day](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/curtailment/README.md) | [July example at AXIONN Lab](https://axionnenergia.com/lab)

## How much revenue at risk can the operator protect?

Two plants with the same monthly rate can experience very different patterns of curtailment. One may face restrictions on only a few days. At the other, cuts may recur during peak production hours. In my [plant and portfolio assessments](https://axionnenergia.com/modelos/curtailment), I compare the same assets over equivalent periods. I use half-hourly ONS records to check the frequency, duration and reported causes of restrictions at each site.

| Management decision | What I check |
| :--- | :--- |
| Revise delivery forecasts | I compare metered and reference generation, then review dispatch instructions and equipment availability during the affected hours. |
| Prioritise contracts for review | I match the timing of curtailment with prices in the plant’s submarket and each contract’s delivery obligations. |
| Invest at the plant | I check whether a proposed intervention could relieve the constraint. I compare its cost with the revenue it could protect and consider renegotiating the contract or keeping current operations unchanged. |

For example, if the operator had already capped grid injection below available capacity, increasing that capacity alone would not have recovered energy in that interval. An investment case depends on identifying the hours when the plant could actually deliver more electricity.

## Public evidence and industry coverage

Between January and April 2026, I calculated **8.17 TWh** of curtailed energy. Valuing this volume at Brazil’s short-term settlement price (PLD) gave an estimate of **BRL 1.34 billion**, reported by *Valor Econômico* in May. This calculation provides a benchmark for economic exposure. Each generator’s actual financial loss depends on its contracts and any applicable compensation.

[Published findings, limitations and media references](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.md#curtailment-type-iii-plants-and-distribution-coordination)

## ONS coverage and Type III plants

ONS constrained-off records for wind and photovoltaic plants cover Type I, II-B and II-C facilities. For Type III plants, I compared output data from Brazil’s electricity trading chamber (CCEE) with reference generation during the events of 7 June and 23 August 2026. I examined recurring patterns by asset, source and region in light of operating conditions.

Of the **1,092 Type III plants** in this exploratory study, 99 showed recurring drops in generation. That pattern helps identify assets for further investigation. Even at nearby plants, output declines alone cannot establish a curtailment instruction, an electrical cause or a feeder constraint.

## Connection to distribution-network research

I maintain curtailment records in a separate project. I use Vetor Radar SIN to examine operating conditions during the hours of interest, including residual load, power ramps and prices.

In [Technical Note II, 9 December 2026](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf), I examined how the timing and duration of demand recovery affect peak load on representative distribution networks. The simulation shows how sensitive those profiles are to the recovery schedule. Verifying an overload on an actual feeder would require local measurements. This distinction also matters in Public Consultation 33/2026 on distributed resource observability and coordination between the system operator and distribution utilities.

## Sources and related research

[ONS, wind restrictions](https://dados.ons.org.br/dataset/restricao_coff_eolica_usi) | [ONS, photovoltaic restrictions](https://dados.ons.org.br/dataset/restricao_coff_fotovoltaica) | [CCEE](https://www.ccee.org.br/) | [Power-system and flexibility research](https://github.com/engineer-insight/brazil-power-system-flexibility) | [Vetor](./sector-intelligence.md) | [PLD and tariff flags](./pld-and-tariff-flags.md).

---

Applied research and revenue exposure assessment. [Copyright and permitted use](../COPYRIGHT.md).
