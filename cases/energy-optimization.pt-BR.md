# ![Otimização energética em carteiras com várias unidades](../assets/cases/energy-optimization-pt.png)

**Felipe Figueiró** • Gestão de energia e consultoria desde 2014

[Portfólio](../README.pt-BR.md) • [English](./energy-optimization.md) • [Fontes e métodos](../sources.md)

## Contratos e perfis de consumo

Uma empresa pode ter contratado energia suficiente para o mês e, ainda assim, encontrar sobras em algumas unidades e déficits em outras. Antes de recomendar uma nova compra, precisávamos entender quanto da diferença poderia ser resolvido com os contratos que o cliente já tinha.

Em 2014, comecei a desenvolver modelos de balanço de energia em Excel para atender consumidores do mercado livre. Conforme passei a conciliar o consumo de várias unidades com os volumes de diferentes contratos, aperfeiçoei os algoritmos de alocação para comparar o custo das alternativas que cada contrato permitia.

## Modelos de alocação de energia

| Decisão | O que simulei |
| :--- | :--- |
| Repasses internos | Quanto da sobra de uma unidade poderia cobrir o déficit de outra, quando o contrato permitia o repasse. |
| Sazonalização | Como distribuir a energia contratada entre os meses conforme a [previsão de consumo](./forecasting.pt-BR.md). |
| Modulação | Em quais horas o volume alocado ficava acima ou abaixo do consumo e como isso afetava o custo. |

## Gestão de carteiras

Com os balanços, a equipe conseguia identificar onde ainda faltava energia após os ajustes e avaliar a necessidade de compra para cada cliente. Na consultoria independente, continuo a comparar cenários de contratação e sazonalização.

Com as equipes de tecnologia e operação, incorporei parte dos cálculos ao [SMART / SIGEnergy](./corporate-energy-management.pt-BR.md). A integração com as medições horárias da CCEE permitiu conferir os balanços no próprio sistema. Outras áreas assumiram a manutenção das planilhas que continuaram em uso.

## Da escolha da tarifa à flexibilidade do consumo

Para consumidores do Grupo A, também avaliei a demanda contratada e as modalidades tarifárias. Ao dimensionar a demanda de cada unidade, comparei o custo de manter capacidade ociosa com o risco de pagar por ultrapassagens.

Em 2018, comecei a estudar as curvas de carga em paralelo à consultoria. Na baixa tensão, queria entender em quais lojas de uma mesma rede a mudança de tarifa faria sentido. No [TCC de Engenharia Elétrica da PUCRS, em 2020](https://hdl.handle.net/10923/27902), a **Tarifa Branca se mostrou economicamente viável em 4 das 12 unidades comerciais** que analisei. Comparar as curvas de carga das lojas permitiu identificar onde valia a pena mudar de tarifa.

Em 2022, no [estudo de gamificação da gestão de energia](../research/2022-gamificacao-gestao-energia/Felipe_Figueiro_Gamificacao_e_Gestao_de_Energia_Sintese.pdf), usei medições horárias da CCEE para construir curvas de referência de dez unidades industriais. Para cada uma, simulei uma redução de 10% no intervalo de três horas consecutivas de maior consumo. A resposta dos consumidores ao incentivo ficou por testar.

## O pico da indústria e o pico da rede

Ao escolher os horários que valeriam pontos, usei o pico de cada indústria. Esse horário pode ser diferente daquele em que a rede mais precisa de alívio. E, se várias empresas retomarem o consumo ao mesmo tempo, a demanda pode atingir um novo pico.

Em 2026, investiguei esse efeito em 99 curvas representativas de redes de distribuição. Em uma das simulações, transferi 20% da energia consumida na ponta para um intervalo que começava ao meio-dia. Quando a reposição se distribuiu por duas horas, **37 das 99 curvas** superaram a máxima original. Com a mesma energia concentrada em 30 minutos, foram **93 das 99**.

[![Em 99 redes-tipo, ao repor a carga a partir das 12h, 37 curvas ultrapassaram a máxima original com duas horas de reposição e 93 com meia hora.](https://raw.githubusercontent.com/engineer-insight/brazil-time-of-use-tariffs/main/figures/network-peak-sensitivity-pt.svg)](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf)

Esses cenários mostram por que, ao avaliar um novo horário de consumo, vale comparar a economia para o cliente e o efeito da retomada sobre a rede. Os resultados descrevem curvas simuladas. Para identificar sobrecarga em um alimentador real, seria preciso conhecer suas condições de operação e seus limites.

[Pesquisa em tarifas](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/README.pt-BR.md) • [Trajetória e estudos acadêmicos](../academic-foundations.pt-BR.md)

---

[Direitos e condições de uso](../COPYRIGHT.md)
