# ![Curtailment e exposição de receita por usina e carteira](../assets/cases/curtailment-and-distribution-pt.png)

**Cortes de geração, projeções de entrega e decisões de investimento**

Felipe Figueiró | Pesquisa aplicada para geradores, gestores de ativos e comercializadoras

[Portfólio](../README.pt-BR.md) • [English](./curtailment-and-distribution.md) • [Fontes e métodos](../sources.md)

## Como os cortes na região afetam a entrega de uma usina?

Em setembro de 2026, os cortes de geração eólica e solar no Brasil somaram **5,11 TWh**, queda de 9,0% em relação a agosto. Ao separar as fontes, identifiquei que toda a redução veio da eólica. Na solar, o volume de energia restringida subiu de 1,60 para 1,65 TWh.

Se o gestor de uma carteira solar aplicasse a queda nacional à sua previsão de cortes, poderia superestimar a energia disponível para entrega. Para quem opera poucas usinas, restrições recorrentes em um único ponto de conexão já podem comprometer uma parcela relevante da produção.

Com o **Curtailment Index**, investigo em quais usinas e horários as restrições se repetem. A partir daí, avalio se há evidência para rever a projeção de entrega e quais contratos merecem atenção.

## Por que separar eólica e solar?

Agrupei por fonte e mês os registros do Operador Nacional do Sistema Elétrico (ONS). Como setembro teve um dia a menos que agosto, comparei também as médias diárias. Na solar, os cortes passaram de 51,6 para 55,0 GWh por dia, alta de aproximadamente 6,6%.

| Taxa de restrição (p. 1) | Volume por fonte (p. 3) |
| :---: | :---: |
| [![Cortes de 5,11 TWh em setembro e série da taxa mensal de restrição com faixa P10 a P90](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p1.png)](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p1.png) | [![Em setembro os cortes eólicos caíram para 3,46 TWh e os solares subiram para 1,65 TWh](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p3.png)](https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p3.png) |

*[Boletim de setembro de 2026](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/curtailment/2026-09_Curtailment_Felipe_Figueiro.pdf). Dados do ONS para eólica e solar. O recorte exclui a micro e a minigeração distribuída.*

Para calcular a **taxa de restrição**, divido a energia restringida pela geração de referência no mesmo período. O gráfico da página 1 apresenta a taxa mensal das duas fontes em conjunto e a faixa entre os percentis 10 e 90 das taxas diárias. Para saber se a taxa da solar também aumentou, é preciso comparar os volumes com a geração de referência da própria fonte em cada mês.

[Análise de setembro por fonte e por dia](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/curtailment/README.pt-BR.md) | [Exemplo de julho no AXIONN Lab](https://axionnenergia.com/lab)

## Que parcela da receita em risco é possível preservar?

Duas usinas com a mesma taxa mensal podem enfrentar restrições bem diferentes. Em uma, os cortes podem se concentrar em poucos dias. Na outra, podem ocorrer com frequência nas horas de maior produção. No [diagnóstico por usina e carteira](https://axionnenergia.com/modelos/curtailment), comparo os mesmos ativos em períodos equivalentes. Uso os registros de 30 minutos do ONS para verificar a frequência, a duração e os motivos dos cortes em cada local.

| Decisão do gestor | O que verifico |
| :--- | :--- |
| Rever a projeção de entrega | Comparo a geração medida com a de referência e confiro as instruções de operação e a disponibilidade dos equipamentos nos horários afetados. |
| Priorizar contratos para revisão | Cruzo os horários dos cortes com os preços do submercado e as obrigações de entrega de cada contrato. |
| Investir na usina | Verifico se a intervenção pode aliviar a limitação identificada. Comparo seu custo com a receita que poderia preservar e avalio as alternativas de renegociar o contrato ou manter a operação atual. |

Por exemplo, se o operador já limitava a injeção abaixo da capacidade disponível, ampliar essa capacidade, por si só, não recuperaria a energia daquele intervalo. Para justificar o investimento, é preciso identificar em quais horas a usina poderia efetivamente entregar mais energia.

## Evidências públicas e repercussão

De janeiro a abril de 2026, apurei **8,17 TWh** de energia restringida. Ao valorar esse volume pelo Preço de Liquidação das Diferenças (PLD), cheguei a uma estimativa de **R$ 1,34 bilhão**, repercutida pelo *Valor Econômico* em maio. O cálculo dá uma referência para a exposição econômica. A perda financeira de cada gerador depende de suas condições contratuais e de eventuais compensações.

[Resultados, limites e referências das análises publicadas](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md#curtailment-usinas-tipo-iii-e-coordenação-da-distribuição)

## Cobertura dos registros e usinas Tipo III

Os registros de *constrained-off* do ONS para eólicas e fotovoltaicas abrangem usinas Tipo I, II-B e II-C. Para investigar as usinas Tipo III, comparei séries de geração observada da CCEE com referências de geração nos eventos de 7 de junho e 23 de agosto de 2026. Examinei a recorrência por ativo, fonte e região à luz das condições de operação.

Das **1.092 usinas Tipo III** do estudo exploratório, 99 apresentaram padrões recorrentes de queda de geração. Essa recorrência ajuda a selecionar os ativos que merecem investigação. Mesmo quando as usinas estão próximas, as quedas observadas, isoladamente, não comprovam uma ordem de corte, sua causa elétrica ou a existência de uma restrição no alimentador.

## Relação com a pesquisa de redes

Mantenho a base de cortes em um projeto independente. Uso o Vetor Radar SIN para examinar o contexto operativo nos horários de interesse, como a carga residual, as rampas de potência e os preços.

Na [Nota Técnica II, de 09/12/2026](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf), analisei como o horário e a duração da reposição do consumo afetam a demanda máxima em redes-tipo. A simulação mostra a sensibilidade dessas curvas. Para constatar uma sobrecarga em um alimentador real, seriam necessárias medições locais. Essa distinção também importa na discussão da CP 33/2026 sobre a observabilidade dos recursos distribuídos e a coordenação entre o operador do sistema e as distribuidoras.

## Fontes e conexões

[ONS, restrições eólicas](https://dados.ons.org.br/dataset/restricao_coff_eolica_usi) | [ONS, restrições fotovoltaicas](https://dados.ons.org.br/dataset/restricao_coff_fotovoltaica) | [CCEE](https://www.ccee.org.br/) | [Pesquisa em sistemas e flexibilidade](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md) | [Vetor](./sector-intelligence.pt-BR.md) | [PLD e bandeiras](./pld-and-tariff-flags.pt-BR.md).

---

Pesquisa aplicada e diagnóstico de exposição de receita. [Direitos autorais e condições de uso](../COPYRIGHT.md).
