# Curtailment, usinas Tipo III e coordenação das redes elétricas

**AXIONN · Pesquisa aplicada e desenvolvimento de inteligência operacional, com produção pública documentada em 2026.**  
Natureza e estágio: investigação independente, ferramentas analíticas em desenvolvimento e uso na pesquisa, participação técnica na imprensa e contribuição regulatória.

[Portfólio](../README.pt-BR.md) · [English](./curtailment-and-distribution.md) · [Fontes e critérios de evidência](../sources.md)

## Problema de engenharia e negócio

A restrição de geração renovável exige compreender não apenas a energia que deixou de ser produzida, mas sua distribuição no tempo e no território, as condições operativas, as razões do corte e suas implicações econômicas. Para ativos conectados à distribuição, a observabilidade e a coordenação entre ONS, distribuidoras e recursos distribuídos passam a ser questões centrais.

Os registros de constrained-off publicados pelo ONS para eólicas e fotovoltaicas abrangem usinas Tipo I, II-B e II-C. Eles não são, por si sós, um inventário dos cortes de usinas Tipo III. Os eventos envolvendo estas últimas demandam evidências próprias.

## Pesquisa, desenvolvimento e melhorias

A evolução da infraestrutura analítica da AXIONN, por meio do Vetor Radar SIN e da frente Curtailment Index, permitiu aprofundar investigações de geração restringida, carga residual, rampas, preços e exposição de ativos.

| Frente | Desenvolvimento e aplicação analítica |
| :--- | :--- |
| Cortes de geração renovável | Integração dos registros de restrição do ONS, análise temporal e por fonte, comparação de volumes, duração e causas; atenção ao denominador e à cobertura das séries. |
| Valoração econômica | Estimativa do valor da energia restringida com referência ao PLD, distinguindo exposição indicativa de perdas financeiras realizadas ou compensação regulatória. |
| Usinas Tipo III | Reconstrução exploratória de padrões de geração observada em eventos selecionados, comparação com referências de geração e análise de recorrência por ativo, fonte e território, utilizando dados disponíveis da CCEE e contexto operacional. |
| Operação e redes | Análise integrada de carga residual, rampas, flexibilidade, observabilidade e coordenação TSO–DSO; conexão com estudos de redes-tipo e deslocamento de consumo na distribuição. |

A melhoria metodológica consiste em passar da leitura agregada dos cortes à investigação de padrões diferenciados e suas possíveis relações com as condições do sistema. A identificação de um padrão de queda de geração não comprova, isoladamente, ordem de corte, causa elétrica ou restrição em um alimentador. Eventos, classificações, contrafactuais, cobertura e revisões das bases precisam ser distinguidos. Implementações e bases tratadas permanecem reservadas.

## Aplicação empresarial e contribuição ao setor

As análises ajudam a formular questões de exposição de ativos e carteiras, avaliar premissas de geração e receita, discutir flexibilidade e armazenamento e priorizar a investigação de condições de rede. A aplicação inclui produção de inteligência setorial e fornecimento de cálculos e interpretações para o debate público. Não se afirma implantação em distribuidoras, redução de cortes atribuível às ferramentas ou comercialização específica dos indicadores sem evidência correspondente.

## Evidências públicas e repercussão

| Data | Registro | Evidência e alcance |
| :--- | :--- | :--- |
| 06/05/2026 | Valor Econômico — matéria sobre os cortes de abril; [registro GESEL/UFRJ](https://gesel.ie.ufrj.br/ife/ife-diario-6406/), [Radar Energia XP](https://conteudos.xpi.com.br/acoes/relatorios/congresso-pode-acelerar-tramitacao-de-pdl-que-invalida-lrcap-veja-o-radar-energia-xp-maio/) e [ABDIB](https://www.abdib.org.br/noticias-do-dia-07-05-2026/) | Cálculos atribuídos a Felipe Figueiró com base no ONS: cerca de 2,4 TWh restringidos em abril e 8,17 TWh no acumulado de janeiro a abril; estimativa econômica de R$ 1,34 bilhão a partir do PLD. Percentuais publicados dependem do denominador utilizado; não representam perdas contábeis auditadas. |
| 10/06/2026 | Valor Econômico — [ONS deve acionar plano de cortes de energia por mais vezes (reprodução pública)](https://painelrioverde.wordpress.com/2026/06/10/ons-deve-acionar-plano-de-cortes-de-energia-por-mais-vezes/) | Participação técnica na análise do evento de 07/06, envolvendo carga residual, curva do pato e necessidade de recomposição da oferta no fim da tarde. |
| 26/08/2026 | AXIONN — [Quando a operação atravessa a fronteira da distribuição](https://axionnenergia.com/leituras/operacao-sin-fronteira-distribuicao) | Análise autoral dos acionamentos envolvendo usinas Tipo III e das implicações para observabilidade e coordenação das redes. |
| Setembro de 2026 | [MegaWhat — A era da eletricidade exige olhar além da energia média](https://megawhat.uol.com.br/opiniao-da-comunidade/a-era-da-eletricidade-exige-olhar-alem-da-energia-media/); [divulgação GESEL/UFRJ](https://gesel.ie.ufrj.br/ife/iecc-389/) | Artigo autoral sobre carga líquida, rampas, localização, restrições e valor da flexibilidade. |
| Outubro de 2026 | AXIONN — [Usinas Tipo III: o que muda quando acompanhamos os mesmos ativos](https://pt.linkedin.com/posts/axionnenergia_usinas-tipo-iii-o-que-muda-quando-acompanhamos-activity-7513187660958425088-PACd) | Divulgação de estudo exploratório de 1.092 usinas acompanhadas nos episódios de 07/06 e 23/08; 99 apresentaram padrão de queda recorrente nos dois episódios. Recorrência não comprova causa ou comando de corte. |
| 08/11/2026 | [Canal Solar — Quando a flexibilidade do consumidor também beneficia o sistema](https://canalsolar.com.br/quando-flexibilidade-consumidor-tambem-benefecia-sistema/) | Artigo autoral que distingue economia individual e contribuição adicional à rede e ao sistema. |
| 30/11/2026 | CP ANEEL nº 33/2026, processo 48500.002211/2026-10 — [acervo de participação regulatória](https://axionnenergia.com/intelligence) | Contribuição apresentada sobre observabilidade e coordenação dos REDs, incluindo referência física e temporal, resposta verificável, efeito líquido e critérios de avaliação. Não se afirma acolhimento. |

As referências da XP, ABDIB e GESEL à matéria de maio são repercussões da mesma investigação, não validações independentes. As matérias originais do Valor não puderam ser abertas nesta revisão; a atribuição foi conferida nas reproduções públicas identificadas. O estudo das usinas Tipo III é autoral e exploratório, não um resultado oficial do ONS ou da CCEE.

## Relação com a pesquisa de redes

A [Nota Técnica II, de 09/12/2026](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf), analisa 99 redes-tipo e a sensibilidade de seus máximos à duração e ao horário da reposição de carga. Essa investigação complementa a leitura sistêmica, sem equivaler a medição de sobrecargas em alimentadores reais. A CP 33/2026 conecta essas questões ao desenho regulatório da observabilidade e coordenação dos recursos distribuídos.

## Fontes e conexões

[ONS — restrições eólicas](https://dados.ons.org.br/dataset/restricao_coff_eolica_usi) · [ONS — restrições fotovoltaicas](https://dados.ons.org.br/dataset/restricao_coff_fotovoltaica) · [CCEE](https://www.ccee.org.br/) · [Pesquisa em sistemas e flexibilidade](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md) · [Vetor](./sector-intelligence.pt-BR.md) · [PLD e bandeiras](./pld-and-tariff-flags.pt-BR.md).

Referências públicas consultadas em 14/12/2026; os resultados históricos são atribuídos aos respectivos recortes de publicação, não recalculados para esta página.

---

Registro documental de pesquisa aplicada. [Direitos autorais e condições de uso](../COPYRIGHT.md).
