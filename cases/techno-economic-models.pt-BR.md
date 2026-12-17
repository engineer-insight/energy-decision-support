# ![BESS no comércio e na indústria](../assets/cases/techno-economic-models-pt.png)

**Felipe Figueiró** • [Portfólio](../README.pt-BR.md) • [English](./techno-economic-models.md) • [Fontes e métodos](../sources.md)

**Inteligência de mercado e estratégia comercial**

Uma transportadora vai eletrificar a frota. Em quais garagens faria sentido instalar uma bateria estacionária?

De 2014 a 2025, trabalhei com grandes consumidores na GV Energy e na ENGIE Soluções. Hoje, combino essa experiência com dados públicos para estudar o mercado de baterias no Brasil.

## Quanto tempo há entre uma viagem e outra?

Duas garagens atendidas em média tensão têm o mesmo número de veículos. Em cada uma, a rede oferece até 150 kW para recarga e os carregadores precisam receber 600 kWh antes da saída.

### Recarga de frotas · Exemplo hipotético

| Garagem 1 · Recarga durante a noite | Garagem 2 · Intervalo entre viagens |
| :--- | :--- |
| **8 horas / 75 kW em média** | **2 horas / 300 kW em média** |
| A equipe pode distribuir a recarga ao longo da noite e respeitar o limite da conexão. | Em duas horas, a rede fornece no máximo 300 kWh. Ainda faltam 300 kWh. |

[Referência técnica · U.S. DOE](https://afdc.energy.gov/vehicles/electric-fleets)

Só com a rede, a recarga levaria pelo menos quatro horas. Na segunda garagem, eu verificaria se a transportadora consegue antecipar o retorno dos veículos ou adiar a próxima saída.

Se o intervalo de duas horas for fixo, compararia o custo e o prazo de ampliar a conexão com os de instalar uma bateria estacionária. Verificaria também se há tempo e potência para recarregá-la.

Eu priorizaria a segunda garagem para um estudo de viabilidade se a ampliação da conexão pudesse atrasar a entrada da frota em operação. Comparo essas restrições entre regiões e setores para orientar os fornecedores sobre onde prospectar e o que oferecer a cada segmento.

> [ICCT · São Paulo, 2026 · p. 11](https://theicct.org/wp-content/uploads/2026/04/ID-563-%E2%80%93-SP-bus-charging-PT_ZEBRA_final-1.pdf#page=13) · Nas simulações do ICCT, duas garagens atingiram cerca de 2,3 MW de potência máxima. Uma operava com 132 ônibus elétricos e a outra, com 50.

## Pesquisa independente · Baixa tensão

### Quanto o retorno da bateria depende do investimento inicial?

[Nota Técnica II · Hora Certa e participação da baixa tensão](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf#page=12)

Na Nota Técnica II, simulei 12 perfis comerciais B3 da Energisa Minas Rio, cada um com 12 MWh de consumo e 6 MWh de geração solar por ano. Depois de deslocar 15% do consumo da ponta para outros horários, avaliei uma bateria de 2 kW e 8 kWh nominais, com recarga pela rede entre 0h e 4h.

| Investimento inicial | R$ 12.000 | R$ 12.600 | R$ 13.200 |
| :--- | ---: | ---: | ---: |
| **Perfis com VPL positivo** | 2 de 12 | 1 de 12 | 0 de 12 |

Arbitragem tarifária. Taxa de desconto real de 6% a.a. Dois anos de escolha e 13 de tarifa horária.

[Resultados, p. 12](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf#page=12) · [Premissas, p. 14](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf#page=14)

## Publicações e contribuições

- **PUCRS · 2020** · [Curvas de carga e escolha tarifária no comércio](https://repositorio.pucrs.br/dspace/bitstream/10923/27902/1/2020_2_FELIPE_ALVES_FIGUEIRO_TCC.pdf)
- **EnergyChannel · 2026** · [Leilões de capacidade e perspectivas para o armazenamento](https://www.energychannel.co/post/lrcap-mar%C3%A7o-2026-o-que-os-leil%C3%B5es-de-capacidade-revelam-sobre-o-pr%C3%B3ximo-passo-do-sistema-el%C3%A9trico-b)
- **Canal Solar · 2026** · [Quando a flexibilidade do consumidor também beneficia o sistema](https://canalsolar.com.br/quando-flexibilidade-consumidor-tambem-benefecia-sistema/)
- **ANEEL · CP 33/2026** · [Contribuição técnica sobre verificação da resposta de recursos energéticos distribuídos](https://github.com/engineer-insight/engineer-insight/blob/main/regulatory/README.pt-BR.md)

---

[Direitos e condições de uso](../COPYRIGHT.md)
