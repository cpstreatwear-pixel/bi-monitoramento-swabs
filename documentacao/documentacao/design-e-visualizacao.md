# Design e Visualização — BI Gestão da Qualidade Industrial

## 1. Visão geral

O design do BI de Gestão da Qualidade Industrial foi desenvolvido com foco na consolidação, apresentação e exploração dos indicadores relacionados ao acompanhamento da qualidade dos produtos industriais.

A solução integra informações provenientes dos registros de qualidade do SISAP e dos registros de R.A.s, permitindo acompanhar os resultados das verificações, os parâmetros de qualidade, o atendimento às especificações e a distribuição das não conformidades.

A estrutura visual foi organizada em três páginas principais, permitindo diferentes níveis de exploração das informações e proporcionando uma interface centralizada para acompanhamento dos indicadores pelo Controle de Qualidade.

## 2. Objetivos do design

- Centralizar os indicadores de qualidade industrial.
- Facilitar a interpretação dos resultados.
- Monitorar o atendimento às especificações dos produtos.
- Identificar os parâmetros com maior quantidade de não conformidades.
- Identificar os produtos com maior quantidade de ocorrências.
- Acompanhar os registros de R.A.s.
- Identificar os principais motivos associados às R.A.s.
- Permitir análises temporais.
- Integrar informações provenientes de diferentes fontes.
- Disponibilizar registros individualizados das verificações.
- Reduzir a necessidade de consultas manuais.
- Preservar a identidade visual institucional.
- Apoiar a tomada de decisão pelo Controle de Qualidade.

## 3. Identidade visual

### 3.1. Paleta de cores

A identidade visual foi desenvolvida considerando o padrão institucional da organização e a necessidade de diferenciação dos indicadores analíticos.

| Cor | Aplicação |
|---|---|
| Vermelho institucional | Cabeçalhos, elementos de identidade visual e acabamento das páginas. |
| Branco | Fundo das páginas e áreas de visualização. |
| Cinza | Textos complementares, bordas e elementos de organização. |
| Preto | Títulos, indicadores e informações principais. |
| Verde | Resultados conformes e identificação da série de R.A.s no gráfico de acompanhamento simultâneo. |
| Vermelho | Medições acima do limite e gráficos de não conformidades. |
| Laranja | Gráficos de distribuição das ocorrências e acompanhamento das R.A.s. |

A interpretação das cores deve considerar a legenda e a finalidade de cada visualização.

A utilização do verde na série de R.A.s possui finalidade de diferenciação gráfica, não representando uma classificação de conformidade.

### 3.2. Padronização visual

A estrutura visual contempla:

- Cabeçalhos institucionais.
- Identificação da organização.
- Segmentações posicionadas na região superior.
- Fundo predominantemente branco.
- Indicadores quantitativos e percentuais.
- Gráficos de barras horizontais.
- Gráficos de linhas.
- Gráficos de barras empilhadas.
- Tabelas de detalhamento.
- Bordas e sombreamentos.
- Separação visual entre componentes.
- Rodapé com acabamento institucional.

A padronização facilita a navegação e mantém a continuidade visual entre as páginas.

## 4. Arquitetura das páginas

O relatório foi organizado em três páginas principais.

```text
BI Gestão da Qualidade Industrial
                |
                +-- Visão Geral
                |      |
                |      +-- Indicadores consolidados
                |      +-- Atendimento às especificações
                |      +-- Parâmetros não conformes
                |      +-- Produtos não conformes
                |      +-- R.A.s mensais
                |      +-- R.A.s por motivo
                |      +-- Acompanhamento temporal integrado
                |
                +-- Parâmetros da Qualidade
                |      |
                |      +-- Indicadores proporcionais
                |      +-- Atendimento por parâmetro
                |      +-- Registros individualizados
                |      +-- Limites de especificação
                |
                +-- Qualidade Produtos
                       |
                       +-- Não conformidades por produto
                       +-- Não conformidades por data
                       +-- Detalhamento por parâmetro
```

A arquitetura permite transitar entre uma visão consolidada e análises direcionadas aos parâmetros e produtos.

## 5. Página — Visão Geral

### 5.1. Finalidade

A página de Visão Geral constitui a principal interface de acompanhamento dos indicadores de qualidade industrial.

Sua finalidade consiste em disponibilizar uma visão consolidada das informações provenientes das verificações de qualidade e dos registros de R.A.s.

A integração permite acompanhar diferentes aspectos da qualidade industrial em uma mesma página, preservando as particularidades, granularidades e regras de negócio das respectivas fontes.

### 5.2. Organização visual

```text
+-------------------------------------------------------+
| Identidade institucional e filtros                    |
+-------------------------------------------------------+
| Segmentação complementar                              |
+-------------------------------------------------------+
| Indicadores consolidados                              |
+---------------------------+---------------------------+
| Top parâmetros com NC     | R.A.s mensal              |
+---------------------------+---------------------------+
| Top produtos com NC       | R.A.s por motivo          |
+---------------------------+---------------------------+
| Acompanhamento mensal: R.A.s e medições acima do limite|
+-------------------------------------------------------+
```

A organização apresenta inicialmente os indicadores consolidados, seguidos pelas análises de distribuição e pelo acompanhamento temporal.

## 6. Indicadores consolidados

A página de Visão Geral apresenta sete indicadores principais.

| Indicador | Finalidade |
|---|---|
| KG Produzidos | Apresentar o volume de produção contabilizado. |
| Índice Atendimento EP | Apresentar o indicador de atendimento às especificações dos produtos. |
| % Fora da Especificação | Apresentar a proporção de resultados fora das especificações consideradas. |
| Índice Médio de Defeitos | Apresentar o indicador médio de defeitos conforme a metodologia implementada. |
| Total RA | Apresentar a quantidade de R.A.s contabilizadas pelo modelo. |
| Índice de Eficiência | Apresentar o indicador de eficiência conforme a lógica implementada. |
| Índice de Desvio | Apresentar o indicador de desvio conforme os critérios utilizados no modelo. |

### 6.1. Indicadores de produção

O indicador de quilogramas produzidos permite contextualizar o volume produtivo associado ao período analisado.

Sua avaliação considera a origem das informações, a granularidade dos registros e os filtros aplicados.

### 6.2. Indicadores de atendimento às especificações

Os indicadores de atendimento e resultados fora da especificação permitem acompanhar proporcionalmente os resultados das verificações de qualidade.

Esses indicadores complementam as análises quantitativas e permitem contextualizar o desempenho observado.

Os critérios de contabilização são estabelecidos pelas medidas e regras de negócio utilizadas no modelo semântico.

### 6.3. Índice Médio de Defeitos

O Índice Médio de Defeitos disponibiliza uma referência consolidada relacionada aos defeitos considerados pelo modelo.

Sua interpretação deve respeitar a metodologia de cálculo implementada.

O indicador não deve ser interpretado automaticamente como percentual de produtos defeituosos, considerando as particularidades dos parâmetros e verificações utilizados.

### 6.4. Total RA

O indicador Total RA apresenta a quantidade contabilizada de R.A.s conforme o contexto analítico.

Sua integração permite acompanhar os registros de ocorrências juntamente com os demais indicadores de qualidade industrial.

A contabilização deve respeitar a granularidade definida no modelo, considerando que uma mesma R.A. pode possuir diferentes registros e motivos associados.

### 6.5. Índices de eficiência e desvio

Os índices de eficiência e desvio complementam o acompanhamento consolidado da qualidade.

Sua interpretação considera os critérios estabelecidos nas respectivas medidas DAX.

Esses indicadores não devem ser automaticamente equiparados a indicadores de eficiência produtiva, OEE ou rendimento industrial.

## 7. Segmentações da Visão Geral

A página apresenta segmentações destinadas à contextualização dos indicadores.

| Segmentação | Finalidade |
|---|---|
| Dia | Seleção do dia correspondente. |
| Mês | Seleção do período mensal. |
| Ano | Seleção do período anual. |
| Turno | Contextualização por turno. |
| Linha | Contextualização por linha produtiva. |
| DESCRIÇÃO | Seleção conforme a descrição disponibilizada no modelo. |

A página também contempla uma segmentação complementar posicionada abaixo do cabeçalho.

A utilização conjunta dos filtros permite diferentes níveis de exploração das informações.

### 7.1. Integração dos filtros

A integração dos registros de R.A.s ao modelo contemplou testes de propagação dos filtros operacionais.

O comportamento das segmentações de turno e linha foi testado e validado pela responsável pelo desenvolvimento do relatório.

Os indicadores respondem adequadamente aos filtros operacionais conforme as configurações implementadas.

Essa validação permite utilizar as informações provenientes das diferentes fontes dentro do contexto operacional selecionado.

## 8. Top Parâmetros com Mais Não Conformidade

### 8.1. Finalidade

A visualização apresenta os parâmetros de qualidade com maior quantidade de não conformidades no contexto analisado.

Sua utilização permite identificar os principais parâmetros associados às ocorrências registradas.

### 8.2. Estrutura visual

- Gráfico de barras horizontais.
- Parâmetros de qualidade no eixo categórico.
- Quantidade de não conformidades como valor analítico.
- Rótulos quantitativos.
- Barras na cor laranja.
- Ordenação decrescente conforme os valores apresentados.

### 8.3. Aplicações

- Identificação dos parâmetros com maior quantidade de ocorrências.
- Comparação entre características de qualidade.
- Direcionamento de investigações.
- Identificação de possíveis recorrências.
- Apoio à priorização das análises.

A quantidade absoluta de ocorrências deve ser interpretada considerando o volume de verificações realizadas para cada parâmetro.

## 9. Top Produtos com Mais Não Conformidade

### 9.1. Finalidade

A visualização apresenta os produtos associados às maiores quantidades de não conformidades.

A estrutura permite identificar os produtos que concentram maior volume de ocorrências no contexto analisado.

### 9.2. Estrutura visual

- Gráfico de barras horizontais.
- Descrições dos produtos.
- Quantidade de não conformidades.
- Rótulos quantitativos.
- Ordenação decrescente.
- Recurso de rolagem para consulta das categorias adicionais.

### 9.3. Interpretação

A quantidade absoluta de não conformidades não representa necessariamente o percentual de produtos fora da especificação.

Produtos com maior volume de produção ou maior frequência de verificações podem apresentar maior quantidade absoluta de ocorrências.

A análise deve considerar o contexto produtivo e os critérios de contabilização estabelecidos.

## 10. R.A.s Mensal

### 10.1. Finalidade

O gráfico de R.A.s mensal permite acompanhar a distribuição temporal dos registros de R.A.s.

A visualização foi incorporada à página de Visão Geral, permitindo consultar as informações juntamente com os indicadores de qualidade provenientes do SISAP.

### 10.2. Estrutura visual

- Gráfico de linhas.
- Meses no eixo horizontal.
- Quantidade de R.A.s como valor analítico.
- Linha na cor laranja.
- Rótulos quantitativos.
- Organização cronológica dos períodos.

### 10.3. Aplicações

- Acompanhamento mensal das ocorrências.
- Identificação de períodos com maior quantidade de R.A.s.
- Comparação entre meses.
- Identificação de variações temporais.
- Apoio à investigação de recorrências.

A interpretação considera a atualização das bases, o contexto operacional e os critérios de contabilização das R.A.s.

## 11. R.A.s por Motivo

### 11.1. Finalidade

A visualização apresenta a distribuição das R.A.s conforme os motivos associados aos registros.

A estrutura permite identificar quais categorias concentram maior quantidade de ocorrências.

### 11.2. Estrutura visual

- Gráfico de barras horizontais.
- Motivos no eixo categórico.
- Quantidade contabilizada por motivo.
- Rótulos quantitativos.
- Barras na cor laranja.
- Ordenação decrescente.
- Recurso de rolagem.

### 11.3. Integração com o modelo

A visualização está associada à estrutura analítica de motivos das R.A.s.

A existência de uma tabela específica para os motivos permite explorar as ocorrências conforme suas respectivas classificações.

### 11.4. Granularidade dos motivos

Uma mesma R.A. pode estar associada a diferentes motivos.

Consequentemente, a soma das ocorrências por motivo não deve ser interpretada automaticamente como a quantidade total de R.A.s distintas.

Essa diferenciação constitui uma particularidade da estrutura analítica e deve ser preservada durante a interpretação dos indicadores.

## 12. Acompanhamento mensal integrado — SISAP e R.A.s

### 12.1. Finalidade

A página de Visão Geral contempla uma visualização destinada ao acompanhamento simultâneo dos registros de R.A.s e das medições classificadas como acima do limite.

A integração permite observar o comportamento temporal de informações provenientes de diferentes estruturas analíticas em um mesmo contexto visual.

A finalidade da visualização consiste na contextualização dos indicadores, e não no estabelecimento de equivalência direta entre eles.

### 12.2. Séries apresentadas

| Série | Representação |
|---|---|
| Total RA | Linha verde. |
| Medições Acima do Limite | Linha vermelha. |

### 12.3. Estrutura visual

- Gráfico de linhas com duas séries.
- Meses no eixo horizontal.
- Rótulos quantitativos.
- Legenda de identificação das séries.
- Acompanhamento temporal simultâneo.

### 12.4. Integração das fontes

```text
Registros SISAP                  Registros de R.A.s
       |                                 |
       v                                 v
Medições acima do limite              Total RA
       |                                 |
       +----------------+----------------+
                        |
                        v
               Contexto temporal
                        |
                        v
          Acompanhamento simultâneo
```

As séries compartilham o contexto temporal da visualização, preservando suas respectivas naturezas analíticas.

### 12.5. Regra de negócio — Independência dos indicadores

Os registros do SISAP e os registros de R.A.s possuem finalidades, granularidades e critérios de contabilização distintos.

As medições acima do limite representam verificações classificadas conforme os parâmetros e limites de especificação considerados pelo modelo.

As R.A.s representam registros de ocorrências formalizados conforme os procedimentos operacionais da organização.

Portanto:

- Uma medição acima do limite não implica necessariamente a abertura de uma R.A.
- Uma R.A. não representa necessariamente uma medição individual acima do limite.
- A quantidade de R.A.s não corresponde à totalidade das medições fora da especificação.
- As diferenças quantitativas entre as séries não representam, isoladamente, falhas de registro.
- A proximidade ou o distanciamento entre as linhas não estabelece equivalência entre os indicadores.
- A visualização não deve ser utilizada para estabelecer relações causais diretas.

A apresentação conjunta foi desenvolvida intencionalmente para facilitar o acompanhamento das informações dentro de um mesmo contexto temporal.

Essa característica constitui uma regra de negócio do projeto, e não uma inconsistência da modelagem ou da visualização.

## 13. Página — Parâmetros da Qualidade

### 13.1. Finalidade

A página de Parâmetros da Qualidade foi desenvolvida para permitir o acompanhamento individualizado dos parâmetros avaliados durante as verificações de qualidade industrial.

Sua estrutura combina indicadores proporcionais de atendimento às especificações com os registros detalhados das verificações.

### 13.2. Organização visual

```text
+-------------------------------------------------------+
| Identidade institucional e filtros                    |
+----------------------------+--------------------------+
| Características Qualidade  | PARÂMETROS               |
+----------------------------+--------------------------+
|                                                       |
| Atendimento às especificações por parâmetro           |
| Gráfico de barras empilhadas em 100%                   |
|                                                       |
+-------------------------------------------------------+
|                                                       |
| Tabela de registros individualizados                  |
|                                                       |
+-------------------------------------------------------+
```

A organização permite consultar inicialmente o desempenho proporcional dos parâmetros e, posteriormente, os registros associados.

## 14. Segmentações dos Parâmetros da Qualidade

A página apresenta as seguintes segmentações:

| Segmentação | Finalidade |
|---|---|
| Dia | Seleção do dia. |
| Mês | Seleção do mês. |
| Ano | Seleção do ano. |
| Turno | Contextualização por turno. |
| Linha | Contextualização por linha produtiva. |
| Código | Seleção conforme o código disponibilizado. |
| Características Qualidade | Seleção das características de qualidade. |
| PARÂMETROS | Seleção dos parâmetros avaliados. |

As segmentações relacionadas às características e aos parâmetros possuem destaque visual e estão posicionadas abaixo do cabeçalho.

A estrutura permite direcionar as análises para grupos específicos de informações.

## 15. Gráfico de atendimento por parâmetro

### 15.1. Finalidade

A visualização intitulada `Parâmetros da Qualidade` apresenta a distribuição proporcional dos resultados conformes e acima do limite para cada parâmetro.

A utilização de barras empilhadas em 100% permite acompanhar o atendimento às especificações entre diferentes parâmetros.

### 15.2. Classificação visual

| Classificação | Cor |
|---|---|
| Total Conforme | Verde |
| Acima do Limite | Vermelho |

### 15.3. Estrutura visual

- Gráfico de barras horizontais empilhadas em 100%.
- Identificação dos parâmetros.
- Distribuição proporcional dos resultados.
- Rótulos percentuais.
- Legenda de classificação.
- Recurso de rolagem.

### 15.4. Exemplo demonstrativo

| Parâmetro | Conforme | Acima do limite |
|---|---:|---:|
| Parâmetro A | 95% | 5% |
| Parâmetro B | 82% | 18% |
| Parâmetro C | 100% | 0% |

Os valores apresentados são fictícios.

### 15.5. Aplicações

- Acompanhamento proporcional dos parâmetros.
- Identificação dos parâmetros com menor atendimento.
- Identificação das características com maior proporção de desvios.
- Acompanhamento dos resultados conforme os filtros.
- Direcionamento da análise dos registros detalhados.

### 15.6. Critérios de interpretação

A classificação dos resultados considera as regras de negócio e as medidas utilizadas no modelo.

A avaliação respeita os limites específicos de cada parâmetro.

A utilização de indicadores proporcionais permite contextualizar os resultados sem depender da soma dos valores brutos das medições.

## 16. Tabela de registros individualizados

### 16.1. Finalidade

A tabela disponibilizada na página de Parâmetros da Qualidade permite consultar os registros detalhados das verificações realizadas.

A estrutura complementa os indicadores consolidados e permite investigar as informações que compõem os resultados analíticos.

### 16.2. Campos apresentados

| Campo | Finalidade |
|---|---|
| Verificação | Identificação da verificação realizada. |
| Data | Referência temporal do registro. |
| Turno | Identificação do turno. |
| Linha | Identificação da linha produtiva. |
| Hora Realizada | Informação temporal da realização. |
| DESC_FORMULA | Identificador associado à fórmula ou ao produto. |
| DESCRIÇÃO | Descrição do produto. |
| DESC_PARAM | Descrição do parâmetro avaliado. |
| Limite Especificação | Limite de referência disponibilizado no modelo. |
| Qualidade Lançada | Valor registrado durante a verificação. |

### 16.3. Recursos visuais

A tabela utiliza:

- Cabeçalhos de identificação.
- Alternância de cores entre linhas.
- Ordenação de registros.
- Rolagem vertical.
- Rolagem horizontal.
- Apresentação dos valores numéricos.
- Linha de totalização.

### 16.4. Aplicações

- Consulta dos registros de qualidade.
- Comparação entre valores registrados e limites.
- Identificação do produto avaliado.
- Identificação dos parâmetros.
- Contextualização por turno e linha.
- Investigação de resultados.
- Apoio à conferência dos indicadores.

### 16.5. Totalização da coluna Qualidade Lançada

A tabela apresenta uma totalização visual da coluna `Qualidade Lançada`.

Entretanto, essa totalização não integra os critérios de avaliação utilizados pela organização e não é considerada nas análises operacionais.

A avaliação da qualidade é realizada considerando os registros individualizados, os respectivos parâmetros, os limites de especificação e as medidas analíticas desenvolvidas.

A soma exibida na tabela não constitui um indicador oficial de qualidade industrial.

Sua eventual remoção representa um ajuste de apresentação visual, sem alteração da metodologia de análise utilizada pela empresa.

A presença dessa totalização não constitui uma pendência funcional do projeto.

### 16.6. Informações temporais

A coluna `Hora Realizada` permite contextualizar temporalmente os registros das verificações.

A informação é apresentada conforme o formato disponibilizado pelo modelo, complementando a identificação da data, do turno e da linha produtiva.

## 17. Página — Qualidade Produtos

### 17.1. Finalidade

A página de Qualidade Produtos foi desenvolvida para permitir a exploração das não conformidades associadas aos produtos industriais.

A estrutura disponibiliza análises por produto e por data de produção, complementadas pela possibilidade de segmentação das informações.

### 17.2. Organização visual

```text
+-------------------------------------------------------+
| Identidade institucional e filtros                    |
+----------------------------+--------------------------+
| Características Qualidade  | PARÂMETROS               |
+----------------------------+--------------------------+
|                                                       |
| Não Conformidades por produto                         |
|                                                       |
+-------------------------------------------------------+
|                                                       |
| Não Conformidades por Data de Produção                 |
|                                                       |
+-------------------------------------------------------+
```

A organização prioriza a identificação dos produtos e a contextualização das ocorrências conforme os períodos e parâmetros apresentados.

## 18. Segmentações da Qualidade Produtos

A página utiliza segmentações semelhantes às disponibilizadas na página de Parâmetros da Qualidade.

| Segmentação | Finalidade |
|---|---|
| Dia | Seleção do dia. |
| Mês | Seleção do mês. |
| Ano | Seleção do ano. |
| Turno | Seleção do turno. |
| Linha | Seleção da linha produtiva. |
| Código | Seleção do identificador correspondente. |
| Características Qualidade | Seleção das características avaliadas. |
| PARÂMETROS | Seleção dos parâmetros de qualidade. |

A estrutura permite direcionar a análise para diferentes produtos, períodos e contextos operacionais.

## 19. Gráfico de Não Conformidades

### 19.1. Finalidade

A visualização apresenta a distribuição das não conformidades entre os produtos disponibilizados no modelo.

### 19.2. Estrutura visual

- Gráfico de linhas.
- Descrições dos produtos no eixo horizontal.
- Quantidade de não conformidades.
- Linha na cor vermelha.
- Rótulos quantitativos.
- Organização das categorias conforme os valores apresentados.

### 19.3. Interpretação

Como o eixo horizontal representa categorias de produtos, a visualização demonstra uma distribuição categórica.

A linha possui finalidade de representação gráfica da distribuição dos valores, não constituindo uma evolução cronológica.

### 19.4. Tratamento das categorias sem identificação

Durante o desenvolvimento e a revisão do relatório, foi identificada a apresentação de ocorrências agrupadas na categoria `(Em branco)`.

A situação foi posteriormente corrigida pela responsável pelo desenvolvimento.

A correção foi incorporada à versão atual do relatório.

Dessa forma, a situação anteriormente identificada não constitui uma pendência ativa do projeto.

Durante futuras atualizações, recomenda-se preservar o acompanhamento da integridade dos identificadores e da correspondência entre os registros e os cadastros de produtos.

## 20. Não Conformidades por Data de Produção

### 20.1. Finalidade

A visualização apresenta as não conformidades contextualizadas conforme as datas de produção e as categorias exibidas no eixo horizontal.

A estrutura permite explorar as ocorrências associadas aos períodos selecionados.

### 20.2. Estrutura visual

- Gráfico de linhas.
- Linha na cor vermelha.
- Rótulos quantitativos.
- Datas de produção.
- Categorias de parâmetros.
- Agrupamento das informações por data.

### 20.3. Hierarquia analítica

A representação apresenta diferentes categorias de parâmetros agrupadas sob as respectivas datas.

Essa organização permite contextualizar as ocorrências por data e característica avaliada.

A interpretação considera a estrutura hierárquica da visualização, diferenciando as categorias de parâmetros dos agrupamentos temporais.

### 20.4. Comparação entre anos

A seleção de determinado dia e mês, sem restrição de ano, permite visualizar registros correspondentes a diferentes anos disponíveis no modelo.

Essa característica possibilita análises históricas entre datas equivalentes.

A interpretação considera a disponibilidade de registros e o contexto de cada período.

## 21. Integração visual entre SISAP e R.A.s

A incorporação dos registros de R.A.s ampliou a capacidade analítica da página de Visão Geral.

A estrutura passou a disponibilizar informações provenientes das verificações de qualidade e dos registros de ocorrências em uma mesma interface.

```text
SISAP
   |
   +-- Verificações de qualidade
   +-- Parâmetros avaliados
   +-- Limites de especificação
   +-- Medições acima do limite
   |
   +----------------------------+
                                |
                                v
                       BI Gestão da Qualidade
                                ^
                                |
   +----------------------------+
   |
Registros de R.A.s
   |
   +-- Quantidade de R.A.s
   +-- Distribuição mensal
   +-- Motivos associados
```

A integração permite:

- Acompanhamento centralizado.
- Contextualização temporal.
- Identificação dos principais motivos.
- Contextualização das ocorrências.
- Análise complementar das diferentes fontes.
- Aplicação dos filtros operacionais validados.

A integração visual não pressupõe correspondência individual entre as verificações do SISAP e os registros de R.A.s.

A independência analítica entre essas estruturas constitui uma regra de negócio estabelecida.

## 22. Integração com a automação das bases

Os registros de R.A.s utilizados na estrutura analítica são disponibilizados por meio da consolidação das planilhas mensais.

O processo utiliza Google Apps Script para organização do histórico e atualização dos períodos correspondentes.

A arquitetura pode ser representada da seguinte forma:

```text
Planilhas mensais de qualidade
               |
               v
Google Apps Script
               |
               +-- LOG_ATUALIZACAO
               |
               v
DADOS_RA
               |
               v
Power Query
               |
               v
Modelo semântico
               |
               v
Indicadores e visualizações
```

O log de atualização constitui uma estrutura de monitoramento técnico da automação.

Nas páginas documentadas, não existe uma visualização específica identificada para acompanhamento desse log.

A atualização das bases consolidadas e a atualização do modelo semântico constituem processos distintos.

A disponibilização das informações no relatório depende da conclusão adequada das etapas correspondentes.

A metodologia de consolidação, atualização e monitoramento encontra-se detalhada na documentação específica de automação.

## 23. Navegação entre páginas

O relatório utiliza a estrutura de navegação por páginas do Power BI.

As páginas disponibilizadas são:

1. Visão Geral.
2. Parâmetros da Qualidade.
3. Qualidade Produtos.

A separação permite organizar os diferentes objetivos analíticos sem concentrar todas as informações em uma única interface.

A Visão Geral funciona como estrutura consolidada, enquanto as demais páginas permitem aprofundar as análises relacionadas aos parâmetros e produtos.

## 24. Interatividade e contexto de filtragem

A utilização de segmentações permite contextualizar os resultados conforme os critérios disponibilizados.

A integração entre tabelas, medidas e visualizações considera:

- Relacionamentos do modelo.
- Direção de propagação dos filtros.
- Dimensões compartilhadas.
- Medidas DAX.
- Configurações de interação.
- Granularidade das tabelas fato.
- Campos utilizados em cada visualização.

### 24.1. Validação das interações

Após a incorporação dos registros de R.A.s, foram realizados testes de comportamento dos filtros operacionais.

A propagação dos filtros de turno e linha foi validada pela responsável pelo desenvolvimento.

Os indicadores associados respondem corretamente aos contextos operacionais testados.

A integração permite utilizar as diferentes estruturas analíticas em uma mesma interface, respeitando suas respectivas regras de negócio.

### 24.2. Preservação do comportamento

Durante futuras alterações no modelo semântico, recomenda-se preservar as configurações responsáveis pelo comportamento validado.

Alterações em relacionamentos, dimensões, medidas ou interações devem ser acompanhadas de novos testes de regressão.

Essa recomendação possui caráter preventivo e não representa uma inconsistência existente.

## 25. Níveis de exploração analítica

| Nível | Estrutura | Finalidade |
|---|---|---|
| 1 | Indicadores consolidados | Acompanhamento geral da qualidade industrial. |
| 2 | Distribuição das ocorrências | Identificação dos principais produtos, parâmetros e motivos. |
| 3 | Análise temporal | Acompanhamento mensal e histórico. |
| 4 | Indicadores proporcionais | Acompanhamento do atendimento às especificações. |
| 5 | Registros individualizados | Consulta das verificações e dos valores registrados. |

A organização permite que o usuário selecione o nível de detalhamento adequado à sua necessidade.

## 26. Experiência do usuário

O desenvolvimento visual buscou facilitar a consulta das informações pelos profissionais envolvidos no acompanhamento da qualidade industrial.

Entre os princípios utilizados estão:

- Centralização dos indicadores.
- Organização hierárquica das informações.
- Padronização entre páginas.
- Identificação objetiva das visualizações.
- Disponibilização de filtros.
- Diferenciação visual das classificações.
- Separação entre indicadores consolidados e registros detalhados.
- Redução da dependência de consultas manuais.
- Integração de diferentes fontes.
- Preservação da identidade institucional.

A utilização de gráficos e tabelas complementares permite diferentes formas de exploração das informações.

A organização visual considera as necessidades operacionais e os critérios de avaliação utilizados pelo Controle de Qualidade.

## 27. Integração com o Power BI Service

O relatório é disponibilizado por meio do Power BI Service.

A publicação permite o acesso às páginas e visualizações conforme as permissões estabelecidas.

A disponibilidade das informações depende:

- Das permissões de acesso.
- Da disponibilidade das fontes de dados.
- Da atualização das bases consolidadas.
- Das credenciais configuradas.
- Da atualização do modelo semântico.
- Da integridade dos relacionamentos.
- Do funcionamento das medidas DAX.

O acompanhamento das atualizações deve considerar tanto a automação das bases de R.A.s quanto o histórico de atualização do Power BI Service.

## 28. Correções e validações realizadas

Durante o desenvolvimento e a revisão do relatório, foram realizadas correções e validações destinadas à preservação da consistência das informações apresentadas.

| Item | Situação |
|---|---|
| Ocorrências agrupadas na categoria `(Em branco)` | Corrigido. |
| Propagação dos filtros de turno | Testado e validado. |
| Propagação dos filtros de linha | Testado e validado. |
| Comportamento dos indicadores de R.A.s nos contextos operacionais testados | Validado. |
| Integração visual entre SISAP e R.A.s | Implementada. |
| Independência analítica entre SISAP e R.A.s | Regra de negócio estabelecida. |
| Totalização da coluna Qualidade Lançada | Elemento visual não considerado nas análises operacionais. |

As correções e validações foram informadas pela responsável pelo desenvolvimento do projeto.

As situações corrigidas não devem ser classificadas como pendências ativas.

As particularidades decorrentes das regras de negócio não devem ser interpretadas como falhas de desenvolvimento.

## 29. Orientações para interpretação dos indicadores

A utilização adequada do relatório depende da compreensão das regras de negócio e das particularidades de cada estrutura analítica.

| Elemento | Orientação |
|---|---|
| Quantidade de não conformidades | Considerar o volume de verificações e o contexto operacional. |
| Percentuais de atendimento | Interpretar conforme os critérios das medidas implementadas. |
| Total RA | Considerar a granularidade definida para a contabilização. |
| R.A.s por motivo | Considerar a possibilidade de múltiplos motivos associados a uma mesma R.A. |
| SISAP e R.A.s | Interpretar como indicadores independentes apresentados em contexto temporal compartilhado. |
| Qualidade Lançada | Avaliar os registros individualizados conforme os respectivos parâmetros. |
| Totalização da Qualidade Lançada | Desconsiderar na análise operacional. |
| Gráficos por produto | Interpretar como distribuição categórica. |
| Gráficos por data | Considerar os agrupamentos temporais e categóricos apresentados. |
| Filtros operacionais | Utilizar conforme os contextos disponibilizados e validados. |

Essas orientações constituem parte da metodologia de utilização do relatório.

## 30. Riscos potenciais relacionados à manutenção

Os riscos apresentados nesta seção possuem caráter preventivo.

Não representam falhas atualmente identificadas ou pendências de correção.

| Risco potencial | Consequência possível | Controle recomendado |
|---|---|---|
| Inclusão de produtos sem correspondência cadastral | Ocorrências sem identificação adequada. | Conferir a integridade dos cadastros. |
| Alteração indevida dos limites de especificação | Classificação inadequada das verificações. | Validar os parâmetros de referência. |
| Alteração dos relacionamentos | Modificação do comportamento dos filtros. | Reexecutar os testes de propagação. |
| Alteração das medidas DAX | Modificação dos indicadores consolidados. | Comparar os resultados anteriores e posteriores. |
| Duplicação de registros de R.A.s | Superestimação das ocorrências. | Preservar os critérios de consolidação e contagem. |
| Alteração da classificação dos motivos | Modificação da distribuição das ocorrências. | Validar os critérios de classificação. |
| Falha na atualização das bases | Disponibilização de informações desatualizadas. | Acompanhar o log da automação. |
| Falha na atualização do modelo | Divergência entre a origem e o relatório. | Acompanhar o histórico do Power BI Service. |
| Interpretação inadequada das séries SISAP e R.A.s | Conclusões incompatíveis com as regras de negócio. | Preservar as orientações de interpretação. |
| Alteração indevida das visualizações | Comprometimento da organização analítica. | Preservar a estrutura e a documentação. |
| Utilização da totalização de Qualidade Lançada como indicador | Interpretação de valores sem finalidade operacional. | Preservar a orientação de desconsideração da soma. |

A identificação preventiva desses riscos busca facilitar a continuidade da manutenção e reduzir a possibilidade de inconsistências futuras.

## 31. Procedimentos recomendados de manutenção

Antes de realizar alterações nas páginas ou visualizações, recomenda-se:

1. Identificar a finalidade da alteração.
2. Conferir os campos utilizados.
3. Verificar as medidas DAX associadas.
4. Avaliar os relacionamentos.
5. Conferir a granularidade dos registros.
6. Revalidar a propagação dos filtros, quando aplicável.
7. Preservar os critérios de conformidade.
8. Conferir a correspondência dos produtos.
9. Conferir os registros de R.A.s.
10. Avaliar as classificações dos motivos.
11. Comparar os indicadores anteriores e posteriores.
12. Preservar a identidade visual.
13. Verificar a legibilidade dos componentes.
14. Testar as páginas após a publicação.
15. Conferir a atualização das fontes.
16. Registrar as alterações realizadas.

A manutenção deve considerar que uma alteração no modelo semântico pode impactar simultaneamente diferentes páginas e indicadores.

## 32. Checklist de manutenção e validação

| Item | Critério de conferência |
|---|---|
| Indicadores consolidados | Correspondência com os registros e medidas. |
| Quilogramas produzidos | Preservação dos critérios de contabilização. |
| Atendimento EP | Preservação dos critérios de cálculo. |
| Fora da especificação | Classificação compatível com os limites. |
| Total RA | Contabilização conforme a granularidade definida. |
| Motivos | Preservação dos critérios de classificação e contagem. |
| Filtros temporais | Contextualização correta dos períodos. |
| Filtros operacionais | Preservação do comportamento anteriormente validado. |
| Produtos | Correspondência com o cadastro. |
| Parâmetros | Identificação e limites corretos. |
| Categorias em branco | Monitoramento preventivo de novas inconsistências. |
| Tabelas | Correspondência com os registros detalhados. |
| Totalizações | Preservação das orientações de interpretação. |
| SISAP e R.A.s | Preservação da independência analítica. |
| Atualização | Correspondência com as bases disponíveis. |
| Publicação | Funcionamento das páginas no Power BI Service. |

O checklist constitui um procedimento de manutenção preventiva para futuras alterações.

Sua existência não implica que os itens apresentados estejam pendentes de validação na versão atual.

## 33. Diferenciais técnicos

- Integração entre registros do SISAP e registros de R.A.s.
- Centralização dos indicadores de qualidade industrial.
- Desenvolvimento de indicadores quantitativos e proporcionais.
- Acompanhamento do atendimento às especificações.
- Identificação dos parâmetros com maior quantidade de ocorrências.
- Identificação dos produtos com maior quantidade de não conformidades.
- Desenvolvimento de análises por motivo de R.A.
- Acompanhamento temporal integrado de diferentes fontes.
- Preservação das particularidades analíticas de cada fonte.
- Integração com bases consolidadas automaticamente.
- Disponibilização de registros individualizados.
- Comparação entre valores registrados e limites de especificação.
- Utilização de dimensões compartilhadas.
- Desenvolvimento de segmentações analíticas.
- Validação da propagação dos filtros operacionais.
- Tratamento de inconsistências identificadas durante o desenvolvimento.
- Padronização visual institucional.
- Aplicação de Business Intelligence ao Controle de Qualidade Industrial.

## 34. Possíveis melhorias futuras

A arquitetura desenvolvida permite a incorporação de funcionalidades complementares conforme as necessidades da organização.

Entre as possibilidades de evolução estão:

- Desenvolvimento de uma página específica para análise detalhada das R.A.s.
- Desenvolvimento de indicadores proporcionais por produto.
- Desenvolvimento de análises de Pareto por motivo.
- Desenvolvimento de análises de Pareto por parâmetro.
- Contextualização das ocorrências pelo volume produzido.
- Desenvolvimento de indicadores de qualidade dos dados.
- Monitoramento automatizado da integridade cadastral.
- Desenvolvimento de uma página de monitoramento das atualizações.
- Integração analítica do log de atualização.
- Desenvolvimento de alertas de inconsistências.
- Formalização de um dicionário de indicadores.
- Aprimoramento da acessibilidade visual.
- Desenvolvimento de recursos adicionais de detalhamento.
- Remoção opcional da totalização visual da coluna Qualidade Lançada.

As melhorias apresentadas possuem caráter evolutivo e não constituem requisitos pendentes para utilização da solução atualmente desenvolvida.

## 35. Competências técnicas aplicadas

- Business Intelligence.
- Microsoft Power BI Desktop.
- Microsoft Power BI Service.
- Power Query.
- Linguagem DAX.
- Modelagem dimensional.
- Integração de fontes de dados.
- Desenvolvimento de dashboards.
- Visualização de dados.
- Desenvolvimento de indicadores.
- Análise de conformidade.
- Análise de parâmetros de qualidade.
- Análise de não conformidades.
- Análise de registros de R.A.s.
- Análise temporal.
- Design de interfaces analíticas.
- Automação de bases de dados.
- Google Apps Script.
- Validação de filtros e interações.
- Controle de Qualidade Industrial.
- Documentação técnica.

## 36. Evidências visuais

A documentação visual contempla as três páginas principais disponibilizadas no relatório.

### Evidência 01 — Visão Geral

Apresentação dos indicadores consolidados, distribuição das não conformidades por parâmetro e produto, acompanhamento mensal das R.A.s, distribuição por motivo e acompanhamento simultâneo das R.A.s e medições acima do limite.

### Evidência 02 — Parâmetros da Qualidade

Apresentação dos indicadores proporcionais de conformidade por parâmetro, segmentações e tabela de registros individualizados das verificações.

### Evidência 03 — Qualidade Produtos

Apresentação das não conformidades por produto e das ocorrências contextualizadas por data de produção e parâmetros.

As evidências permitem documentar a arquitetura visual e os recursos implementados nas páginas principais do relatório.

Capturas de tela anteriores às correções podem apresentar situações já tratadas durante o desenvolvimento.

Para fins de documentação da versão atual, devem ser priorizadas as evidências correspondentes ao relatório atualizado.

## 37. Confidencialidade

Os registros de produção, especificações dos produtos, códigos internos, descrições comerciais, resultados das verificações, registros de R.A.s, indicadores industriais e demais informações corporativas devem permanecer protegidos.

A disponibilização pública de capturas de tela, arquivos PDF, bases de dados ou relatórios depende da autorização aplicável.

Para fins demonstrativos e de portfólio profissional, recomenda-se utilizar dados fictícios ou anonimizados.

A documentação apresenta a metodologia, a arquitetura visual e os recursos desenvolvidos, sem reproduzir os resultados quantitativos reais da organização.

## 38. Considerações finais

O BI de Gestão da Qualidade Industrial foi desenvolvido para integrar diferentes estruturas de informação em uma interface centralizada de acompanhamento dos indicadores de qualidade.

A incorporação dos registros de R.A.s, associada à automação das bases, ampliou a capacidade analítica do relatório e permitiu contextualizar diferentes informações operacionais em um mesmo ambiente.

O desenvolvimento contemplou a organização visual, o tratamento de inconsistências identificadas, a validação dos filtros operacionais e a preservação das regras de negócio aplicáveis.

A apresentação simultânea dos indicadores provenientes do SISAP e dos registros de R.A.s respeita a independência analítica dessas informações.

As orientações de manutenção e os riscos potenciais documentados possuem finalidade preventiva, buscando preservar a continuidade e a confiabilidade da solução durante futuras alterações.

## 39. Autoria

**Anne Caroline Marquez Bragante**

Desenvolvimento de soluções de Business Intelligence aplicadas ao Controle de Qualidade Industrial, com integração entre modelagem dimensional, tratamento de dados, automação de bases, indicadores de conformidade e visualização analítica.
