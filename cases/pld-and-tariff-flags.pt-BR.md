# ![Análise do PLD e previsão de bandeiras tarifárias](../assets/cases/pld-and-tariff-flags-pt.png)

**Felipe Figueiró** • [Portfólio](../README.pt-BR.md) • [English](./pld-and-tariff-flags.md) • [Fontes e métodos](../sources.md)

Nos primeiros 26 dias de novembro de 2026, o Preço de Liquidação das Diferenças (PLD) médio no Sudeste/Centro-Oeste subiu **R$ 0,77/MWh** em relação aos mesmos dias de outubro. Às 20h, a alta média foi de **R$ 113,47/MWh**.

Na [edição de 26 de novembro da minha newsletter](https://github.com/engineer-insight/brazil-electricity-market/blob/main/newsletter/README.pt-BR.md), comparei os preços hora a hora para estimar o que essa diferença representaria para uma comercializadora varejista.

## O custo de ficar descoberto às 20h

| PLD médio no SE/CO (R$/MWh) | 1 a 26 de outubro | 1 a 26 de novembro | Variação |
| :--- | ---: | ---: | ---: |
| Todas as horas | 88,92 | 89,69 | +0,77 |
| Às 18h | 299,51 | 212,64 | −86,87 |
| Às 20h | 163,53 | 277,00 | +113,47 |

Se uma varejista tivesse **1 MWh descoberto às 20h de cada dia** nos dois períodos, a diferença de preço teria acrescentado cerca de **R$ 2.950** ao custo de novembro. Para esse exemplo, multipliquei os 26 MWh de exposição pela alta média das 20h. O efeito na fatura do consumidor depende do contrato.

Às 18h, o preço caiu. Para avaliar se vale ajustar a compra de energia, é preciso identificar em quais horas o consumo da carteira supera o volume contratado. O [balanço horário de energia](./energy-optimization.pt-BR.md) permite localizar essas diferenças.

## Do acompanhamento de preços à previsão de bandeiras

Comecei a acompanhar o PLD e as bandeiras tarifárias por volta de 2018, durante minha trajetória na GV Energy e na ENGIE Soluções. Em 2021, passei a fazer uma análise semanal do PLD. Em 2025, o trabalho ganhou o formato de newsletter.

Usei o [Vetor](./sector-intelligence.pt-BR.md) para organizar as séries de preços e de operação do Sistema Interligado Nacional. Relacionei a evolução dos preços às condições hidrológicas e às informações do Programa Mensal da Operação (PMO). A aplicação depende de como o consumidor compra energia.

**No mercado livre**, analiso a exposição por horário e submercado para comparar cenários de contratação. Ao trabalhar com séries longas da Câmara de Comercialização de Energia Elétrica (CCEE), considero a mudança de periodicidade do PLD, semanal até 2020 e horário a partir de 2021.

**No mercado regulado**, o consumidor precisa prever quanto reservar para um possível adicional na próxima fatura. Para estimá-lo, avalio quais bandeiras são compatíveis com os cenários de PLD e risco hidrológico, conforme os critérios de acionamento de cada período. Os boletins InfoBandeira documentam os cálculos. A Agência Nacional de Energia Elétrica (ANEEL) define a bandeira de cada mês.

## Análises de mercado publicadas

| Publicação | O que a análise mostra |
| :--- | :--- |
| [Jornal Pequeno, 22/09/2025](https://jornalpequeno.com.br/2025/09/22/ons-garante-energia-ate-2026/) | A reportagem cita minha análise do PLD e do risco de acionamento da bandeira vermelha, patamar 2, diante das condições de operação do sistema. |
| [TAGD, Preço da energia sobe e desafia operação do sistema elétrico, 2026](https://tagdlaw.com.br/preco-da-energia-sobe-e-desafia-operacao-do-sistema-eletrico/) | O texto reproduz meu cálculo e minha análise do PLD observado em janeiro de 2026 no SE/CO. |
| [Inteligência do Setor Elétrico, 26/11/2026](https://www.linkedin.com/pulse/outubro-fecha-com-pld-menor-novembro-tem-alta-das-17h-felipe-figueir%C3%B3-qpfjf) | Na mesma edição em que comparei outubro e novembro, registrei minha projeção de PLD para dezembro de 2026. |

A comparação entre outubro e novembro usa os preços observados até 26 de novembro. Para medir a precisão de uma previsão, é preciso comparar a projeção original com o resultado observado para o mesmo período e, no caso das bandeiras, considerar as regras vigentes à época.

## Fontes institucionais e conexões

[PLD horário e histórico semanal da CCEE](https://dadosabertos.ccee.org.br/dataset/pld_horario) • [PLD médio mensal da CCEE](https://dadosabertos.ccee.org.br/dataset/pld_media_mensal) • [InfoPLD e histórico de boletins](https://www.ccee.org.br/pt/dados-e-analises/dados-pld) • [Adicionais e acionamentos das bandeiras pela ANEEL](https://dadosabertos.aneel.gov.br/dataset/bandeiras-tarifarias) • [Dados abertos do ONS](https://dados.ons.org.br/)

[Previsão de consumo](./forecasting.pt-BR.md) • [Vetor](./sector-intelligence.pt-BR.md) • [Tarifas e baixa tensão](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/README.pt-BR.md) • [Sistemas e flexibilidade](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md) • [Mercado livre e varejista](https://github.com/engineer-insight/brazil-electricity-market/blob/main/README.pt-BR.md)

---

[Direitos e condições de uso](../COPYRIGHT.md)
