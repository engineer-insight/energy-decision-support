# Battery storage and investment feasibility

**Felipe Figueiró** • [Portfolio](../README.md) • [Português](./techno-economic-models.pt-BR.md) • [Sources and methods](../sources.md)

## Consulting experience

I estimated the size of Brazil’s market for commercial and industrial battery energy storage systems (BESS). I assessed how much electricity customers could shift within a day and whether storage made economic sense for those applications. I used the findings to recommend which distribution areas to prioritise for business development.

## Independent research on battery investment

A business that can move some of its electricity use outside peak hours may already be able to lower its bill before buying a battery. Crediting those savings to the battery would overstate the return on investment.

In the simulation I published in [Technical Note II](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf), I first estimated how much the business could save by rescheduling demand. I then calculated **how much more it could save by adding a battery**.

### How tariff choice changes the baseline

I modelled 12 commercial load profiles in the B3 tariff group in Energisa Minas Rio’s distribution area. Each profile used 12 MWh of electricity and generated 6 MWh of on-site solar power per year. For each one, I moved 15% of peak-period energy use to other hours.

With only time-of-use pricing available, median annual savings from rescheduling were **BRL 207.45**. When eligible customers could also choose a hypothetical flat rate, median annual savings were **BRL 25.63**. The value of the same change in schedule depended on the tariff options available before and after the shift.

### How sensitive are returns to battery costs?

Using the revised schedules, I modelled tariff arbitrage with a 2 kW battery rated at 8 kWh of storage. I varied the upfront cost while holding the load profiles and battery specifications constant.

| Upfront investment | Profiles with positive net present value (NPV) |
| ---: | ---: |
| BRL 12,000 | 2 of 12 |
| BRL 12,600 | 1 of 12 |
| BRL 13,200 | 0 of 12 |

At BRL 12,000, the two positive NPVs over 15 years were **BRL 360.49 and BRL 787.35**. A 10% increase in upfront cost left none of the 12 profiles with a positive NPV.

The first step in assessing a storage proposal is to compare the available tariffs against the operating schedules a business can accommodate. That baseline makes it possible to assess whether the additional savings from storage justify the quoted price at a particular site.

[![Technical Note II, page 12, showing savings from rescheduling under each tariff scenario and the sensitivity of battery NPV to upfront cost](../figures/bess-2026-12-p12.png)](../figures/bess-2026-12-p12.png)

[Technical Note II, revision 3, p. 12, in Portuguese](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf)

### Model assumptions

The model allowed customers to choose their tariff for two years, followed by 13 years on time-of-use pricing. I used a 6% annual real discount rate, annual operating costs of 0.5% of upfront investment and degradation from battery cycling. The battery charged from the grid between midnight and 4 a.m. I held prices and Brazil’s GD II distributed generation parameters at 2026 levels.

The model covered tariff arbitrage alone. Charging from surplus solar output, earning additional revenue and accounting for future changes to the Fio B distribution charge would each require separate scenarios.

[Tariff methodology](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/methodology.md) • [Other publications](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/README.md)

---

[Copyright and permitted use](../COPYRIGHT.md)
