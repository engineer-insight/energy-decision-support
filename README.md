# ![Methods and applications in energy | Felipe Figueiró](./assets/header-en.svg)

[Português](./README.pt-BR.md) | **English** | [Professional profile](https://github.com/engineer-insight) | [Lattes CV](https://lattes.cnpq.br/5377588541788563) | [ORCID](https://orcid.org/0009-0004-5838-2555)

When a retail chain became a GV Energy customer, each store added another electricity bill to our monthly workload. I led the technical work on [SMART / SIGEnergy](./cases/corporate-energy-management.md). We automated data capture from bills and used the same records to reconcile electricity use against contracts and build customer dashboards. Brazil’s National Institute of Industrial Property (INPI) lists me as one of the six creators of [SIG ENERGY / SMART DATA, registered in 2017](https://revistas.inpi.gov.br/pdf/Programa_de_computador2421.pdf#page=308).

Years later, I returned to the question of scale from an electricity supplier’s perspective. In [IPC-Varejista](./cases/retail-intelligence.md), I compared consumption per site across the two registration procedures used by Brazil’s electricity trading chamber (CCEE). Sites registered via the simplified API procedure used less electricity on average. At [June 2026 consumption levels](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06-api.md), a retailer would have to serve about **44.5% more sites** in the API group to sell the same volume as in the conventional group. The comparison helps retailers plan for billing and customer service workloads.

[Academic and professional milestones](./academic-foundations.md) • [Applied research](https://github.com/engineer-insight/engineer-insight/blob/main/research/README.md) • [How I use Vetor](./cases/sector-intelligence.md)

## Selected cases

### Products and commercial strategy

| Project | Decision | My contribution |
| :--- | :--- | :--- |
| **[SMART / SIGEnergy](./cases/corporate-energy-management.md)** | How could we process more bills each month? | As product owner and project manager, I set priorities with users and set up the Data Management team, which grew to four people. [Diagram](./figures/smart-en.svg) |
| **[Commercial strategy](./cases/commercial-intelligence.md)** | Which services should we offer a retail chain and how should we price them? | I helped design service packages and automated calculations in our pricing spreadsheet. |
| **[IPC-Varejista](./cases/retail-intelligence.md)** | Where should a retailer expand and which competitors should it assess? | I compared retailers’ market shares across distribution service areas. Companies used the analysis to screen potential acquisitions. |
| **[Electricity market guide](./cases/electricity-market-learning.md)** | How much of the advertised discount reaches the customer’s bill? | I created 12 interactive scenarios to help readers compare offers and understand contracts. |

### Procurement and electricity costs

| Project | Decision | My contribution |
| :--- | :--- | :--- |
| **[Load forecasting](./cases/forecasting.md)** | How much energy should we buy and for which periods? | I used time series to forecast demand and inform procurement planning. |
| **[Energy optimisation](./cases/energy-optimization.md)** | Should we buy more energy or change the allocation of existing contracts? | I built models to reconcile contracts with metered consumption across sites and assess tariff options. |
| **[Prices and tariff flags](./cases/pld-and-tariff-flags.md)** | How do we estimate the cost of an hourly shortfall or a surcharge on the bill? | I analysed hourly market prices and scenarios for regulated tariff surcharges. |

### Operations and investment

| Project | Decision | My contribution |
| :--- | :--- | :--- |
| **[Vetor](./cases/sector-intelligence.md)** | Where does the power come from as solar output falls? | I built an integrated database of electricity demand, generation by source and power flows between regions. |
| **[Renewable curtailment](./cases/curtailment-and-distribution.md)** | When should a generator revise a plant's delivery forecast? | I compared recurring restrictions by plant and assessed how their timing affects contract exposure. |
| **[Battery storage](./cases/techno-economic-models.md)** | Where should suppliers focus their search for commercial and industrial customers? | I estimated the Brazilian market size and identified priority distribution areas. In a separate study, I assessed investment returns for 12 commercial load profiles. |

## From energy management to applied research

I worked at GV Energy and ENGIE Soluções from June 2014 to February 2025. Early on, I built Excel models to reconcile meter readings with electricity contracts. We later incorporated some of those calculations into [SMART / SIGEnergy](./cases/corporate-energy-management.md).

After moving into market intelligence, I continued to lead development of the system with the IT team. In 2018, I started studying how the timing of electricity use affects tariff choice. That question became the subject of my electrical engineering thesis.

In 2020, while working at ENGIE Soluções, I began assembling the datasets that would become [Vetor](./cases/sector-intelligence.md). I first used them for Power BI dashboards. As I refined the connectors, I began using the data to study how other generators and interregional power flows respond as solar output falls in the late afternoon.

![Projects from 2014 to 2026. Energy management models, the 2017 SMART registration, load profiles since 2018, the first Vetor datasets in 2020, industrial demand in 2022, IPC-Varejista in 2025 and current research.](./figures/evolution-en.svg)

## Selected research in figures

The March dashboard covers conventional CCEE registrations. In June, I added sites registered through the simplified API procedure. The difference between the two totals reflects both the change in coverage and changes in the underlying portfolios.

| [IPC-Varejista](./cases/retail-intelligence.md) | [API registrations](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06-api.md) | [Renewable curtailment](./cases/curtailment-and-distribution.md) |
| :---: | :---: | :---: |
| <a href="https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/ipc-2026-03-p1.png"><img src="https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/ipc-2026-03-p1.png" width="240" alt="March 2026 IPC dashboard with rankings, scatter plot, map and a series covering 38,963 load units"></a> | <a href="https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p2.png"><img src="https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p2.png" width="240" alt="Consumption per load unit of 43.07 MWh for conventional registrations and 29.80 MWh for API registrations"></a> | <a href="https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p3.png"><img src="https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p3.png" width="240" alt="Wind curtailment fell to 3.46 TWh in September while solar rose to 1.65 TWh"></a> |
| The dashboard covers 120 retailers and 38,963 sites. | Average consumption per site was 43.07 MWh for conventional registrations and 29.80 MWh for API registrations. | Combined wind and solar curtailment fell 9.0%. Solar curtailment rose from 1.60 to 1.65 TWh. |
| [March 2026 • PDF](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-03_IPC_Varejista_Felipe_Figueiro.pdf) | [June 2026 • PDF](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf) | [September 2026 • PDF](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/curtailment/2026-09_Curtailment_Felipe_Figueiro.pdf) |

[PUCRS thesis](https://hdl.handle.net/10923/27902) • [Technical Note II](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf) • [Interactive guide](https://axionnenergia.com/leituras/mercado-livre/jornada)

## Academic projects

| Programme | Research topic |
| :--- | :--- |
| [Electrical Engineering, PUCRS (2020)](https://hdl.handle.net/10923/27902) | I compared the load profiles of 12 commercial sites to assess the choice between Brazil’s time-of-use and conventional tariffs. |
| MBA in Leadership, Innovation and Management 4.0, PUCRS (2022) | I proposed a competition among ten industrial sites and simulated a 10% reduction in consumption over three consecutive hours at each site. [Brief in Portuguese (PDF)](./research/2022-gamificacao-gestao-energia/Felipe_Figueiro_Gamificacao_e_Gestao_de_Energia_Sintese.pdf) |
| MBA in Competitive Intelligence and Marketing Innovation, Uniamérica/Descomplica | I studied how genetic algorithms and generative AI could help identify prospective customers in the electricity market. |

[Academic foundations and chronology](./academic-foundations.md).

## Research and regulatory contributions

- In [Technical Note II](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf), I compared tariffs across 499 load profiles. In a [simulation covering 99 representative distribution networks](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/README.md#independent-research-findings), I examined how the timing of demand recovery affects peak load.
- In [Public Consultation 46/2025](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/regulatory-record.md), I proposed using metered consumption to show each customer whether switching tariffs would lower their bill, raise it or leave it unchanged. Brazil’s electricity regulator, ANEEL, cited this proposal in paragraph 203 of Joint Technical Note 14/2026.
- My [power system research](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.md#curtailment-type-iii-plants-and-distribution-coordination) covers curtailment by generation source and an exploratory study of Type III plants.
- In my [retail market research](https://github.com/engineer-insight/brazil-electricity-market/blob/main/README.md#ipc-varejista), I use IPC data to study how lower consumption per site affects the cost of serving a portfolio and what this could mean for retail choice at low voltage.

## Research repositories

[Tariffs and low voltage](https://github.com/engineer-insight/brazil-time-of-use-tariffs) • [Power-system operation and flexibility](https://github.com/engineer-insight/brazil-power-system-flexibility) • [Electricity and retail markets](https://github.com/engineer-insight/brazil-electricity-market)

[Sources and methods](./sources.md) • [Citation guide](./CITATION.md) • [Copyright and permitted use](./COPYRIGHT.md)

**Copyright © 2026 Felipe Figueiró. All rights reserved.** Academic citation with attribution is welcome.
