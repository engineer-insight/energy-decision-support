# ![SMART / SIGEnergy](../assets/cases/corporate-energy-management-en.png)

**Building an energy management system for customers with multiple sites**

Felipe Figueiró | GV Energy and ENGIE Soluções

[Portfolio](../README.md) · [Português](./corporate-energy-management.pt-BR.md) · [Operational impact](#what-changed-for-staff-and-customers) · [Authorship](#software-registration-and-authorship)

## Serving a growing customer base

When a large retail chain became a GV Energy customer, each new site meant another electricity bill to read, check and include in the monthly report. Our team entered the data in spreadsheets. To serve more sites, we needed to cut down on repetitive work at the end of each month.

I helped design SMART and led the technical work. As product owner and project manager, I worked with users to decide what the first release needed to do. We started by automating data capture from electricity bills and building a billing history for each site.

![SMART combined bills, hourly meter readings from CCEE and contract terms. Staff could retrieve past bills and calculate hourly energy balances. Customers could track consumption by site.](../figures/smart-en.svg)

*I built and refined models in Excel. We incorporated some of those calculations into SMART, and other teams took over maintenance of the spreadsheets still in use.*

## From bill processing to customer dashboards

I tested and procured a third-party service that collected electricity bills and extracted data using optical character recognition (OCR). I helped integrate it into SMART. The team could then use the same records to check charges, analyse seasonal consumption patterns and prepare customer dashboards.

## The engineering behind SMART

In my consulting work, I had already built spreadsheets to simulate procurement scenarios, assess contracted demand and compare tariffs. I used [energy balance models](./energy-optimization.md) to reconcile metered usage across sites with volumes from multiple contracts. The calculations covered transfers between sites, the allocation of contracted energy across months and its distribution across hours.

**Even when monthly totals match, consumption can exceed the contracted volume in some hours and fall short in others.** To identify these differences, we brought hourly meter readings into SMART through the API of Brazil’s electricity trading chamber (CCEE) and implemented the energy balance calculations in the system.

## Product management and technical leadership

I worked directly with customers, operations staff and developers to define requirements and decide which features to build first. I translated mathematical models, contract terms and electricity market rules into calculation specifications for the developers.

I wrote scripts, organised the work on a Kanban board and oversaw testing and validation with users. When regulations changed, we assessed which calculations and processes needed updating.

We also evaluated third-party software for back-office operations. Some of the needs we identified during that review shaped the features we built into SMART.

## What changed for staff and customers

| Area | Impact |
| :--- | :--- |
| Growth | Automation allowed the team to serve more sites with less manual work per bill. |
| Accuracy | Reusing the data captured from bills reduced transcription errors. |
| Operational continuity | Staff could look up records by site and relied less on individual files and competing versions of the same spreadsheet. |
| Customer service | Staff could respond more quickly. Customers could track changes in electricity use at each site through their dashboards. |
| New projects | Reusing existing data, integrations and calculations shortened the time needed to develop new analyses and services. |

## Data management and handover

I set up the Data Management team, which grew to **four people**. We brought together telemetry, billing and other operational data. The team became responsible for data quality and for making those records available to energy managers and customer service staff.

The work began at GV Energy and continued at ENGIE Soluções. After moving into market intelligence, I continued to lead development of SMART with the IT team. I later helped hand over operations and maintenance to the teams that took the system forward.

## Software registration and authorship

Brazil’s National Institute of Industrial Property (INPI) lists me as one of six creators of **SIG ENERGY / SMART DATA**, software registration **BR 51 2017 000285-1**. GV Energia Comércio e Serviços Ltda. holds the registration.

| INPI notice | Publication date | Industrial Property Journal |
| :--- | :--- | :--- |
| Application for registration | 11 April 2017 | [No. 2,414, p. 7](https://revistas.inpi.gov.br/pdf/Programa_de_computador2414.pdf#page=7) |
| Grant of registration | 30 May 2017 | [No. 2,421, pp. 308–309](https://revistas.inpi.gov.br/pdf/Programa_de_computador2421.pdf#page=308) |

[Lattes CV](https://lattes.cnpq.br/5377588541788563) · [Registration and sources](../sources.md#smart)

## Related work

[Energy optimisation](./energy-optimization.md) · [Load forecasting](./forecasting.md) · [Energy service design](./commercial-intelligence.md)

---

[Copyright and permitted use](../COPYRIGHT.md)
