# Electricity price intelligence: PLD and tariff-flag forecasting

**Felipe Figueiró** · Price analysis since approximately 2018

[Portfolio](../README.md) · [Português](./pld-and-tariff-flags.pt-BR.md) · [Sources and methods](../sources.md)

## Engineering and business problem

Anticipating electricity costs requires understanding both the Brazilian short-term settlement price (PLD), relevant to free-market exposure and contracting, and the monthly tariff flags that affect regulated consumers' electricity bills. Both relate to power-system conditions, but they are distinct forecasting targets.

PLD is a price variable with a time resolution and submarket defined by CCEE. Tariff flags are monthly regulatory decisions by ANEEL under the triggering rules applicable to each period. Risk assessments must distinguish these two mechanisms.

## Research, development and improvements

I began tracking tariff flags and PLD at GV Energy and ENGIE Soluções. I used Vetor to organise operating and price series and examine how system conditions affect electricity costs.

The work connects price monitoring with hydrological conditions, system operations, the Monthly Operation Program (PMO) and interpretation of applicable flag-triggering rules. Its development follows changes in price formation and regulation. CCEE's historical dataset distinguishes weekly prices through 2020 from hourly prices beginning in 2021; comparisons and models must account for this change in resolution.

Tariff-flag forecasting should be approached as regulatory-scenario classification rather than simple extrapolation of historical flag categories. InfoBandeira bulletins document calculations and criteria involving PLD and hydrological risk. Period-specific regulatory versions are essential to retrospective interpretation.

## Business application and industry contribution

The two areas are complementary. In the free market, PLD analysis informs risk assessments, contractual exposure and contracting scenarios. In the regulated market, anticipating tariff flags supports assessment of bill impacts and consumer energy-cost planning. Both inform communication of energy scenarios in consulting and market intelligence.

## Published market analysis

| Record | Evidence |
| :--- | :--- |
| [Jornal Pequeno, 22 September 2025](https://jornalpequeno.com.br/2025/09/22/ons-garante-energia-ate-2026/) | Attribution of PLD analysis and discussion of red tariff-flag level 2 risk in the context of system operations. |
| [TAGD — Preço da energia sobe e desafia operação do sistema elétrico, 2026](https://tagdlaw.com.br/preco-da-energia-sobe-e-desafia-operacao-do-sistema-eletrico/) | Reproduction of analysis of observed January 2026 PLD in the Southeast/Central-West submarket. This is observed-price analysis, not validated forecast performance. |
| [Inteligência do Setor Elétrico, 26 November 2026](https://www.linkedin.com/pulse/outubro-fecha-com-pld-menor-novembro-tem-alta-das-17h-felipe-figueir%C3%B3-qpfjf) | My newsletter compares hourly settlement prices in the Southeast/Central-West submarket over the first 26 days of October and November and records the December forecast as issued. [Retail exposure example](https://github.com/engineer-insight/brazil-electricity-market/blob/main/newsletter/README.md). |

Assessing forecast accuracy requires comparing each original forecast with the observed outcome over the same horizon.

## Institutional sources and related research

[CCEE — hourly PLD and weekly historical series](https://dadosabertos.ccee.org.br/dataset/pld_horario) · [CCEE — monthly PLD](https://dadosabertos.ccee.org.br/dataset/pld_media_mensal) · [InfoPLD and bulletin archive](https://www.ccee.org.br/pt/dados-e-analises/dados-pld) · [ANEEL — tariff-flag charges and decisions](https://dadosabertos.aneel.gov.br/dataset/bandeiras-tarifarias) · [ONS open data](https://dados.ons.org.br/).

[Energy demand forecasting](./forecasting.md) · [Vetor](./sector-intelligence.md) · [Tariffs and low voltage](https://github.com/engineer-insight/brazil-time-of-use-tariffs) · [Power-system flexibility](https://github.com/engineer-insight/brazil-power-system-flexibility) · [Electricity and retail markets](https://github.com/engineer-insight/brazil-electricity-market).

---

[Copyright and permitted use](../COPYRIGHT.md).
