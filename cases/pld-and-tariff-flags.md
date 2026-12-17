# ![Electricity settlement prices and tariff-flag forecasting in Brazil](../assets/cases/pld-and-tariff-flags-en.png)

**Felipe Figueiró** • [Portfolio](../README.md) • [Português](./pld-and-tariff-flags.pt-BR.md) • [Sources and methods](../sources.md)

Over the first 26 days of November 2026, Brazil’s short-term settlement price (PLD) in the Southeast/Central-West submarket rose by an average of **BRL 0.77/MWh** compared with the same days in October. At 8 p.m., the average increase was **BRL 113.47/MWh**.

In the [26 November edition of my newsletter](https://github.com/engineer-insight/brazil-electricity-market/blob/main/newsletter/README.md), I compared hourly prices to estimate what that difference could mean for an electricity retailer.

## The cost of a short position at 8 p.m.

| Average PLD in SE/CO (BRL/MWh) | 1–26 October | 1–26 November | Change |
| :--- | ---: | ---: | ---: |
| All hours | 88.92 | 89.69 | +0.77 |
| 6 p.m. | 299.51 | 212.64 | −86.87 |
| 8 p.m. | 163.53 | 277.00 | +113.47 |

A retailer short **1 MWh at 8 p.m. each day** in both periods would have paid about **BRL 2,950 more** in November. For this example, I multiplied the 26 MWh shortfall by the increase in the average 8 p.m. price. The effect on a customer’s bill depends on the contract.

At 6 p.m., prices fell. Before adjusting energy purchases, a retailer needs to identify the hours when demand across its portfolio exceeds contracted supply. An [hourly energy balance](./energy-optimization.md) reveals those gaps.

## From monitoring prices to forecasting tariff flags

I began tracking PLD and tariff flags around 2018 during my time at GV Energy and ENGIE Soluções. In 2021, I started producing a weekly PLD analysis. In 2025, the work became a newsletter.

I used [Vetor](./sector-intelligence.md) to organise price and operating data for Brazil’s interconnected power system. I examined price movements alongside hydrological conditions and the system operator’s monthly operating programme (PMO). How a customer buys electricity determines which costs to assess.

**In the free market**, I assess exposure by hour and submarket to compare procurement options. When working with long price series from Brazil’s electricity market clearing house (CCEE), I account for the change from weekly PLD through 2020 to hourly PLD in 2021.

**In the regulated market**, customers need to budget for a potential surcharge on their next bill. I assess which tariff flags are consistent with different PLD and hydrological risk scenarios under the rules for each period. The InfoBandeira bulletins document the calculations. Brazil’s electricity regulator, ANEEL, sets the flag each month.

## Published market analysis

| Publication | What the analysis covers |
| :--- | :--- |
| [Jornal Pequeno, 22 September 2025](https://jornalpequeno.com.br/2025/09/22/ons-garante-energia-ate-2026/) | The article cites my analysis of PLD and the risk of a level 2 red tariff flag in light of operating conditions. |
| [TAGD, Preço da energia sobe e desafia operação do sistema elétrico, 2026](https://tagdlaw.com.br/preco-da-energia-sobe-e-desafia-operacao-do-sistema-eletrico/) | The article reproduces my calculation and analysis of observed January 2026 PLD in the Southeast/Central-West submarket. |
| [Inteligência do Setor Elétrico, 26 November 2026](https://www.linkedin.com/pulse/outubro-fecha-com-pld-menor-novembro-tem-alta-das-17h-felipe-figueir%C3%B3-qpfjf) | The edition comparing October and November also records my December 2026 PLD forecast as issued. |

The October and November prices in this comparison were already available when I published the analysis. Measuring forecast accuracy requires comparing the original forecast with the observed outcome for the same period. For tariff flags, the assessment must also account for the rules in effect at the time.

## Institutional sources and related research

[CCEE hourly PLD and weekly historical series](https://dadosabertos.ccee.org.br/dataset/pld_horario) • [CCEE monthly PLD](https://dadosabertos.ccee.org.br/dataset/pld_media_mensal) • [InfoPLD and bulletin archive](https://www.ccee.org.br/pt/dados-e-analises/dados-pld) • [ANEEL tariff-flag charges and decisions](https://dadosabertos.aneel.gov.br/dataset/bandeiras-tarifarias) • [ONS open data](https://dados.ons.org.br/)

[Energy demand forecasting](./forecasting.md) • [Vetor](./sector-intelligence.md) • [Tariffs and low voltage](https://github.com/engineer-insight/brazil-time-of-use-tariffs) • [Power-system flexibility](https://github.com/engineer-insight/brazil-power-system-flexibility) • [Electricity and retail markets](https://github.com/engineer-insight/brazil-electricity-market)

---

[Copyright and permitted use](../COPYRIGHT.md)
