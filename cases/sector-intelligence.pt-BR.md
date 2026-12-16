# Vetor e a análise da operação do sistema elétrico

**Felipe Figueiró** | Bases de dados em desenvolvimento desde 2020  
[Portfólio](../README.pt-BR.md) • [English](./sector-intelligence.md) • [Fontes e métodos](../sources.md)

## As bases que deram origem ao Vetor

Em 2020, comecei a organizar dados do setor elétrico para alimentar meus painéis no Power BI. Para atualizar uma análise de consumo ou de preços, precisava reunir séries de diferentes instituições e conferir se os períodos e as unidades de medida eram comparáveis.

Ao longo dos anos, aprimorei os conectores e a estrutura das bases. Quando passei a investigar a operação do sistema elétrico, precisei relacionar a variação da carga com a geração de cada fonte e os intercâmbios entre regiões. Foi assim que o trabalho iniciado com os painéis deu origem ao **Vetor**.

## Como uso a base na pesquisa

Hoje, uso o Vetor para organizar séries do ONS, da CCEE, da ANEEL e da EPE. Os dados dão suporte aos modelos que desenvolvo para estudar o comportamento físico do sistema e às análises que apresento em artigos e estudos técnicos.

Quando a produção solar diminui no fim da tarde, quanto as outras fontes precisam gerar para atender à demanda? O resultado depende também do comportamento do consumo e dos intercâmbios naquele intervalo.

Ao preparar um estudo, confiro a versão de cada série, o intervalo entre observações e a cobertura regional. Esses critérios determinam, por exemplo, se os dados permitem medir uma rampa de uma hora ou apenas a variação acumulada em um período maior.

## O que aconteceu entre duas medições?

A carga residual é a parcela da demanda que resta depois de descontar a geração das fontes selecionadas. Imagine dois dias em que ela aumenta 600 MW em três horas. No primeiro, todo o aumento ocorre em uma hora. No segundo, a carga sobe 200 MW a cada hora. Se eu comparar apenas o início e o fim do período, os dois dias parecem iguais.

![Exemplo hipotético. A maior rampa horária é de 600 MW por hora no primeiro caso e de 200 MW por hora no segundo.](../figures/ramp-pt.svg)

A maior rampa horária do primeiro dia é três vezes a do segundo. Para investigar como o sistema respondeu, preciso saber o que aconteceu com a geração e com o intercâmbio entre regiões naquelas mesmas horas.

## Como investigo uma mudança na carga

No **Vetor Radar SIN**, acompanho a carga e a geração por fonte no Sistema Interligado Nacional. Para avaliar quanto da demanda precisa ser atendido pelas demais fontes, posso subtrair da carga a geração eólica e a solar. Essa diferença é a carga residual nesse recorte.

| O que observo | O que preciso conferir |
| :--- | :--- |
| A carga residual subiu rapidamente | Quanto da variação veio do consumo e quanto veio da redução da geração das fontes descontadas? |
| A geração aumentou em outra região | Como os intercâmbios mudaram no mesmo intervalo? |
| O preço também subiu | A alta ocorreu no mesmo horário e submercado? Que outras condições operativas poderiam explicá-la? |

Essas comparações ajudam a selecionar os períodos que merecem uma investigação mais detalhada. Um aumento de preço simultâneo à rampa, por si só, não identifica a causa da alta.

No [estudo de cortes de geração](./curtailment-and-distribution.pt-BR.md), uso as séries de operação para contextualizar os eventos. Os registros de restrição ficam em uma base própria do projeto. No [acompanhamento do PLD](./pld-and-tariff-flags.pt-BR.md), comparo o comportamento dos preços por horário e submercado.

[Estudos setoriais](https://axionnenergia.com/intelligence) • [Pesquisa em sistemas e flexibilidade](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md) • [Dados abertos do ONS](https://dados.ons.org.br/) • [ANEEL](https://dadosabertos.aneel.gov.br/)

---

[Direitos e condições de uso](../COPYRIGHT.md)
