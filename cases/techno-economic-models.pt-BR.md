# Armazenamento de energia e viabilidade econômica

**Felipe Figueiró** • [Portfólio](../README.pt-BR.md) • [English](./techno-economic-models.md) • [Fontes e métodos](../sources.md)

## Experiência em consultoria

Em um projeto de consultoria, dimensionei o mercado brasileiro de sistemas de armazenamento em baterias (BESS) para consumidores comerciais e industriais. Estimei quanta energia esses consumidores poderiam deslocar ao longo do dia e avaliei a viabilidade econômica das aplicações. Com base nessa análise, indiquei áreas de concessão prioritárias para a prospecção.

## Pesquisa independente sobre o investimento em baterias

Uma empresa que consegue transferir parte do consumo para fora da ponta já pode reduzir a fatura antes de comprar uma bateria. Se a análise atribuir toda essa economia ao equipamento, o retorno do investimento ficará superestimado.

Na simulação que publiquei na [Nota Técnica II](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf), calculei primeiro quanto a empresa poderia economizar ao mudar os horários de consumo. Depois, avaliei **quanto a bateria acrescentaria à economia já obtida com o reagendamento**.

### A escolha da tarifa muda o ponto de partida

Simulei 12 perfis comerciais do subgrupo B3 da Energisa Minas Rio, todos com consumo de 12 MWh e geração solar local de 6 MWh por ano. Em cada perfil, desloquei 15% da energia consumida na ponta para outros horários.

Sob tarifa exclusivamente horária, a economia mediana com o reagendamento foi de **R$ 207,45 por ano**. No cenário em que os consumidores elegíveis podiam optar por uma tarifa plana hipotética, a mediana ficou em **R$ 25,63 por ano**. A diferença depende das opções de tarifa disponíveis antes e depois da mudança de horário.

### Quanto o custo da bateria altera a decisão?

Com as cargas já reagendadas, simulei a arbitragem tarifária com uma bateria de 2 kW de potência e 8 kWh de capacidade nominal. Mantive os perfis e o equipamento constantes e variei o investimento inicial.

| Investimento inicial | Perfis com valor presente líquido (VPL) positivo |
| ---: | ---: |
| R$ 12.000 | 2 de 12 |
| R$ 12.600 | 1 de 12 |
| R$ 13.200 | 0 de 12 |

A R$ 12 mil, os dois VPLs positivos foram de **R$ 360,49 e R$ 787,35** em 15 anos. Com um investimento inicial 10% maior, nenhum dos 12 perfis apresentou VPL positivo.

Para avaliar uma proposta de armazenamento, a primeira comparação é entre as tarifas disponíveis e os horários em que a empresa consegue operar. Com essa referência, é possível verificar se a economia adicional da bateria justifica o preço cotado para aquela unidade.

[![Página 12 da Nota Técnica II com a economia do reagendamento por cenário tarifário e a sensibilidade do VPL da bateria ao investimento inicial](../figures/bess-2026-12-p12.png)](../figures/bess-2026-12-p12.png)

[Nota Técnica II, revisão 3, p. 12](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf)

### Premissas do ensaio

Simulei dois anos com opção de escolha da tarifa e os 13 anos seguintes sob tarifa horária. Adotei taxa real de desconto de 6% ao ano, custo operacional anual de 0,5% do investimento e degradação por ciclos. Simulei a recarga pela rede entre 0h e 4h. Mantive os preços e os parâmetros de geração distribuída (GD II) nos níveis de 2026.

O ensaio considera apenas arbitragem tarifária. A recarga com excedente solar, outras receitas e mudanças futuras na cobrança do Fio B exigiriam cenários próprios.

[Metodologia tarifária](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/methodology.pt-BR.md) • [Outras publicações](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/README.md)

---

[Direitos e condições de uso](../COPYRIGHT.md)
