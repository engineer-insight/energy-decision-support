# IPC-Varejista | Inteligência competitiva para o mercado livre de energia

**Felipe Figueiró · Desenvolvimento autoral de indicadores desde 2025 · Painel e análises recorrentes**

[Portfólio](../README.pt-BR.md) · [English](./retail-intelligence.md) · [Fontes e métodos](../sources.md)

## Quem disputa o mercado na área em que o varejista atua?

Desenvolvi o Índice de Performance das Comercializadoras Varejistas de Energia (IPC-Varejista) para acompanhar a evolução das carteiras. O painel de março e o boletim de junho de 2026 apresentam uma seleção dos indicadores.

Comparo a posição nacional de cada varejista com sua presença por estado e submercado. Dentro de uma mesma área de concessão, acompanho se a participação do agente cresce tanto em número de cargas quanto em volume de energia.

Os estudos de mercado e os projetos de consultoria incluem indicadores adicionais de concentração, presença regional e consumo por carga.

**Base de dados.** Com dados da CCEE, organizei as cargas e a energia por comercializadora, submercado e estado. Cruzei a pontuação do IPC com o fator de alavancagem e o volume de energia de cada agente. O gráfico de dispersão permite comparar empresas que ocupam posições próximas no ranking, mas atendem carteiras de tamanhos diferentes.

[![Painel do IPC com ranking, dispersão, mapa e evolução das 38.963 cargas em março de 2026](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/ipc-2026-03-p1.png)](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/ipc-2026-03-p1.png)

*Março de 2026, p. 1. A base desta edição ainda excluía as migrações simplificadas via API.* [Painel original em PDF](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-03_IPC_Varejista_Felipe_Figueiro.pdf) · [Indicadores, cálculos e limites](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/README.pt-BR.md)

## Concorrência por área de concessão

Para medir a concentração local, acompanho o índice de Herfindahl-Hirschman (HHI) em cada área de concessão.

**Por que isso importa para um varejista menor?** Uma empresa pode ter pouca expressão nacional e disputar uma parcela relevante dos consumidores de uma região. Se o grupo ligado à distribuidora perde participação, a questão seguinte é saber se várias empresas avançaram ou se a expansão ficou concentrada em outro concorrente.

Para avaliar onde prospectar, comparo quem já atende a região, como evoluiu a participação de cada agente e quanto cada carga consome em média. Uma área com muitas cargas de baixo consumo pode exigir mais contratos e atendimento para entregar o mesmo volume de energia. Essa diferença entra na avaliação do custo de servir o segmento.

## Desenvolvimento e evolução

O painel de março de 2026 reúne cinco dimensões de análise.

| Dimensão | O que acompanho | Aplicação |
| :--- | :--- | :--- |
| Escala comercial | Cargas representadas e sua distribuição por comercializadora | Dimensionar a base de atendimento e comparar o alcance dos agentes |
| Escala energética | Volume de energia em MW médios | Avaliar representatividade energética e exposição da carteira |
| Crescimento | Variações mensais e anuais das cargas e da energia | Identificar mudanças de posicionamento e levantar hipóteses sobre expansão |
| Densidade da carteira | Energia média por carga e evolução da relação entre quantidade de cargas e volume | Investigar perfis da carteira e necessidades de atendimento |
| Eficiência competitiva | Pontuação IPC e indicadores associados, como o fator de alavancagem apresentado no painel | Comparar posicionamentos relativos e identificar agentes para investigação adicional |

O mapa da edição de março mostra a distribuição de energia por estado. A análise de concorrência por concessão exige identificar as cargas por agente na mesma área, no mesmo período e com a mesma cobertura.

## O que mudou na edição de junho de 2026

**Cobertura da série.** Reuni os dois procedimentos de registro e mantive a identificação de cada grupo. Isso permitiu separar o saldo mensal de cargas do consumo médio por carga. Com essa distinção, pude estimar quantas cargas seriam necessárias para atender o mesmo volume de energia em cada perfil de carteira.

| Pág. 1 · Evolução das cargas | Pág. 2 · Consumo por carga |
| :---: | :---: |
| [![Em junho de 2026, a série consolidada alcançou 47.847 cargas, das quais 9.008 via API](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p1.png)](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p1.png) | [![Consumo por carga de 43,07 MWh no procedimento convencional e 29,80 MWh via API](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p2.png)](https://raw.githubusercontent.com/engineer-insight/brazil-electricity-market/main/ipc-varejista/figures/varejo-2026-06-p2.png) |

*Junho de 2026, pp. 1 e 2. Dados da CCEE consultados em 09/09/2026.*

O [boletim de junho de 2026](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf) ampliou o acompanhamento do IPC ao incorporar os registros de migração simplificada via API. As 47.847 cargas consolidadas incluem 9.008 registradas via API. O consumo médio por carga foi de 29,80 MWh nesse grupo, frente a 43,07 MWh na base convencional.

Como a cobertura mudou, a diferença entre os totais de março e junho não mede o crescimento do mercado. Para o mesmo volume de energia, a diferença de consumo por carga observada em junho corresponde a cerca de 44,5% mais cargas na carteira com o perfil médio da API. Se o custo mensal de atendimento por carga fosse igual, a parcela correspondente do custo por MWh seria proporcionalmente maior. A comparação oferece uma hipótese quantitativa para dimensionar a operação varejista, testar premissas de margem e investigar o retorno da automação.

[Comparação das duas bases e limites econômicos](https://github.com/engineer-insight/brazil-electricity-market/blob/main/ipc-varejista/2026-06-api.pt-BR.md)

Em 2025, minhas análises sobre a desaceleração do crescimento, a concorrência e potenciais obstáculos à entrada de clientes foram repercutidas pela [MegaWhat em 10/07/2025](https://megawhat.uol.com.br/mercado-livre/varejo-de-energia-no-mercado-livre-desacelera-mas-segue-em-crescimento/), com dados contabilizados da CCEE e ressalva sobre a defasagem dos registros. Esse trabalho antecede a edição consolidada de junho de 2026.

## Vale entrar nessa região?

Para testar uma oferta, o varejista pode confrontar a margem esperada por MWh com os custos de aquisição e atendimento durante a permanência estimada do consumidor. O IPC ajuda a selecionar as áreas e os perfis a investigar. Margens, preços negociados e retenção dependem de dados comerciais adicionais.

## Evidências e limites

A comparação entre edições exige a mesma cobertura de dados. Para estimar a margem de uma carteira, é preciso combinar os indicadores de mercado com preços negociados, custos de aquisição e atendimento e tempo de permanência dos consumidores.

[CCEE · Dados de cargas varejistas](https://dadosabertos.ccee.org.br/dataset/varejista_consumidor) · [Pesquisa em comercialização varejista](https://github.com/engineer-insight/brazil-electricity-market/blob/main/README.pt-BR.md)

---

[Direitos e condições de uso](../COPYRIGHT.md).
