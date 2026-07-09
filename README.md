# Sistema de Telemetria e Performance Regional (STPR)

Este projeto consiste em um **Pipeline de Engenharia de Dados** desenvolvido inteiramente em **Python Puro (Built-in)**, sem a utilização de frameworks ou bibliotecas externas (como Pandas ou NumPy). 

O objetivo do sistema é simular um cenário corporativo real de logística, onde dados brutos de frotas regionais chegam corrompidos ou inconsistentes e precisam passar por um processo completo de **ETL (Extract, Transform, Load)** para gerar relatórios de tomadas de decisão.

##  Contexto do Desafio Técnico
Uma startup de logística precisava analisar o tempo médio de entrega em quatro estados (SP, RJ, MG, PR). Contudo, o sistema antigo gerava registros com falhas (erros de operação e tempos de entrega negativos devido a falhas de GPS).

O script foi projetado para resolver esse problema de negócio através de três fases lógicas fundamentais:
1. **Saneamento e Data Cleaning:** Filtragem estrita de registros inválidos.
2. **Data Aggregation:** Agrupamento dinâmico utilizando estruturas de mapeamento chave-valor (Dicionários e Listas aninhadas) estruturadas manualmente.
3. **Data Visualization:** Geração de um relatório executivo gráfico diretamente no terminal (CLI) renderizado de forma proporcional através de manipulação de strings.

##  Tecnologias e Conceitos Aplicados
* **Lógica de Programação Pura:** Manipulação avançada de matrizes/coleções .
* **Controle de Fluxo e Condicionais:** Uso estratégico de estruturas `if/else` para tratamento e validação de dados.
* **Estruturas de Dados:** Implementação dinâmica de Dicionários contendo coleções indexadas (Listas).
* **Mapeamento de Matrizes:** Uso do conceito de desembrulho de itens (`.items()`) para processamento paralelo de chaves e valores.

##  Como Executar o Projeto

Certifique-se de ter o Python instalado em sua máquina. No terminal, execute:

```bash
python main.py
