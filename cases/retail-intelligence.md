# ![IPC-Varejista](../assets/cases/retail-intelligence-en.png)

**Competitive intelligence and research on electricity market liberalisation in Brazil**

Felipe Figueiró | Market indicators and analysis since 2025

[Portfolio](../README.md) • [Português](./retail-intelligence.pt-BR.md) • [Sources and methods](../sources.md)

## Which retailers compete in a given service area?

In 2025, I began tracking growth in each electricity retailer’s portfolio by number of load units and energy volume. These metrics became the basis for **IPC-Varejista**, an index of electricity retailers’ performance.

Comparing portfolios across regions led me to investigate how opening the market to more consumers was changing competition. A supplier with a small national share can be the main competitor a retailer faces when entering a distribution service area.

Retailers approached me to understand these commercial relationships. Companies used the analyses to assess competition and refine their location intelligence. The IPC also helped companies screen potential mergers and acquisitions (M&A).

## Competition by distribution service area

I grouped data from Brazil’s electricity trading chamber (CCEE) by retailer, pricing submarket and state. To assess where to focus sales efforts, I compare each retailer’s national position with its share within the same distribution service area. This requires consistent time periods and data coverage.

When a local distributor’s retail affiliate loses share, I examine which retailers gained ground in that territory. The market may remain concentrated if one competitor accounts for most of the gains. I track this through the Herfindahl-Hirschman Index (HHI) and changes in individual market shares.

The public dashboard maps energy volume by state. Analysing competition within a distributor’s service area requires identifying each retailer’s load units in that territory.

## What portfolio growth reveals

In March 2026, I tracked **120 retailers and 38,963 load units**. Compared with February, the number of units rose just 0.04% while energy volume in average MW rose 12.28%. Seasonal consumption patterns and changes in portfolio mix need examining before attributing that increase to new customers.

[![March 2026 IPC dashboard with rankings, scatter plot, map and a series covering 38,963 load units](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/ipc-2026-03-p1.png)](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/ipc-2026-03-p1.png)

*March 2026, p. 1 (in Portuguese). This edition excluded simplified API registrations.* [Original PDF](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-03_IPC_Varejista_Felipe_Figueiro.pdf) | [Indicators, calculations and limitations](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/README.md)

I plotted IPC scores against the index’s leverage factor and each supplier’s energy volume. The scatter plot helps compare retailers with similar rankings and different portfolio sizes.

| Dashboard dimension | What I compare | Application |
| :--- | :--- | :--- |
| Commercial scale | Load units per retailer | Estimate the scale of customer service operations. |
| Energy scale | Energy volume in average MW | Assess each supplier’s share of energy sales. |
| Growth | Monthly and annual changes in units and energy | Identify shifts in market position. |
| Portfolio density | Average energy per load unit | Estimate the number of units needed to supply a given volume. |
| Competitive efficiency | IPC score and leverage factor | Select suppliers for further analysis. |

## What changed in June 2026

For the [June brief](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf), I added simplified registrations through the API and kept the groups distinct to compare consumption per load unit. The consolidated series covered 47,847 units, including 9,008 registered through the API. The change in coverage rules out using the difference between March and June totals to measure market growth.

| Load units over time (p. 1) | Consumption per unit (p. 2) |
| :---: | :---: |
| [![June 2026 combined series showing 47,847 load units, including 9,008 API registrations](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p1.png)](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p1.png) | [![Consumption per load unit of 43.07 MWh for conventional registrations and 29.80 MWh for API registrations](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p2.png)](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p2.png) |

*June 2026 (in Portuguese). CCEE data accessed on 9 September 2026.*

Consumption averaged 29.80 MWh per load unit in the API group and 43.07 MWh in the conventional group. **To supply the same amount of energy, a portfolio matching the API group’s average would need about 44.5% more load units.**

If monthly service costs per unit were equal, that component of cost per MWh would also be 44.5% higher. This scenario uses the June averages. Actual costs depend on how each retailer organises and automates its operations.

[Comparison of both groups and economic limitations](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06-api.md)

## Is a region attractive for expansion?

To identify areas for sales efforts, I compare competitors’ presence and consumption per unit in each territory. In an acquisition assessment, the same breakdown can help establish whether a target portfolio would extend a company’s reach into new regions or concentrate its business in existing markets.

In my work on [SMART](./corporate-energy-management.md), each additional site brought another bill to process. With the IPC, I can estimate how many units a retailer would need to serve to reach a given sales volume.

A retailer can multiply its expected margin per MWh by projected sales over the customer’s expected lifetime. Comparing that amount with acquisition and service costs over the same period helps estimate how far automation would need to reduce service costs per unit to make the offer viable. This calculation requires the company’s own data on negotiated prices, costs and retention.

**Extending retail choice to low-voltage customers.** I began using the existing retail market as a benchmark to study when an offer remains viable as consumption per unit falls. The two June profiles provide a way to test how recurring metering, billing and service costs affect the margin per MWh. Most observations still came from Group A, so estimating uptake or costs for low-voltage consumers would require data specific to that group.

At UTFPR, I [co-supervised an undergraduate project](../academic-foundations.md) on risks to electricity retailers as the market opens to Group B consumers. The university approved the proposal in November 2025.

## Evidence and limitations

On 10 July 2025, [MegaWhat](https://megawhat.uol.com.br/mercado-livre/varejo-de-energia-no-mercado-livre-desacelera-mas-segue-em-crescimento/) covered my analysis of slowing growth, competition and possible barriers to customer entry. I drew on CCEE settlement figures and highlighted the reporting lag. The June 2026 brief later combined both registration procedures.

[CCEE, conventional retail registrations](https://dadosabertos.ccee.org.br/dataset/varejista_consumidor) | [Retail electricity-market research](https://github.com/engineer-insight/brazil-electricity-market/blob/main/README.md)

---

[Copyright and permitted use](../COPYRIGHT.md).
