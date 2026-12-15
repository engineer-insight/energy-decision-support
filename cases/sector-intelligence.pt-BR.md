# Vetor e infraestrutura de inteligência setorial

**Felipe Figueiró** · Infraestrutura de pesquisa desenvolvida desde 2025

[Portfólio](../README.pt-BR.md) · [English](./sector-intelligence.md) · [Fontes e métodos](../sources.md)

## Problema de engenharia ou negócio

A análise integrada do setor elétrico exige trabalhar com informações de diferentes instituições, granularidades temporais, critérios de classificação e períodos de referência. A fragmentação dessas informações limita a capacidade de comparar cenários e investigar relações entre operação, consumo e mercado.

## Pesquisa, desenvolvimento e melhorias

Desenvolvi o Vetor para organizar séries de operação, preços e consumo de fontes como ONS, CCEE, ANEEL e EPE. Antes de cruzá-las, verifico o intervalo de medição, a unidade, a cobertura e a data de cada versão. Uso o Vetor Radar SIN para investigar carga residual, rampas de potência e restrições de geração.

## Aplicação empresarial e contribuição ao setor

No [estudo de curtailment](./curtailment-and-distribution.pt-BR.md), separei as fontes eólica e solar antes de avaliar o que mudou em setembro de 2026. O volume total de cortes caiu, enquanto o da solar aumentou. Essa diferença muda a premissa a investigar quando a carteira é predominantemente solar.

## Evidências e limites

Antes de comparar períodos, é preciso verificar se as séries mantêm a mesma frequência, cobertura de ativos e unidade de medida.

[Estudos setoriais](https://axionnenergia.com/intelligence) · [Pesquisa em sistemas e flexibilidade](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md) · [Dados abertos do ONS](https://dados.ons.org.br/) · [ANEEL](https://dadosabertos.aneel.gov.br/)

---

[Direitos e condições de uso](../COPYRIGHT.md).
