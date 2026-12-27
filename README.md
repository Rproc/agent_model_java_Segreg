# agent_model_java_Segreg — Modelo Multiagentes de Segregação Socioeconômica (Java / RepastJ)

Código-fonte aberto em **Java** (ambiente **RepastJ / Eclipse**) do modelo de simulação baseado em multiagentes desenvolvido para a dissertação de mestrado submetida ao **Programa de Pós-Graduação Interdisciplinar em Humanidades Digitais (PPGIHD)** da **Universidade Federal Rural do Rio de Janeiro (UFRRJ)** — Nova Iguaçu, RJ (Fevereiro de 2022).

## Dissertação

- **Título:** *Modelo de simulação baseado em multi-agentes para o impacto da segregação socioeconômica no crescimento urbano*
- **Autor:** Renan Procópio Duarte
- **Orientador:** Prof. Marcelo Panaro de Moraes Zamith
- **Coorientador:** Prof. Marcel William Rocha da Silva
- **Apoio:** CAPES — Código de Financiamento 001
- **Texto completo (PDF):** [`docs/dissertacao_msc_ppgihd_2022.pdf`](https://github.com/Rproc/segreg_model/blob/main/docs/dissertacao_msc_ppgihd_2022.pdf) (em `Rproc/segreg_model`)

## Extensões implementadas sobre o modelo base JBarros (Barros, 2004)

Em relação ao modelo original *PeriProject* de **Joana Barros** ([`agent_model_java_JB`](https://github.com/Rproc/agent_model_java_JB)), este repositório adiciona o **Módulo de Segregação** descrito no Capítulo 3 da dissertação (+639 linhas em `Model.java` e +84 linhas em `Agent.java`):

- **Percepção da vizinhança de baixa renda (`Agent.checkDensity2()`):** percorre a vizinhança de Moore contando agentes inativos de baixa renda (`'b'`, peso 1) e agentes de baixa renda já consolidados (`'c'`, peso dobrado = 2).
- **Assentamento com segregação (`occup` em `Agent.java`):** ao tentar ocupar uma célula (vazia ou por expulsão de agente de menor renda), agentes de renda alta (`'r'`) e média (`'y'`) comparam `checkDensity2()` com um valor aleatório em `[0, 8]` e só se estabelecem se `around <= rand`.
- **Êxodo pós-estabelecimento (`prejudice` em `Model.java`):** agentes `'r'` e `'y'` já estabelecidos monitoram a vizinhança com `checkDensity2()`; quando a concentração de baixa renda/consolidados atinge ou supera o limiar `pred` e o sorteio satisfaz `predrandom`, o agente abandona a célula e busca novas áreas (reproduzindo a fuga das elites e a formação de novos centros).
- **Consolidação assistida por vizinhança (`neighCons` em `Model.java`):** incorpora a presença de vizinhos inativos de baixa renda (`'b'` e `'c'`) à regra de consolidação em favelas (`Color.cyan`, imunes à expulsão).
- **Condição inicial com zona consolidada anti-expulsão (`favSeed` em `Model.java`):** permite inicializar a simulação com um núcleo de agentes cianos consolidados (`sx=20..24`, `sy=30..37`), usado nos experimentos das Figuras 4.23–4.28 da dissertação.
- **Instrumentação para experimentos em lote (`buildRecord()`, `OutputMatrices`, `outpath`):** exportação automática de matrizes espaciais e séries temporais de agentes ativos/inativos para cálculo dos índices de segregação em Python/GIS.

## Estrutura do repositório

| Caminho | Descrição |
|---|---|
| `repastj/src/periproject/Model.java` | Classe principal da simulação multiagentes (regras de periferização, `prejudice`, `neighCons`, `favSeed` e exportação) |
| `repastj/src/periproject/Agent.java` | Comportamento dos agentes, percepção de vizinhança (`checkDensity2`) e regra de ocupação (`occup`) |
| `repastj/src/periproject/Conditions.java` | Verificações de estado e ocupação das células no espaço toroidal |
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

- **Modelo base original (Joana Barros, 2004):** [Rproc/agent_model_java_JB](https://github.com/Rproc/agent_model_java_JB)
- **Código-fonte estendido em Java/RepastJ (este repositório):** [Rproc/agent_model_java_Segreg](https://github.com/Rproc/agent_model_java_Segreg)
- **Execução local, dissertação (PDF) e análise espacial/índices de segregação em Python/GIS:** [Rproc/segreg_model](https://github.com/Rproc/segreg_model)
- **Versão adaptada para execução no cluster HPC da UFRRJ (`qsub`):** [Rproc/segreg_model_qsub](https://github.com/Rproc/segreg_model_qsub)