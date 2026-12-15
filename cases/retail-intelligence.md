# IPC-Varejista | Competitive intelligence for Brazil’s free electricity market

**Felipe Figueiró · Independent indicator development since 2025 · Dashboard and recurring market analysis**

[Portfolio](../README.md) · [Português](./retail-intelligence.pt-BR.md) · [Sources and methods](../sources.md)

## Which retailers compete in a given service area?

I developed the IPC-Varejista index to track changes in electricity retailers’ portfolios. The March dashboard and June 2026 brief present a selection of the indicators.

I compare each retailer’s national position with its presence by state and pricing submarket. Within a distribution service area, I track whether a retailer gains market share in both load units and energy supplied.

Market research and consulting projects include additional indicators of concentration, regional presence and consumption per load unit.

**Data sources.** I grouped CCEE load and energy data by retailer, market region and state. I plotted IPC scores against the leverage factor and energy volume for each supplier. The scatter plot helps distinguish retailers with similar rankings and different portfolio sizes.

[![March 2026 IPC dashboard with rankings, scatter plot, map and a series covering 38,963 load units](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/ipc-2026-03-p1.png)](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/ipc-2026-03-p1.png)

*March 2026, p. 1 (in Portuguese). This edition excludes simplified API registrations.* [Original PDF](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-03_IPC_Varejista_Felipe_Figueiro.pdf) · [Indicators, calculations and limitations](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/README.md)

## Competition by distribution service area

I track the Herfindahl–Hirschman Index (HHI) to measure local market concentration in each distribution service area.

**Why does this matter to a smaller retailer?** A company with a small national share may compete for a substantial share of customers in one region. If the distribution group’s retail affiliate loses share, the next question is whether several suppliers gained ground or one competitor accounted for most of the growth.

To assess where to focus sales efforts, I compare which retailers already serve the area, how their shares have changed and average consumption per load unit. An area with many small loads can require more contracts and customer support to supply the same energy volume. That difference matters when estimating the cost to serve the segment.

## Development and evolution

The March 2026 dashboard covers five dimensions.

| Dimension | What I monitor | Application |
| :--- | :--- | :--- |
| Commercial scale | Load counts and their distribution among suppliers | Estimate customer service scale and compare commercial reach |
| Energy scale | Energy volume in average MW | Assess energy market presence and portfolio exposure |
| Growth | Monthly and annual changes in load counts and energy volume | Identify changes in relative position and investigate expansion |
| Portfolio density | Average energy per load unit and how the relationship between load counts and volume changes | Investigate portfolio mix and servicing requirements |
| Competitive efficiency | IPC scores and related metrics, including the leverage factor shown on the dashboard | Compare relative positions and identify suppliers requiring further analysis |

The March map shows the distribution of energy by state. Assessing local competition requires a breakdown by retailer within the same service area, period and data coverage.

## What changed in June 2026

**Data coverage.** I combined both registration procedures while keeping each group identifiable. This allowed me to separate net changes in load counts from consumption per unit and estimate how many units each portfolio would need to supply the same volume of energy.

| Page 1 · Load unit growth | Page 2 · Consumption per unit |
| :---: | :---: |
| [![June 2026 combined series showing 47,847 load units, including 9,008 API registrations](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p1.png)](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p1.png) | [![Consumption per load unit of 43.07 MWh for conventional registrations and 29.80 MWh for API registrations](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p2.png)](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p2.png) |

*June 2026, pp. 1 and 2 (in Portuguese). CCEE data accessed on 9 September 2026.*

The [June 2026 brief](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf) extends IPC monitoring to incorporate simplified API-based migrations. The combined 47,847 load units include 9,008 registered through the API. This group averaged 29.80 MWh per load unit versus 43.07 MWh in the conventional group.

The change in coverage means the difference between March and June totals cannot measure market growth. For a given energy volume, the June consumption gap implies about 44.5% more load units in a portfolio with the API group's average. If monthly service costs per load unit were equal, this component of cost per MWh would increase proportionally. The comparison provides a quantitative premise for estimating the scale of retail operations, testing margin assumptions and investigating the return on automation.

[Comparison of both groups and economic limitations](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06-api.md)

In 2025, my analysis of slowing retail growth, competition and potential barriers to customer entry was [covered by MegaWhat on 10 July 2025](https://megawhat.uol.com.br/mercado-livre/varejo-de-energia-no-mercado-livre-desacelera-mas-segue-em-crescimento/), drawing on CCEE settlement figures with a caveat about reporting lag. That research preceded the consolidated June 2026 edition.

## Is a region attractive for expansion?

A retailer can compare the expected margin per MWh with acquisition and servicing costs over the expected customer lifetime. The IPC helps identify areas and customer profiles worth investigating. Margins, negotiated prices and retention require additional commercial data.

## Evidence and limitations

Comparisons across editions require consistent data coverage. Estimating portfolio margins requires negotiated prices, acquisition and service costs, and customer retention data alongside market indicators.

[CCEE · Retail load data](https://dadosabertos.ccee.org.br/dataset/varejista_consumidor) · [Retail electricity-market research](https://github.com/engineer-insight/brazil-electricity-market/blob/main/README.md)

---

[Copyright and permitted use](../COPYRIGHT.md).
