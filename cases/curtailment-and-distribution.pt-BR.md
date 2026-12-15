# Curtailment e exposição de receita por usina e carteira

**Felipe Figueiró · Pesquisa aplicada e diagnóstico para geradores, gestores de ativos e comercializadoras**

[Portfólio](../README.pt-BR.md) · [English](./curtailment-and-distribution.md) · [Fontes e métodos](../sources.md)

## Como os cortes na região afetam a entrega de uma usina?

Para um gerador com poucas usinas, a repetição de cortes em um ponto de conexão pode comprometer uma parcela relevante da entrega. Ao analisar essa exposição, comparo os mesmos ativos em períodos equivalentes e verifico quando os cortes ocorreram, quanto a usina poderia gerar e quais condições de entrega estavam previstas no contrato.

**O que o Curtailment Index permite comparar?** Duas usinas podem ter a mesma taxa mensal de restrição. Em uma, os cortes podem se concentrar em poucos dias. Na outra, podem se repetir nas horas de maior geração. Para avaliar se cabe rever a previsão de entrega, comparo a frequência e a duração dos cortes em cada local e verifico os motivos registrados pelo ONS.

O boletim de setembro compara fontes de geração. Indicadores adicionais de recorrência e duração dos cortes permitem avaliar diferenças entre regiões e ativos em pesquisas e projetos de consultoria.

## Por que separar eólica e solar?

**Método de cálculo.** Agreguei os registros de restrição do ONS por fonte e por mês. Para medir a intensidade dos cortes, relacionei a energia restringida à geração de referência. Para mostrar a variação dentro de cada mês, calculei os percentis 10 e 90 das taxas diárias. Depois, comparei os volumes da eólica e da solar separadamente.

| Pág. 1 · Taxa de restrição | Pág. 3 · Volume por fonte |
| :---: | :---: |
| [![Cortes de 5,11 TWh em setembro e série da taxa mensal de restrição com faixa P10 a P90](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p1.png)](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p1.png) | [![Em setembro os cortes eólicos caíram para 3,46 TWh e os solares subiram para 1,65 TWh](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p3.png)](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p3.png) |

*Setembro de 2026, pp. 1 e 3. Dados do ONS para eólica e solar, sem micro e minigeração distribuída.*

O [boletim de setembro de 2026](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/curtailment/2026-09_Curtailment_Felipe_Figueiro.pdf) mostra por que a análise começa pela composição da carteira. Os cortes recuaram 9,0% no conjunto eólico e solar acompanhado pelo ONS, mas subiram de 1,60 para 1,65 TWh na solar. Aplicar o recuo nacional a uma carteira solar poderia levar o gestor a contar com mais energia do que as usinas conseguiriam entregar.

## Que parcela da receita em risco é possível preservar?

O [diagnóstico de curtailment](https://axionnenergia.com/modelos/curtailment) ajuda o gestor a decidir se vale rever a projeção de entrega, negociar uma condição contratual ou investir em uma intervenção na usina. Cada alternativa depende da origem da restrição e de quanto ela afeta a receita daquele ativo.

| Pergunta do gestor | Como conduzo a análise | Decisão que a análise orienta |
| :--- | :--- | :--- |
| Preciso rever a previsão de geração? | Comparo a geração medida com a de referência nas mesmas usinas. Confiro as instruções de operação e a disponibilidade dos equipamentos nos horários dos cortes. | Rever a premissa de corte nos ativos com evidência suficiente e identificar onde faltam registros. |
| Qual é a exposição de receita? | Relaciono os horários dos cortes ao preço no submercado da usina e às obrigações de entrega do contrato. | Priorizar os contratos e períodos que exigem revisão. |
| Vale investir na usina? | Verifico se há uma limitação local que a intervenção poderia aliviar e comparo seu custo com a receita que ela poderia preservar. | Escolher entre intervir na usina, renegociar o contrato ou manter a operação atual. |

**Exemplo de decisão.** Antes de priorizar uma intervenção, verifico se a usina poderia ter entregue mais energia nos horários afetados. Se uma limitação do operador já restringia a injeção abaixo da capacidade disponível, aumentar essa capacidade, por si só, não recuperaria a energia daquele intervalo.

O diagnóstico depende dos registros operacionais, do ponto de conexão e das condições contratuais. A proximidade geográfica entre usinas, isoladamente, não identifica a causa elétrica de uma restrição.

[Análise de setembro por fonte e por dia](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/curtailment/README.pt-BR.md) · [Exemplo de julho no AXIONN Lab](https://axionnenergia.com/lab)

## Cobertura dos registros e usinas Tipo III

Os registros de constrained-off publicados pelo ONS para eólicas e fotovoltaicas abrangem usinas Tipo I, II-B e II-C. Eles não são, por si sós, um inventário dos cortes de usinas Tipo III. Os eventos envolvendo estas últimas demandam evidências próprias.

## Pesquisa, desenvolvimento e melhorias

Uso o Vetor Radar SIN e a linha de pesquisa Curtailment Index para investigar os horários e as causas das restrições e sua relação com carga residual, rampas e preços.

| Frente | Desenvolvimento e aplicação analítica |
| :--- | :--- |
| Cortes de geração renovável | Integração dos registros de restrição do ONS, análise temporal e por fonte, comparação de volumes, duração e causas, com atenção ao denominador e à cobertura das séries. |
| Valoração econômica | Estimativa do valor da energia restringida com referência ao PLD, distinguindo exposição indicativa de perdas financeiras realizadas ou compensação regulatória. |
| Usinas Tipo III | Reconstrução exploratória de padrões de geração observada em eventos selecionados, comparação com referências de geração e análise de recorrência por ativo, fonte e território, utilizando dados disponíveis da CCEE e contexto operacional. |
| Operação e redes | Análise integrada de carga residual, rampas, flexibilidade, observabilidade e coordenação TSO–DSO, em conexão com estudos de redes-tipo e deslocamento de consumo na distribuição. |

Nas usinas Tipo III, uma queda de geração observada, mesmo recorrente, não comprova ordem de corte, causa elétrica ou restrição em um alimentador.

## Evidências públicas e repercussão

A aplicação dos métodos em estudos de restrição de geração, padrões observados em usinas Tipo III e coordenação da distribuição está documentada no repositório de [operação e flexibilidade do sistema elétrico](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md#curtailment-usinas-tipo-iii-e-coordenação-da-distribuição), que reúne os resultados, os recortes, as limitações e as referências às publicações.

## Relação com a pesquisa de redes

A [Nota Técnica II, de 09/12/2026](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf) analisa redes-tipo e a sensibilidade de suas máximas à duração e ao horário da reposição de carga. Essa investigação complementa a leitura sistêmica, sem equivaler a medição de sobrecargas em alimentadores reais. A CP 33/2026 conecta essas questões ao desenho regulatório da observabilidade e coordenação dos recursos distribuídos.

## Fontes e conexões

[ONS, restrições eólicas](https://dados.ons.org.br/dataset/restricao_coff_eolica_usi) · [ONS, restrições fotovoltaicas](https://dados.ons.org.br/dataset/restricao_coff_fotovoltaica) · [CCEE](https://www.ccee.org.br/) · [Pesquisa em sistemas e flexibilidade](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md) · [Vetor](./sector-intelligence.pt-BR.md) · [PLD e bandeiras](./pld-and-tariff-flags.pt-BR.md).

---

Pesquisa aplicada e diagnóstico de exposição de receita. [Direitos autorais e condições de uso](../COPYRIGHT.md).
