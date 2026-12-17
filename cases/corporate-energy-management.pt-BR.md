# ![SMART / SIGEnergy](../assets/cases/corporate-energy-management-pt.png)

**Gestão de energia para clientes com várias unidades consumidoras**

Felipe Figueiró | GV Energy e ENGIE Soluções

[Portfólio](../README.pt-BR.md) · [English](./corporate-energy-management.md) · [Impacto na operação](#impacto-na-operação-e-no-atendimento) · [Registro e autoria](#registro-e-autoria)

## O desafio de crescer

Quando uma grande rede varejista entrou na carteira da GV Energy, cada nova unidade trouxe mais uma fatura para ler, conferir e consolidar nos relatórios mensais. A equipe digitava os dados em planilhas. Para atender uma carteira maior, precisávamos reduzir o trabalho que se repetia a cada fechamento.

Participei da concepção do SMART e liderei a frente técnica. Como Product Owner e gestor do projeto, defini com os usuários o que precisava entrar na primeira versão. Começamos pela captura automática dos dados das faturas e pela organização do histórico de cada unidade consumidora.

![Faturas, medições horárias da CCEE e contratos alimentavam o SMART. A equipe consultava históricos e calculava balanços de energia. Os clientes acompanhavam o consumo por unidade.](../figures/smart-pt.svg)

*Desenvolvi e aperfeiçoei modelos em Excel. Incorporamos parte desses cálculos ao SMART, e outras áreas assumiram a manutenção das planilhas que continuaram em uso.*

## Da captura de faturas aos painéis dos clientes

Conduzi os testes e a contratação de uma solução externa de coleta de faturas e extração de dados por reconhecimento óptico de caracteres (OCR). Ajudei a integrar essa solução ao SMART. A equipe passou a usar o mesmo histórico para conferir o faturamento, analisar a sazonalidade do consumo e preparar os painéis dos clientes.

## A engenharia que antecedeu o sistema

Na consultoria, eu já usava planilhas para simular cenários de contratação, avaliar a demanda contratada e comparar tarifas. Com os [modelos de balanço de energia](./energy-optimization.pt-BR.md), conciliava o consumo de várias unidades com os volumes de diferentes contratos. Os cálculos incluíam repasses internos, a distribuição da energia contratada entre os meses (sazonalização) e sua alocação entre as horas (modulação).

**Mesmo com o balanço mensal em equilíbrio, o consumo pode superar o volume contratado em algumas horas e ficar abaixo dele em outras.** Para identificar esses desvios, integramos ao SMART as medições horárias obtidas via API da Câmara de Comercialização de Energia Elétrica (CCEE) e incorporamos ao sistema os cálculos de balanço.

## Gestão do produto e liderança técnica

Trabalhei diretamente com clientes e com as equipes de operação e tecnologia para definir requisitos e priorizar entregas. Com os desenvolvedores, traduzi os modelos matemáticos, as condições contratuais e as regras do setor elétrico em especificações de cálculo.

Escrevi scripts, organizei as entregas em um quadro Kanban e acompanhei os testes e a validação com os usuários. Quando havia mudanças na regulação, avaliávamos quais rotinas precisavam de ajustes.

Também avaliamos soluções de mercado para as rotinas de backoffice. Parte das necessidades identificadas nessa avaliação orientou o desenvolvimento de novas funcionalidades no próprio SMART.

## Impacto na operação e no atendimento

| Frente | O que mudou |
| :--- | :--- |
| Expansão da carteira | A automação permitiu atender mais unidades com menos trabalho manual por fatura. |
| Confiabilidade | A equipe passou a reutilizar os dados capturados, o que reduziu erros de transcrição. |
| Consultas e segurança operacional | O histórico por unidade facilitou a busca de referências e reduziu a dependência de arquivos individuais e de diferentes versões da mesma planilha. |
| Atendimento ao cliente | A equipe entregava informações com mais agilidade. Os clientes podiam acompanhar nos painéis a evolução do consumo de cada unidade. |
| Novos projetos | Reaproveitar dados, integrações e regras de cálculo acelerou o desenvolvimento de novas análises e serviços. |

## A área de Gestão de Dados e a continuidade do projeto

Criei e estruturei a área de Gestão de Dados, que chegou a contar com **quatro profissionais**. Integramos informações de telemetria, faturas e outras bases operacionais. A equipe passou a cuidar da qualidade dos dados e a mantê-los disponíveis para as áreas de gestão de energia e atendimento.

O trabalho começou na GV Energy e continuou na ENGIE Soluções. Mesmo depois de assumir a função de inteligência de mercado, coordenei com a equipe de TI a evolução do SMART. Mais tarde, acompanhei a transferência das rotinas e da manutenção para outras equipes, que deram continuidade ao desenvolvimento do sistema.

## Registro e autoria

O Instituto Nacional da Propriedade Industrial (INPI) me identifica como um dos seis criadores do **SIG ENERGY / SMART DATA**, registro **BR 51 2017 000285-1**. A titular é a GV Energia Comércio e Serviços Ltda.

| Publicação do INPI | Data | Revista da Propriedade Industrial |
| :--- | :--- | :--- |
| Pedido de registro | 11/04/2017 | [Nº 2.414, p. 7](https://revistas.inpi.gov.br/pdf/Programa_de_computador2414.pdf#page=7) |
| Concessão do registro | 30/05/2017 | [Nº 2.421, pp. 308–309](https://revistas.inpi.gov.br/pdf/Programa_de_computador2421.pdf#page=308) |

[Currículo Lattes](https://lattes.cnpq.br/5377588541788563) · [Registro e fontes do caso](../sources.md#smart)

## Trabalhos relacionados

[Otimização energética](./energy-optimization.pt-BR.md) · [Previsão de consumo](./forecasting.pt-BR.md) · [Desenho de ofertas](./commercial-intelligence.pt-BR.md)

---

[Direitos e condições de uso](../COPYRIGHT.md)
