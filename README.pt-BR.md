# ![Métodos e aplicações em energia | Felipe Figueiró](./assets/header-pt.svg)

**Português** | [English](./README.md) | [Perfil profissional](https://github.com/engineer-insight/engineer-insight/blob/main/README.pt-BR.md) | [Lattes](https://lattes.cnpq.br/5377588541788563) | [ORCID](https://orcid.org/0009-0004-5838-2555)

Quando uma rede varejista entrou na carteira da GV Energy, cada loja acrescentava uma fatura ao fechamento do mês. Liderei a frente técnica do [SMART / SIGEnergy](./cases/corporate-energy-management.pt-BR.md). Automatizamos a leitura das faturas e passamos a usar os mesmos dados nos balanços de energia e nos painéis dos clientes. Sou um dos seis criadores do programa [SIG ENERGY / SMART DATA, registrado no INPI em 2017](https://revistas.inpi.gov.br/pdf/Programa_de_computador2421.pdf#page=308).

Anos depois, voltei ao problema da escala pelo lado de quem vende energia. No [IPC-Varejista](./cases/retail-intelligence.pt-BR.md), comparei o consumo médio por carga nos dois procedimentos de registro da CCEE. Para vender o mesmo volume de energia, uma comercializadora precisaria atender cerca de **44,5% mais cargas** se sua carteira tivesse o perfil do grupo registrado via API em vez do convencional. A [simulação usa as médias de junho de 2026](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06-api.pt-BR.md) e ajuda a dimensionar a operação de faturamento e atendimento.

[Trajetória profissional e acadêmica](./academic-foundations.pt-BR.md) • [Pesquisa aplicada](https://github.com/engineer-insight/engineer-insight/blob/main/research/README.pt-BR.md) • [Como uso o Vetor](./cases/sector-intelligence.pt-BR.md)

## Casos selecionados

### Produtos e estratégia comercial

| Projeto | Decisão | Minha contribuição |
| :--- | :--- | :--- |
| **[SMART / SIGEnergy](./cases/corporate-energy-management.pt-BR.md)** | Como processar mais faturas a cada fechamento? | Como Product Owner e gestor do projeto, defini prioridades com os usuários. Criei a área de Gestão de Dados, que chegou a quatro profissionais. [Fluxograma](./figures/smart-pt.svg) |
| **[Estratégia comercial](./cases/commercial-intelligence.pt-BR.md)** | Que serviços oferecer a uma rede de lojas e como precificá-los? | Participei do desenho das ofertas e automatizei cálculos da planilha de preços. |
| **[IPC-Varejista](./cases/retail-intelligence.pt-BR.md)** | Onde expandir a carteira e quais concorrentes avaliar? | Comparei a presença das varejistas por área de concessão. As análises apoiaram avaliações preliminares de aquisições. |
| **[Jornada do Mercado Livre](./cases/electricity-market-learning.pt-BR.md)** | Quanto do desconto anunciado chega à conta do consumidor? | Criei 12 situações interativas para o leitor comparar propostas e entender o contrato. |

### Contratação e custo da energia

| Projeto | Decisão | Minha contribuição |
| :--- | :--- | :--- |
| **[Previsão de consumo](./cases/forecasting.pt-BR.md)** | Quanto comprar e em quais períodos? | Usei séries temporais para estimar o consumo e orientar o planejamento de compras. |
| **[Otimização energética](./cases/energy-optimization.pt-BR.md)** | É preciso comprar mais energia ou rever a alocação dos contratos? | Desenvolvi modelos para conciliar contratos e medições de várias unidades e avaliar opções tarifárias. |
| **[PLD e bandeiras](./cases/pld-and-tariff-flags.pt-BR.md)** | Como estimar o custo de uma exposição horária ou de um adicional na fatura? | Analisei preços por horário no mercado livre e cenários de acionamento de bandeiras no regulado. |

### Operação e investimento

| Projeto | Decisão | Minha contribuição |
| :--- | :--- | :--- |
| **[Vetor](./cases/sector-intelligence.pt-BR.md)** | Quando a geração solar cai, de onde vem a energia que atende à carga? | Reuni dados de carga, geração por fonte e intercâmbio entre regiões em uma base integrada do setor elétrico. |
| **[Cortes de geração](./cases/curtailment-and-distribution.pt-BR.md)** | Quando rever a projeção de entrega de uma usina? | Comparei a recorrência dos cortes por ativo e os efeitos do horário da restrição na exposição contratual. |
| **[Armazenamento em baterias](./cases/techno-economic-models.pt-BR.md)** | Em quais mercados vale prospectar clientes comerciais e industriais? | Dimensionei o mercado brasileiro e indiquei áreas de concessão prioritárias. Em estudo independente, simulei a viabilidade da bateria em 12 perfis comerciais. |

## Da gestão de energia à pesquisa aplicada

De junho de 2014 a fevereiro de 2025, trabalhei na GV Energy e na ENGIE Soluções. Comecei a conciliar medições e contratos de energia em planilhas que desenvolvi no Excel. Mais tarde, incorporamos parte desses cálculos ao [SMART / SIGEnergy](./cases/corporate-energy-management.pt-BR.md).

Quando passei para inteligência de mercado, continuei a coordenar a evolução do sistema com a equipe de TI. Em 2018, comecei a estudar como o horário do consumo afeta a escolha da tarifa. Essa foi a questão que investiguei no TCC de Engenharia Elétrica.

Em 2020, já na ENGIE Soluções, organizei as bases que deram origem ao [Vetor](./cases/sector-intelligence.pt-BR.md). A princípio, elas alimentavam painéis no Power BI. Com o tempo, aprimorei os conectores e passei a usar as séries para estudar como as usinas e os intercâmbios entre regiões respondem à queda da geração solar no fim da tarde.

![Trajetória de 2014 a 2026. Modelos de gestão de energia, registro do SMART em 2017, curvas de carga desde 2018, bases do Vetor desde 2020, estudo industrial em 2022, IPC-Varejista em 2025 e pesquisas atuais.](./figures/evolution-pt.svg)

## Estudos em imagens

O painel de março cobre o procedimento convencional da CCEE. Em junho, incluí também os registros via API. A diferença entre os totais dos dois painéis reflete essa mudança de cobertura e a evolução das carteiras.

| [IPC-Varejista](./cases/retail-intelligence.pt-BR.md) | [Migração via API](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06-api.pt-BR.md) | [Cortes de geração](./cases/curtailment-and-distribution.pt-BR.md) |
| :---: | :---: | :---: |
| <a href="https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/ipc-2026-03-p1.png"><img src="https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/ipc-2026-03-p1.png" width="240" alt="Painel do IPC com ranking, dispersão, mapa e evolução das 38.963 cargas em março de 2026"></a> | <a href="https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p2.png"><img src="https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p2.png" width="240" alt="Consumo por carga de 43,07 MWh no procedimento convencional e 29,80 MWh via API"></a> | <a href="https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p3.png"><img src="https://raw.githubusercontent.com/engineer-insight/brazil-power-system-flexibility/main/curtailment/figures/curtailment-2026-09-p3.png" width="240" alt="Em setembro os cortes eólicos caíram para 3,46 TWh e os solares subiram para 1,65 TWh"></a> |
| O painel abrange 120 varejistas e 38.963 cargas. | O consumo médio por carga foi de 43,07 MWh no grupo convencional e de 29,80 MWh no grupo da API. | Os cortes eólicos e solares caíram 9,0% no conjunto. Na solar, subiram de 1,60 para 1,65 TWh. |
| [Março de 2026 • PDF](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-03_IPC_Varejista_Felipe_Figueiro.pdf) | [Junho de 2026 • PDF](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf) | [Setembro de 2026 • PDF](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/curtailment/2026-09_Curtailment_Felipe_Figueiro.pdf) |

[TCC da PUCRS](https://hdl.handle.net/10923/27902) • [Nota Técnica II](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf) • [Jornada interativa](https://axionnenergia.com/leituras/mercado-livre/jornada)

## Trabalhos acadêmicos

| Formação | Questão estudada |
| :--- | :--- |
| [Engenharia Elétrica, PUCRS (2020)](https://hdl.handle.net/10923/27902) | Comparei as curvas de carga de 12 unidades comerciais para avaliar a escolha entre a Tarifa Branca e a Convencional. |
| MBA em Liderança, Inovação e Gestão 4.0, PUCRS (2022) | Propus uma competição entre dez unidades industriais e simulei uma redução de 10% no consumo de cada uma em três horas consecutivas. [Síntese em PDF](./research/2022-gamificacao-gestao-energia/Felipe_Figueiro_Gamificacao_e_Gestao_de_Energia_Sintese.pdf) |
| MBA em Inteligência Competitiva e Inovação em Marketing, Uniamérica/Descomplica | Estudei o uso de algoritmos genéticos e IA generativa na prospecção comercial no setor elétrico. |

[Fundamentos acadêmicos e cronologia](./academic-foundations.pt-BR.md).

## Pesquisa e participação regulatória

- Na [Nota Técnica II](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf), comparei tarifas em 499 perfis de consumo. Em uma [simulação com 99 redes-tipo](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/README.pt-BR.md#resultados-da-pesquisa-independente), avaliei como o horário de reposição da carga afeta a demanda máxima.
- Na [CP 46/2025](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/regulatory-record.pt-BR.md), propus simular a fatura de cada unidade com o consumo medido e informar ao consumidor se a mudança de tarifa traria economia, neutralidade ou aumento de custo. A ANEEL citou a proposta no item 203 da Nota Técnica Conjunta nº 14/2026.
- Em [operação e flexibilidade](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md#curtailment-usinas-tipo-iii-e-coordenação-da-distribuição), apresento as análises de cortes de geração por fonte e um estudo exploratório das usinas Tipo III.
- Na [pesquisa sobre o varejo](https://github.com/engineer-insight/brazil-electricity-market/blob/main/README.pt-BR.md#ipc-varejista), uso os dados do IPC para estudar o custo de atender carteiras com menor consumo por unidade e as implicações para a abertura da baixa tensão.

## Repositórios de pesquisa

[Tarifas e baixa tensão](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/README.pt-BR.md) • [Operação e flexibilidade do SIN](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md) • [Mercado livre e comercialização varejista](https://github.com/engineer-insight/brazil-electricity-market/blob/main/README.pt-BR.md)

[Fontes e métodos](./sources.md) • [Como citar](./CITATION.md) • [Direitos autorais e condições de uso](./COPYRIGHT.md)

**Copyright © 2026 Felipe Figueiró. Todos os direitos reservados.** Citações acadêmicas com atribuição são bem-vindas.
