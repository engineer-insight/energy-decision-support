# ![Previsão de consumo e contratação de energia](../assets/cases/forecasting-pt.png)

**Felipe Figueiró** • Previsão na ENGIE Soluções e pesquisa independente

[Portfólio](../README.pt-BR.md) • [English](./forecasting.md) • [Fontes e métodos](../sources.md)

## Quanto comprar para os próximos meses?

Duas carteiras podem consumir o mesmo volume de energia no mês e precisar de coberturas diferentes. Uma pode concentrar o consumo justamente nas horas em que é mais caro comprar a energia que falta.

Em 2014, quando comecei a desenvolver os [balanços de energia em Excel](./energy-optimization.pt-BR.md), já precisava estimar o consumo para distribuir os volumes contratados entre os meses. Na ENGIE Soluções, trabalhei com séries temporais e métodos estatísticos como o ARIMA para apoiar o planejamento das compras de energia.

## O consumo cresceu nas mesmas unidades?

Em uma rede varejista, parte do aumento de consumo de um ano para o outro pode vir da abertura de lojas. Se aplicarmos a taxa de crescimento da rede às lojas antigas e depois somarmos o consumo das novas, corremos o risco de contar a expansão duas vezes e contratar energia em excesso.

Além da composição da carteira, a sazonalidade influencia a previsão. Mesmo que a estimativa anual esteja correta, distribuir o volume igualmente entre os meses pode deixar o cliente descoberto justamente na época em que ele mais consome.

## A relação entre previsão de consumo e preços

Em 2018, passei a [estudar as curvas de carga](../academic-foundations.pt-BR.md) em paralelo à consultoria. Foi por volta desse período que comecei a acompanhar e projetar o [Preço de Liquidação das Diferenças (PLD) e as bandeiras tarifárias](./pld-and-tariff-flags.pt-BR.md). No mercado livre, avaliar o custo de um desvio de consumo exige saber quanto falta em relação ao contrato e qual é o preço no período em que ocorre a diferença.

As bases que comecei a organizar em 2020 para os painéis em Power BI deram origem ao [Vetor](./sector-intelligence.pt-BR.md). Hoje, na pesquisa independente, cruzo as séries de consumo e de preços para investigar quando uma mudança no horário de uso da energia pode reduzir a exposição da carteira.

## Quando o erro de uma hora faz diferença

**Uma previsão pode acertar o total do dia e ainda deixar a carteira exposta.** Para ilustrar, usei os valores do PLD que publiquei na [análise horária do submercado Sudeste/Centro-Oeste](https://github.com/engineer-insight/brazil-electricity-market/blob/main/newsletter/README.pt-BR.md), de 1º a 26 de novembro de 2026.

Neste exemplo hipotético, a empresa contratou exatamente o perfil previsto. Todos os dias, consome 1 MWh a menos às 18h e 1 MWh a mais às 20h. Nas demais horas, o consumo coincide com a previsão.

| Horário | Saldo por horário | PLD médio (R$/MWh) |
| :--- | :--- | ---: |
| 18h | Sobra de 1 MWh | 212,64 |
| 20h | Déficit de 1 MWh | 277,00 |

A sobra às 18h vale, em média, R$ 64,36 a menos do que custa cobrir o déficit às 20h. Em 26 dias, a diferença soma cerca de **R$ 1.673**, considerando apenas a liquidação desses volumes ao PLD. O efeito na fatura depende do contrato.

Nesse cenário, aumentar o volume total contratado deixaria a empresa com uma sobra líquida. A primeira alternativa a avaliar seria ajustar a [distribuição da energia entre as horas](./energy-optimization.pt-BR.md), se o contrato permitir.

[Currículo Lattes](https://lattes.cnpq.br/5377588541788563) • [Balanço de energia no SMART](./corporate-energy-management.pt-BR.md) • [Vetor e infraestrutura analítica](./sector-intelligence.pt-BR.md) • [Pesquisa em sistemas e flexibilidade](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md)

---

[Direitos e condições de uso](../COPYRIGHT.md)
