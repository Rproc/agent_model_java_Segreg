# agent_model_java_Segreg — Modelo Multiagentes de Segregação Socioeconômica (Java / RepastJ)

Código-fonte aberto em **Java** (ambiente **RepastJ / Eclipse**) do modelo de simulação baseado em multiagentes desenvolvido para a dissertação de mestrado submetida ao **Programa de Pós-Graduação Interdisciplinar em Humanidades Digitais (PPGIHD)** da **Universidade Federal Rural do Rio de Janeiro (UFRRJ)** — Nova Iguaçu, RJ (Fevereiro de 2022).

## Dissertação

- **Título:** *Modelo de simulação baseado em multi-agentes para o impacto da segregação socioeconômica no crescimento urbano*
- **Autor:** Renan Procópio Duarte
- **Orientador:** Prof. Marcelo Panaro de Moraes Zamith
- **Coorientador:** Prof. Marcel William Rocha da Silva
- **Apoio:** CAPES — Código de Financiamento 001

## Visão geral

Este modelo estende o modelo base *PeriProject* desenvolvido originalmente por **Joana Barros** (2004) em [`agent_model_java_JB`](https://github.com/Rproc/agent_model_java_JB), incorporando novas dinâmicas de consolidação espacial (`neighCons`), estabelecimento e êxodo de agentes de renda média e alta, e parâmetros configuráveis de segregação socioeconômica (`steps`, `density`, `consolidation`, `decay`, `pred`, `predrandom`).

## Estrutura do repositório

| Caminho | Descrição |
|---|---|
| `repastj/src/periproject/Model.java` | Classe principal da simulação multiagentes (regras espaciais, parâmetros e execução) |
| `repastj/src/periproject/Agent.java` | Comportamento e atributos dos agentes socioeconômicos |
| `repastj/src/periproject/Conditions.java` | Condições e restrições de ocupação do ambiente |
| `repastj/src/periproject/TwoPlotExample.java` | Rotina auxiliar de visualização |
| `repastj/` | Ambiente completo do framework **RepastJ** e configuração de projeto Eclipse (`.project`, `.classpath`) |
| `model_6.jar` | Versão compilada e empacotada do modelo para execução em modo *batch* |
| `old.xml` / `new.xml` | Arquivos XML de configuração de parâmetros da simulação |
| `create_files.sh`, `process.sh`, `mesh.sh`, `mesh2.sh`, `graphics1.sh`, `graphics2.sh` | Scripts auxiliares para geração de cenários e processamento de saídas |

## Execução em modo batch

Requer **Java 8 (JDK 1.8)**:

```bash
java -jar model_6.jar -b -i old.xml
```

Para inspeção ou modificação do código-fonte, importe a pasta `repastj/` como projeto Java existente no **Eclipse** com JDK 8.

## Repositórios relacionados (Ecossistema da Dissertação)

- **Modelo base original (Joana Barros):** [Rproc/agent_model_java_JB](https://github.com/Rproc/agent_model_java_JB)
- **Código-fonte modificado em Java/RepastJ (este repositório):** [Rproc/agent_model_java_Segreg](https://github.com/Rproc/agent_model_java_Segreg)
- **Execução local, dissertação (PDF) e análise espacial/índices de segregação em Python/GIS:** [Rproc/segreg_model](https://github.com/Rproc/segreg_model)
- **Versão adaptada para execução no cluster HPC da UFRRJ (`qsub`):** [Rproc/segreg_model_qsub](https://github.com/Rproc/segreg_model_qsub)