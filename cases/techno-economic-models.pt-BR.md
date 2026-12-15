# Armazenamento de energia e viabilidade econômica

**Felipe Figueiró** · [Portfólio](../README.pt-BR.md) · [English](./techno-economic-models.md) · [Fontes e métodos](../sources.md)

## Quanto o custo da bateria altera a decisão?

Em **pesquisa independente**, simulei a arbitragem tarifária em 12 perfis comerciais B3 da Energisa Minas Rio. Cada perfil consome 12 MWh por ano e tem 6 MWh de geração solar local. Após deslocar 15% da energia da ponta, avaliei uma bateria de 2 kW e 8 kWh nominais.

Separei a economia obtida ao reagendar o consumo do ganho adicional que a bateria poderia gerar. Mantive a capacidade da bateria e os perfis constantes e variei o investimento inicial para verificar em quais casos o valor presente líquido permanecia positivo.

[![Página 12 da Nota Técnica II com ganhos de reagendamento e sensibilidade do VPL da bateria ao investimento inicial](../figures/bess-2026-12-p12.png)](../figures/bess-2026-12-p12.png)

[Nota Técnica II, revisão 3, p. 12 · Pesquisa independente](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf)

| Investimento inicial | Perfis com valor presente líquido (VPL) positivo |
| ---: | ---: |
| R$ 12.000 | 2 de 12 |
| R$ 12.600 | 1 de 12 |
| R$ 13.200 | 0 de 12 |

Com investimento de R$ 12 mil, os dois VPLs positivos foram **R$ 360,49 e R$ 787,35**. Um aumento de 10% no custo inicial tornou o investimento inviável pelo critério de VPL positivo em todos os perfis testados. Para selecionar aplicações, vale estimar quanto da economia já seria possível apenas com o reagendamento de cargas.

### Premissas do ensaio

Simulei 15 anos, com dois anos de opção tarifária e 13 de tarifa horária. Adotei taxa real de desconto de 6% ao ano, custo operacional anual de 0,5% do investimento e degradação por ciclos. A bateria carrega da rede entre 0h e 4h. Mantive constantes os preços e os parâmetros de GD II de 2026.

O ensaio considera apenas arbitragem. Outras receitas, uso do excedente solar e mudanças futuras na cobrança do Fio B exigiriam cenários próprios.

[Nota Técnica II, p. 12](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf) · [Metodologia tarifária](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/methodology.pt-BR.md) · [Outras publicações](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/README.md)

## Experiência em consultoria

Também desenvolvi um estudo de mercado sobre aplicações de armazenamento de energia no Brasil. Os resultados numéricos desta página pertencem exclusivamente à pesquisa independente publicada na Nota Técnica II.

---

[Direitos e condições de uso](../COPYRIGHT.md).
