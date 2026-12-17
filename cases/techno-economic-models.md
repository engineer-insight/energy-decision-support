# ![Commercial and industrial battery storage](../assets/cases/techno-economic-models-en.png)

**Felipe Figueiró** • [Portfolio](../README.md) • [Português](./techno-economic-models.pt-BR.md) • [Sources and methods](../sources.md)

**Market intelligence and go-to-market strategy**

A delivery company is electrifying its fleet. Which depots would benefit from a stationary battery?

From 2014 to 2025, I worked with large electricity customers at GV Energy and ENGIE Soluções. Today I draw on that experience and public data to study Brazil’s battery storage market.

## How much time is there between trips?

Two depots with medium-voltage connections have the same number of vehicles. At each site, the grid can supply up to 150 kW for charging, and the chargers need 600 kWh before departure.

### Fleet charging · Illustrative example

| Depot 1 · Overnight charging | Depot 2 · Between trips |
| :--- | :--- |
| **8 hours / 75 kW on average** | **2 hours / 300 kW on average** |
| The operator can spread charging across the night and stay within the connection limit. | The grid can supply at most 300 kWh in two hours, leaving a shortfall of 300 kWh. |

[Technical reference · U.S. DOE](https://afdc.energy.gov/vehicles/electric-fleets)

Charging from the grid alone would take at least four hours. At the second depot, I would first check whether the vehicles could return earlier or leave later.

If the two-hour window is fixed, I would compare costs and lead times for a grid upgrade and a stationary battery, checking that the site has enough time and power to recharge it.

I would prioritize the second depot for a feasibility study if waiting for a grid upgrade could delay the fleet rollout. I compare these constraints across regions and industries to help suppliers decide where to look for customers and what to offer each segment.

> [ICCT · São Paulo, 2026 · p. 11](https://theicct.org/wp-content/uploads/2026/04/ID-563-%E2%80%93-SP-bus-charging-PT_ZEBRA_final-1.pdf#page=13) · In ICCT simulations, two depots had a peak demand of about 2.3 MW. One served 132 electric buses and the other served 50.

## Independent research · Low voltage

### How sensitive is the investment to battery cost?

[Technical Note II: Hora Certa e participação da baixa tensão (in Portuguese)](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf#page=12)

I modeled 12 B3 commercial profiles in Energisa Minas Rio’s area, each with 12 MWh of annual use and 6 MWh of solar generation per year. After shifting 15% of peak usage off-peak, I tested a 2 kW, 8 kWh battery charged from the grid from midnight to 4 a.m.

| Upfront cost | BRL 12,000 | BRL 12,600 | BRL 13,200 |
| :--- | ---: | ---: | ---: |
| **Profiles with positive NPV** | 2 of 12 | 1 of 12 | 0 of 12 |

Tariff arbitrage at a 6% real discount rate. Two years of tariff choice followed by 13 years of time-of-use pricing.

[Results, p. 12](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf#page=12) · [Assumptions, p. 14](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf#page=14)

## Publications and regulatory submissions

- **PUCRS · 2020** · [Load profiles and tariff choice at commercial sites](https://repositorio.pucrs.br/dspace/bitstream/10923/27902/1/2020_2_FELIPE_ALVES_FIGUEIRO_TCC.pdf)
- **EnergyChannel · 2026** · [Capacity auctions and the outlook for battery storage](https://www.energychannel.co/post/lrcap-mar%C3%A7o-2026-o-que-os-leil%C3%B5es-de-capacidade-revelam-sobre-o-pr%C3%B3ximo-passo-do-sistema-el%C3%A9trico-b)
- **Canal Solar · 2026** · [When customer flexibility also benefits the power system](https://canalsolar.com.br/quando-flexibilidade-consumidor-tambem-benefecia-sistema/)
- **ANEEL · CP 33/2026** · [Technical submission on verifying distributed energy resource response](https://github.com/engineer-insight/engineer-insight/blob/main/regulatory/README.md)

---

[Copyright and permitted use](../COPYRIGHT.md)
