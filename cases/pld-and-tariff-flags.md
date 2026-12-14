# Electricity price intelligence: PLD and tariff-flag forecasting

**Research initiated around 2018 according to the author's professional recollection, continued at AXIONN since 2025.**  
Nature and status: recurring applied research, methodological development and sector intelligence. The precise starting date still requires a dated record.

[Portfolio](../README.md) · [Português](./pld-and-tariff-flags.pt-BR.md) · [Sources and evidence criteria](../sources.md)

## Engineering and business problem

Anticipating electricity costs requires understanding both the Brazilian short-term settlement price (PLD), relevant to free-market exposure and contracting, and the monthly tariff flags that affect regulated consumers' electricity bills. Both relate to power-system conditions, but they are distinct forecasting targets.

PLD is a price variable with a time resolution and submarket defined by CCEE. Tariff flags are monthly regulatory decisions by ANEEL under the triggering rules applicable to each period. Risk assessments must distinguish these two mechanisms.

## Research, development and improvements

Monitoring and forecasting PLD and, especially, tariff flags constitute a long-running research area originating during the GV Energy/ENGIE Soluções career. Experience in mathematical modeling, operations research and statistics expanded at AXIONN through organized sector datasets and Vetor.

The work connects price monitoring with hydrological conditions, system operations, the Monthly Operation Program (PMO) and interpretation of applicable flag-triggering rules. Its development follows changes in price formation and regulation. CCEE's historical dataset distinguishes weekly prices through 2020 from hourly prices beginning in 2021; comparisons and models must account for this change in resolution.

Tariff-flag forecasting should be approached as regulatory-scenario classification rather than simple extrapolation of historical flag categories. InfoBandeira bulletins document calculations and criteria involving PLD and hydrological risk. Period-specific regulatory versions are essential to retrospective interpretation. Proprietary algorithms and historical model implementations remain private.

## Business application and industry contribution

The two areas are complementary. In the free market, PLD analysis informs risk assessments, contractual exposure and contracting scenarios. In the regulated market, anticipating tariff flags supports assessment of bill impacts and consumer energy-cost planning. Both inform communication of energy scenarios in consulting and market intelligence.

Independent work also contributes to sector analysis of electricity prices and system conditions. The public examples below demonstrate industry engagement and analytical application; they do not establish historical forecast accuracy or client-specific financial outcomes.

## Public evidence and limitations

| Record | Evidence |
| :--- | :--- |
| [Jornal Pequeno, 22 September 2025](https://jornalpequeno.com.br/2025/09/22/ons-garante-energia-ate-2026/) | Attribution of PLD analysis and discussion of red tariff-flag level 2 risk in the context of system operations. |
| [TAGD — Preço da energia sobe e desafia operação do sistema elétrico, 2026](https://tagdlaw.com.br/preco-da-energia-sobe-e-desafia-operacao-do-sistema-eletrico/) | Reproduction of analysis of observed January 2026 PLD in the Southeast/Central-West submarket. This is observed-price analysis, not validated forecast performance. |

The approximate start date, recurring forecasts and methodological development reflect the author's professional account. A complete dated forecast archive since 2018, hit rates and comparative performance metrics are not presented. The public record is not an audit of client outcomes.

## Criteria for future historical documentation

A retrospective assessment should retain each forecast's issue date, horizon, contemporaneously available information and applicable regulatory version. PLD errors should be assessed by horizon, submarket and time resolution; predicted flag categories should be compared against official decisions, distinguishing category errors and any probability estimates. These criteria guide documentation and do not imply that such tests have already been completed.

## Institutional sources and related research

[CCEE — hourly PLD and weekly historical series](https://dadosabertos.ccee.org.br/dataset/pld_horario) · [CCEE — monthly PLD](https://dadosabertos.ccee.org.br/dataset/pld_media_mensal) · [InfoPLD and bulletin archive](https://www.ccee.org.br/pt/dados-e-analises/dados-pld) · [ANEEL — tariff-flag charges and decisions](https://dadosabertos.aneel.gov.br/dataset/bandeiras-tarifarias) · [ONS open data](https://dados.ons.org.br/).

[Energy demand forecasting](./forecasting.md) · [Vetor](./sector-intelligence.md) · [Tariffs and low voltage](https://github.com/engineer-insight/brazil-time-of-use-tariffs) · [Power-system flexibility](https://github.com/engineer-insight/brazil-power-system-flexibility) · [Electricity and retail markets](https://github.com/engineer-insight/brazil-electricity-market).

---

Documentary applied-research record; neither an official forecast nor a software distribution. [Copyright and permitted use](../COPYRIGHT.md).
