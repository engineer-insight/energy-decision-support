# Inteligência de preços: PLD e previsão de bandeiras tarifárias

**Trajetória iniciada por volta de 2018, segundo memória profissional do autor, com continuidade na AXIONN desde 2025.**  
Natureza e estágio: pesquisa aplicada recorrente, desenvolvimento metodológico e inteligência setorial.

[Portfólio](../README.pt-BR.md) · [English](./pld-and-tariff-flags.md) · [Fontes e critérios de evidência](../sources.md)

## Problema de engenharia e negócio

Antecipar a evolução dos custos de energia envolve compreender tanto o Preço de Liquidação das Diferenças (PLD), relevante à exposição e ao planejamento no ACL, quanto o acionamento de bandeiras tarifárias, relevante ao custo de energia dos consumidores regulados. Embora relacionados às condições de operação do SIN, são objetos de previsão distintos.

O PLD é uma variável de preço, com granularidade temporal e submercado definidos pela CCEE. A bandeira é uma decisão regulatória mensal da ANEEL, baseada nos critérios de acionamento aplicáveis a cada período. A avaliação de risco precisa considerar essas diferenças.

## Pesquisa, desenvolvimento e melhorias

O acompanhamento e a elaboração de previsões de PLD e, especialmente, de bandeiras tarifárias constituem uma frente de investigação de longa duração, iniciada durante a trajetória na GV Energy/ENGIE Soluções. A experiência em modelagem matemática, pesquisa operacional e estatística foi ampliada, na Axionn, pela organização de bases setoriais e pelo Vetor.

A linha relaciona o acompanhamento do preço às condições hidrológicas, à evolução da operação, às informações do Programa Mensal da Operação (PMO) e à interpretação das regras vigentes de acionamento das bandeiras. Sua evolução acompanha mudanças na formação de preços e na regulamentação. O histórico da CCEE distingue os preços semanais até 2020 dos preços horários a partir de 2021; comparações e modelos devem respeitar essa mudança de granularidade.

A previsão de bandeiras deve ser tratada como classificação de cenários regulatórios, não como simples extrapolação do histórico das cores. Boletins InfoBandeira apresentam memórias de cálculo e critérios relacionados ao PLD e ao risco hidrológico. As versões aplicáveis a cada período são essenciais para interpretar previsões retrospectivas.

## Aplicação empresarial e contribuição ao setor

As duas frentes são complementares: no mercado livre, a análise de PLD informa estudos de risco, exposição contratual e cenários de contratação; no mercado regulado, a antecipação de bandeiras contribui para avaliar impactos na fatura e no planejamento de custos dos consumidores. Ambas apoiam a comunicação de cenários energéticos em consultoria e inteligência de mercado.

Na atuação independente, essas análises também integram a produção de conhecimento sobre preços e condições operacionais do SIN. Os exemplos públicos abaixo demonstram interlocução setorial e aplicação analítica, não comprovam a acurácia histórica de um sistema de previsão nem atribuem resultados econômicos a clientes específicos.

## Evidências públicas e limites

| Registro | Evidência |
| :--- | :--- |
| [Jornal Pequeno, 22/09/2025](https://jornalpequeno.com.br/2025/09/22/ons-garante-energia-ate-2026/) | Menção nominal a análises de PLD e risco de bandeira vermelha patamar 2 no contexto das condições de operação. |
| [TAGD — Preço da energia sobe e desafia operação do sistema elétrico, 2026](https://tagdlaw.com.br/preco-da-energia-sobe-e-desafia-operacao-do-sistema-eletrico/) | Reprodução de cálculo e análise do PLD de janeiro de 2026 no SE/CO. Trata-se de análise de preços observados, não de previsão validada. |

As referências documentam análises de mercado e de condições operacionais. Não constituem testes de acurácia das previsões.

## Fontes institucionais e conexões

[CCEE — PLD horário e histórico semanal](https://dadosabertos.ccee.org.br/dataset/pld_horario) · [CCEE — PLD médio mensal](https://dadosabertos.ccee.org.br/dataset/pld_media_mensal) · [InfoPLD e histórico de boletins](https://www.ccee.org.br/pt/dados-e-analises/dados-pld) · [ANEEL — adicionais e acionamentos das bandeiras](https://dadosabertos.aneel.gov.br/dataset/bandeiras-tarifarias) · [Dados abertos ONS](https://dados.ons.org.br/).

[Previsão de consumo](./forecasting.pt-BR.md) · [Vetor](./sector-intelligence.pt-BR.md) · [Tarifas e baixa tensão](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/README.pt-BR.md) · [Sistemas e flexibilidade](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md) · [Mercado livre e varejista](https://github.com/engineer-insight/brazil-electricity-market/blob/main/README.pt-BR.md).

---

[Direitos e condições de uso](../COPYRIGHT.md).
