# ![Energy optimisation for customers with multiple sites](../assets/cases/energy-optimization-en.png)

**Felipe Figueiró** • Energy management and consulting since 2014

[Portfolio](../README.md) • [Português](./energy-optimization.pt-BR.md) • [Sources and methods](../sources.md)

## Contracts and load profiles

A company may have contracted enough energy for the month and still have surpluses at some sites and shortfalls at others. Before recommending another purchase, we needed to know how much of the shortfall the customer could cover under existing contracts.

In 2014, I started building energy balance models in Excel for customers in Brazil’s free electricity market. As I reconciled metered consumption across multiple sites with volumes from different contracts, I refined the allocation algorithms to compare the cost of the options each contract allowed.

## Energy allocation models

| Decision | What I modelled |
| :--- | :--- |
| Transfers between sites | How much of one site’s surplus could cover another’s shortfall where the contract allowed transfers. |
| Monthly allocation | How to distribute contracted energy across months in line with the [load forecast](./forecasting.md). |
| Hourly allocation | Which hours showed a surplus or shortfall against actual consumption and how that affected cost. |

## Portfolio management

The energy balances showed the team where shortfalls remained after reallocation and helped us assess how much additional energy each customer might need to buy. In my independent consulting work, I continue to compare procurement scenarios and monthly allocations.

I worked with the technology and operations teams to incorporate some of these calculations into [SMART / SIGEnergy](./corporate-energy-management.md). With hourly meter readings from Brazil’s electricity trading chamber (CCEE), the team could check energy balances directly in the system. Other teams took over maintenance of the spreadsheets still in use.

## From tariff choice to demand flexibility

For medium- and high-voltage customers in Brazil’s Group A, I also assessed contracted demand and tariff options. To determine the right capacity for each site, I weighed the cost of unused capacity against the risk of charges for exceeding contracted demand.

In 2018, I began studying load profiles alongside my consulting work. For stores connected at low voltage, I wanted to know which sites in the same chain would benefit from switching tariffs. In my [2020 electrical engineering thesis at PUCRS](https://hdl.handle.net/10923/27902), I found that **Brazil’s time-of-use White Tariff was economically viable at 4 of the 12 commercial sites** I analysed. The timing of electricity use varied from store to store.

In my [2022 study of gamification in energy management](../research/2022-gamificacao-gestao-energia/Felipe_Figueiro_Gamificacao_e_Gestao_de_Energia_Sintese.pdf), I used hourly CCEE meter readings to build baseline profiles for ten industrial sites. For each site, I simulated a 10% reduction during the three consecutive hours with the highest consumption. The study did not test how customers would respond to the incentive.

## When site and network peaks differ

I used each industrial site’s peak to decide when customers could earn points. That peak might fall outside the hours when the network most needs relief. And if several companies resume consumption at the same time, they could create a new peak.

In 2026, I studied this effect using 99 representative distribution network load profiles. In one simulation, I shifted 20% of peak-period energy to a window starting at noon. When I spread that energy over two hours, **37 of the 99 profiles** exceeded their original peak. When I concentrated the same energy in 30 minutes, **93 of the 99** did.

[![Restoring demand from noon raised the peak in 37 of 99 representative network profiles over two hours and 93 over half an hour.](https://raw.githubusercontent.com/engineer-insight/brazil-time-of-use-tariffs/main/figures/network-peak-sensitivity-en.svg)](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf)

When scheduling flexible loads, it is worth checking how much the customer could save and what happens to network demand when those loads come back on. The results describe simulated profiles. Identifying overloads on an actual feeder would require information about its operating conditions and limits.

[Tariff research](https://github.com/engineer-insight/brazil-time-of-use-tariffs) • [Research timeline and academic work](../academic-foundations.md)

---

[Copyright and permitted use](../COPYRIGHT.md)
