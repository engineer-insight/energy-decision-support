# Battery storage and investment feasibility

**Felipe Figueiró** · [Portfolio](../README.md) · [Português](./techno-economic-models.pt-BR.md) · [Sources and methods](../sources.md)

## How sensitive are returns to battery costs?

In **independent research**, I simulated tariff arbitrage for 12 B3 commercial profiles in the Energisa Minas Rio distribution area. Each consumed 12 MWh per year and generated 6 MWh of local solar energy. After shifting 15% of peak-period energy, I evaluated a 2 kW battery with 8 kWh of nominal capacity.

I separated the savings from rescheduling demand from the incremental benefit of storage. Holding battery capacity and load profiles constant, I varied the initial investment to identify which profiles still produced a positive net present value.

[![Technical Note II, page 12, showing load shifting savings and the effect of battery cost on net present value](../figures/bess-2026-12-p12.png)](../figures/bess-2026-12-p12.png)

[Technical Note II, revision 3, p. 12 · Independent research in Portuguese](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf)

| Upfront investment | Profiles with positive net present value (NPV) |
| ---: | ---: |
| BRL 12,000 | 2 of 12 |
| BRL 12,600 | 1 of 12 |
| BRL 13,200 | 0 of 12 |

At BRL 12,000, the two positive NPVs were **BRL 360.49 and BRL 787.35**. A 10% increase in upfront cost left no profile with positive NPV. A useful starting point is to estimate the savings achievable through load shifting alone.

### Model assumptions

The 15-year horizon included two years of tariff choice followed by 13 years on time-of-use pricing. I used a 6% annual real discount rate, annual operating costs of 0.5% of investment and cycle degradation. The battery charged from the grid between midnight and 4 a.m. I held prices and Brazil’s GD II distributed generation parameters at 2026 levels.

Only tariff arbitrage was included. Additional revenues, charging from surplus solar output and changes in network charges would require separate scenarios.

[Technical Note II, p. 12](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf) · [Tariff methodology](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/methodology.md) · [Other publications](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/README.md)

## Consulting experience

I also conducted a market study on energy storage applications in Brazil. All numerical results on this page come from the independent research published in Technical Note II.

---

[Copyright and permitted use](../COPYRIGHT.md).
