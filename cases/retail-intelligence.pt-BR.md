# ![IPC-Varejista](../assets/cases/retail-intelligence-pt.png)

**Inteligência competitiva e pesquisa sobre a abertura do mercado de energia**

Felipe Figueiró | Indicadores e análises de mercado desde 2025

[Portfólio](../README.pt-BR.md) • [English](./retail-intelligence.md) • [Fontes e métodos](../sources.md)

## Quem disputa o mercado na área em que o varejista atua?

Em 2025, comecei a acompanhar quanto cada comercializadora crescia em número de cargas e em volume de energia. Essas métricas deram origem ao **Índice de Performance das Comercializadoras Varejistas de Energia (IPC-Varejista)**.

Ao comparar as carteiras por região, ampliei a pesquisa para entender como a abertura do mercado mudava a concorrência. Uma comercializadora com pouca participação nacional pode ser a principal concorrente de quem quer entrar em uma área de concessão.

Varejistas me procuraram para entender essas relações comerciais. As análises ajudaram empresas a avaliar a concorrência e a aprimorar sua inteligência locacional. O IPC também apoiou avaliações preliminares de oportunidades de fusões e aquisições (M&A).

## Concorrência por área de concessão

Organizei os dados da Câmara de Comercialização de Energia Elétrica (CCEE) por comercializadora, submercado e estado. Para avaliar onde prospectar, comparo a posição nacional dos agentes com a participação de cada um na mesma área de concessão. A comparação exige períodos e cobertura equivalentes.

Se o grupo ligado à distribuidora local perde participação, verifico quais varejistas cresceram naquele território. Quando um único concorrente absorve a maior parte desse avanço, a disputa pode continuar concentrada. Acompanho essa mudança pelo índice de Herfindahl-Hirschman (HHI) e pela evolução das participações individuais.

O mapa do painel público mostra a distribuição da energia por estado. A análise por concessão exige identificar as cargas de cada agente dentro da área atendida pela distribuidora.

## O que o crescimento da carteira revela

Em março de 2026, acompanhei **120 varejistas e 38.963 cargas**. Frente a fevereiro, a quantidade de cargas aumentou apenas 0,04% e o volume em MW médios cresceu 12,28%. Antes de atribuir esse movimento à conquista de clientes, é preciso examinar a sazonalidade do consumo e as mudanças na composição da carteira.

[![Painel do IPC com ranking, dispersão, mapa e evolução das 38.963 cargas em março de 2026](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/ipc-2026-03-p1.png)](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/ipc-2026-03-p1.png)

*Março de 2026, p. 1. O painel ainda excluía as migrações simplificadas via API.* [Painel original em PDF](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-03_IPC_Varejista_Felipe_Figueiro.pdf) | [Indicadores, cálculos e limites](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/README.pt-BR.md)

No gráfico de dispersão, cruzei a pontuação do IPC com o fator de alavancagem do indicador e o volume de energia de cada varejista. Esse recorte permite comparar empresas próximas no ranking que atendem carteiras de portes diferentes.

| Dimensão do painel | O que comparo | Aplicação |
| :--- | :--- | :--- |
| Escala comercial | Cargas por varejista | Dimensionar a base de atendimento. |
| Escala energética | Volume em MW médios | Avaliar a participação energética de cada agente. |
| Crescimento | Variações mensais e anuais de cargas e energia | Identificar mudanças de posição no mercado. |
| Densidade da carteira | Energia média por carga | Estimar quantas unidades demandariam atendimento para um mesmo volume. |
| Eficiência competitiva | Pontuação do IPC e fator de alavancagem | Selecionar agentes para uma análise mais detalhada. |

## O que mudou na edição de junho de 2026

No [boletim de junho](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf), incorporei as migrações pelo procedimento simplificado via API e mantive os dois grupos separados para comparar o consumo por carga. A base consolidada chegou a 47.847 cargas, das quais 9.008 entraram pelo procedimento simplificado. A mudança de cobertura impede usar a diferença entre os totais de março e junho como medida de crescimento do mercado.

| Evolução das cargas (p. 1) | Consumo por carga (p. 2) |
| :---: | :---: |
| [![Em junho de 2026, a série consolidada alcançou 47.847 cargas, das quais 9.008 via API](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p1.png)](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p1.png) | [![Consumo por carga de 43,07 MWh no procedimento convencional e 29,80 MWh via API](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p2.png)](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p2.png) |

*Junho de 2026. Dados da CCEE consultados em 09/09/2026.*

O consumo médio foi de 29,80 MWh por carga no grupo da API e de 43,07 MWh no convencional. **Para comercializar o mesmo volume de energia, uma carteira com o perfil médio observado na API precisaria de cerca de 44,5% mais cargas.**

Se o custo mensal de atendimento por carga fosse igual nos dois grupos, essa parcela do custo por MWh também seria 44,5% maior. É uma simulação com as médias de junho. O custo efetivo depende das rotinas e do grau de automação de cada empresa.

[Comparação das duas bases e limites econômicos](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06-api.pt-BR.md)

## Vale entrar nessa região?

Para decidir onde prospectar, comparo a presença dos concorrentes e o consumo por carga em cada área. Em uma análise de aquisição, o mesmo recorte ajuda a verificar se a compra levaria a empresa a novas regiões ou ampliaria sua participação onde ela já atua.

No [SMART](./corporate-energy-management.pt-BR.md), cada nova unidade trazia outra fatura para processar. Com o IPC, consigo estimar quantas unidades o varejista precisaria atender para vender determinado volume de energia.

Para avaliar a expansão, o varejista pode aplicar a margem esperada por MWh ao volume que projeta vender durante a permanência dos clientes. Ao comparar esse valor com os custos de aquisição e atendimento no mesmo período, consegue estimar quanto a automação precisaria reduzir o custo por carga para viabilizar a oferta. Esse cálculo exige dados da empresa sobre preços negociados, custos e retenção.

**Abertura do mercado em baixa tensão (BT).** Passei a usar o varejo como referência para investigar em que condições uma oferta se mantém viável à medida que cai o consumo por unidade. Com os dois perfis de junho, é possível testar o peso dos custos recorrentes de medição, faturamento e atendimento na margem por MWh. Como a base ainda era predominantemente do Grupo A, projetar a adesão ou os custos na baixa tensão exigiria dados específicos desses consumidores.

Na UTFPR, participei da [coorientação de um TCC](../academic-foundations.pt-BR.md) sobre os riscos para comercializadoras varejistas na abertura ao Grupo B. A proposta foi aprovada em novembro de 2025.

## Repercussão e cobertura dos dados

Em 10/07/2025, a [MegaWhat](https://megawhat.uol.com.br/mercado-livre/varejo-de-energia-no-mercado-livre-desacelera-mas-segue-em-crescimento/) repercutiu minhas análises sobre a desaceleração do crescimento, a concorrência e possíveis barreiras à entrada de consumidores. Na época, usei dados contabilizados da CCEE e ressaltei a defasagem dos registros. A cobertura consolidada dos dois procedimentos veio no boletim de junho de 2026.

[CCEE, cargas do procedimento convencional](https://dadosabertos.ccee.org.br/dataset/varejista_consumidor) | [Pesquisa em comercialização varejista](https://github.com/engineer-insight/brazil-electricity-market/blob/main/README.pt-BR.md)

---

[Direitos e condições de uso](../COPYRIGHT.md).
