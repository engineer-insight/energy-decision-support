# Curtailment, usinas Tipo III e coordenação das redes elétricas

**AXIONN · Pesquisa aplicada e desenvolvimento de inteligência operacional, com produção pública documentada em 2026.**  
Natureza e estágio: investigação independente, ferramentas analíticas em desenvolvimento e uso na pesquisa, participação técnica na imprensa e contribuição regulatória.

[Portfólio](../README.pt-BR.md) · [English](./curtailment-and-distribution.md) · [Fontes e critérios de evidência](../sources.md)

## Problema de engenharia e negócio

A análise das restrições de geração renovável considera volumes, distribuição temporal e territorial, condições operativas, causas e implicações econômicas. Para ativos conectados à distribuição, a observabilidade e a coordenação entre ONS, distribuidoras e recursos distribuídos passam a ser questões centrais.

Os registros de constrained-off publicados pelo ONS para eólicas e fotovoltaicas abrangem usinas Tipo I, II-B e II-C. Eles não são, por si sós, um inventário dos cortes de usinas Tipo III. Os eventos envolvendo estas últimas demandam evidências próprias.

## Pesquisa, desenvolvimento e melhorias

A evolução da infraestrutura analítica da AXIONN, por meio do Vetor Radar SIN e da frente Curtailment Index, permitiu aprofundar investigações de geração restringida, carga residual, rampas, preços e exposição de ativos.

| Frente | Desenvolvimento e aplicação analítica |
| :--- | :--- |
| Cortes de geração renovável | Integração dos registros de restrição do ONS, análise temporal e por fonte, comparação de volumes, duração e causas; atenção ao denominador e à cobertura das séries. |
| Valoração econômica | Estimativa do valor da energia restringida com referência ao PLD, distinguindo exposição indicativa de perdas financeiras realizadas ou compensação regulatória. |
| Usinas Tipo III | Reconstrução exploratória de padrões de geração observada em eventos selecionados, comparação com referências de geração e análise de recorrência por ativo, fonte e território, utilizando dados disponíveis da CCEE e contexto operacional. |
| Operação e redes | Análise integrada de carga residual, rampas, flexibilidade, observabilidade e coordenação TSO–DSO; conexão com estudos de redes-tipo e deslocamento de consumo na distribuição. |

A melhoria metodológica consiste em passar da leitura agregada dos cortes à investigação de padrões diferenciados e suas possíveis relações com as condições do sistema. A identificação de um padrão de queda de geração não comprova, isoladamente, ordem de corte, causa elétrica ou restrição em um alimentador. Eventos, classificações, contrafactuais, cobertura e revisões das bases precisam ser distinguidos.

## Aplicação empresarial e contribuição ao setor

As análises ajudam a formular questões de exposição de ativos e carteiras, avaliar premissas de geração e receita, discutir flexibilidade e armazenamento e priorizar a investigação de condições de rede. A aplicação inclui produção de inteligência setorial e fornecimento de cálculos e interpretações para o debate público.

## Evidências públicas e repercussão

A aplicação dos métodos em estudos de restrição de geração, padrões observados em usinas Tipo III e coordenação da distribuição está documentada no repositório de [operação e flexibilidade do sistema elétrico](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md#curtailment-usinas-tipo-iii-e-coordenação-da-distribuição), que reúne os resultados, os recortes, as limitações e as referências às publicações.

## Relação com a pesquisa de redes

A [Nota Técnica II, de 09/12/2026](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf) analisa redes-tipo e a sensibilidade de suas máximas à duração e ao horário da reposição de carga. Essa investigação complementa a leitura sistêmica, sem equivaler a medição de sobrecargas em alimentadores reais. A CP 33/2026 conecta essas questões ao desenho regulatório da observabilidade e coordenação dos recursos distribuídos.

## Fontes e conexões

[ONS, restrições eólicas](https://dados.ons.org.br/dataset/restricao_coff_eolica_usi) · [ONS, restrições fotovoltaicas](https://dados.ons.org.br/dataset/restricao_coff_fotovoltaica) · [CCEE](https://www.ccee.org.br/) · [Pesquisa em sistemas e flexibilidade](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md) · [Vetor](./sector-intelligence.pt-BR.md) · [PLD e bandeiras](./pld-and-tariff-flags.pt-BR.md).

Os recortes e resultados constam do repositório temático.

---

Registro documental de pesquisa aplicada. [Direitos autorais e condições de uso](../COPYRIGHT.md).
