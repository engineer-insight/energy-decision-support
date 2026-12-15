# Curtailment and revenue exposure by plant and portfolio

**Felipe Figueiró · Applied research and advisory service for generators, asset managers and electricity traders**

[Portfolio](../README.md) · [Português](./curtailment-and-distribution.pt-BR.md) · [Sources and methods](../sources.md)

## How do local restrictions affect a plant’s ability to deliver?

For a generator with few plants, repeated restrictions at one connection point can affect a substantial share of deliveries. I compare the same plants over equivalent periods and examine the timing of restrictions, expected output and contractual delivery terms.

**What can the Curtailment Index compare?** Two plants can have the same monthly curtailment rate. At one plant, restrictions may occur on just a few days. At the other, they may recur during peak production hours. To assess whether to revise a delivery forecast, I compare how often restrictions occur and how long they last at each site, then review the reasons recorded by Brazil’s system operator (ONS).

The September brief compares generation sources. Further indicators of curtailment frequency and duration support regional and asset-level comparisons in research and consulting.

## Why separate wind and solar?

**Calculation method.** I grouped ONS curtailment records by generation source and month. I divided curtailed energy by reference generation to calculate the curtailment rate and used the 10th and 90th percentiles of daily rates to show variation within each month. I then compared wind and solar volumes separately.

| Page 1 · Curtailment rate | Page 3 · Volume by source |
| :---: | :---: |
| [![September curtailment of 5.11 TWh and monthly curtailment rates with the daily P10 to P90 range](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p1.png)](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p1.png) | [![Wind curtailment fell to 3.46 TWh in September while solar rose to 1.65 TWh](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p3.png)](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p3.png) |

*September 2026, pp. 1 and 3 (in Portuguese). ONS wind and solar data, excluding distributed microgeneration and minigeneration.*

The [September 2026 brief](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/curtailment/2026-09_Curtailment_Felipe_Figueiro.pdf) illustrates why portfolio composition matters. Combined wind and solar curtailment tracked by Brazil’s national system operator (ONS) fell 9.0%, yet solar curtailment rose from 1.60 to 1.65 TWh. Applying the national decline to a solar portfolio could lead a manager to overestimate the energy available for delivery.

## How much revenue at risk can the operator protect?

[The curtailment assessment](https://axionnenergia.com/modelos/curtailment) helps a manager decide whether to revise a delivery forecast, renegotiate a contract term or invest at a plant. The choice depends on what caused the restriction and how it affects revenue at that asset.

| Manager’s question | How I assess it | Decision |
| :--- | :--- | :--- |
| Should I revise the generation forecast? | I compare metered and reference generation for the same plants, then check dispatch instructions and equipment availability for the affected hours. | Revise assumptions where evidence supports a change and identify gaps in operating records. |
| How much revenue is exposed? | I match the timing of curtailment to prices in the plant’s submarket and contractual delivery obligations. | Identify the periods and contracts that account for most of the exposure. |
| Is an investment at the plant warranted? | I check whether the proposed intervention could relieve a local constraint and compare its cost with the revenue it could protect. | Compare the return on a local intervention with contractual alternatives and the option of keeping current operations unchanged. |

**Decision example.** Before prioritising an intervention, I check whether a plant could have delivered more energy during the affected hours. If the operator had already limited injection below the available capacity, increasing that capacity alone would not have recovered energy in that interval.

A plant assessment depends on operating records, the grid connection point and contract terms. Geographic proximity alone cannot establish the electrical cause of a restriction.

[September analysis by source and day](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/curtailment/README.md) · [July example at AXIONN Lab](https://axionnenergia.com/lab)

## ONS coverage and Type III plants

ONS constrained-off datasets for wind and photovoltaic plants cover Type I, II-B and II-C facilities. They do not, by themselves, provide an inventory of Type III curtailment. Events involving Type III plants require distinct evidence.

## Research, development and improvements

I use Vetor Radar SIN and the Curtailment Index research initiative to investigate when and why restrictions occur and how they relate to residual load, ramps and prices.

| Area | Analytical development and application |
| :--- | :--- |
| Renewable generation restrictions | Integration of ONS restriction records, temporal and source-level analysis, comparison of volumes, duration and causes, with attention to denominators and data coverage. |
| Economic valuation | Indicative valuation of restricted energy using PLD as a reference, distinguishing estimated exposure from realized financial losses and regulatory compensation. |
| Type III plants | Exploratory reconstruction of observed generation patterns in selected events, comparison with generation references, and recurrence analysis by asset, source and geographic area, using available CCEE data and operating context. |
| System and networks | Integrated assessment of residual load, ramps, flexibility, observability and TSO–DSO coordination; connection to representative distribution-network and demand-shifting research. |

At Type III plants, even a recurring drop in generation cannot establish a curtailment instruction, an electrical cause or a feeder constraint on its own.

## Public evidence and industry coverage

Applications of these methods to generation restrictions, observed generation patterns in Type III plants and distribution coordination are documented in the [power-system operation and flexibility repository](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.md#curtailment-type-iii-plants-and-distribution-coordination), which brings together findings, study periods, limitations and publication references.

## Connection to distribution-network research

[Technical Note II, 9 December 2026](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf) examines representative network curves and sensitivity of maxima to the timing and duration of load restoration. This complements system-level analysis without constituting measured feeder overload. Public Consultation 33/2026 connects these questions to the regulatory design of distributed-resource observability and coordination.

## Sources and related research

[ONS, wind restrictions](https://dados.ons.org.br/dataset/restricao_coff_eolica_usi) · [ONS, photovoltaic restrictions](https://dados.ons.org.br/dataset/restricao_coff_fotovoltaica) · [CCEE](https://www.ccee.org.br/) · [Power-system and flexibility research](https://github.com/engineer-insight/brazil-power-system-flexibility) · [Vetor](./sector-intelligence.md) · [PLD and tariff flags](./pld-and-tariff-flags.md).

---

Applied research and revenue exposure assessment. [Copyright and permitted use](../COPYRIGHT.md).
