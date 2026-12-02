# Modelagem de Dados

## 1. Visão geral

A modelagem de dados do BI de Gestão da Qualidade Industrial foi desenvolvida utilizando conceitos de modelagem dimensional, com integração de diferentes fontes de informações operacionais.

O modelo contempla registros de monitoramento da qualidade provenientes do SISAP, cadastros complementares, parâmetros de especificação dos produtos e registros de R.A.s.

A estrutura permite relacionar os resultados dos monitoramentos aos respectivos produtos, períodos e parâmetros de qualidade, possibilitando análises integradas de conformidade e não conformidade.

Com a incorporação dos registros de R.A.s, o modelo passou a contemplar múltiplas tabelas fato conectadas a dimensões compartilhadas.

## 2. Arquitetura da modelagem

A arquitetura utiliza conceitos de esquema estrela e constelação de fatos, considerando a existência de diferentes processos analíticos integrados por dimensões comuns.

A estrutura contempla:

- Tabelas fato.
- Tabelas dimensionais.
- Tabelas auxiliares.
- Cadastros de parâmetros.
- Dimensão temporal.
- Chaves de relacionamento.
- Relacionamentos ativos.
- Propagação de filtros.
- Integração de diferentes granularidades de informação.

A organização busca evitar relacionamentos diretos desnecessários entre tabelas fato, utilizando dimensões compartilhadas para contextualização dos indicadores.

## 3. Tabelas fato

### 3.1. fatoSISAPqualidade

Tabela responsável pelo armazenamento dos registros de monitoramento da qualidade provenientes do SISAP.

Sua finalidade é disponibilizar os resultados operacionais para comparação com os parâmetros e limites de especificação estabelecidos.

A tabela contempla informações relacionadas a:

- Produtos monitorados.
- Resultados dos monitoramentos.
- Parâmetros avaliados.
- Períodos de realização.
- Turnos.
- Linhas de produção.
- Chaves de identificação dos parâmetros.

A integração com o cadastro de parâmetros permite contextualizar os resultados conforme as especificações aplicáveis.

### 3.2. fatoRA

Tabela responsável pelo armazenamento dos registros de R.A.s provenientes da base consolidada `DADOS_RA`.

A base de origem é alimentada por uma automação desenvolvida utilizando Google Apps Script, responsável pela consolidação e atualização dos arquivos mensais.

A tabela contempla informações relacionadas a:

- Número da R.A.
- Data da R.A.
- Local da não conformidade.
- Setor de encaminhamento.
- Turno.
- Linha de produção.
- Código do produto.
- Descrição do produto.
- Horário.
- Descrição da não conformidade.
- Identificação do arquivo de origem.

Os registros passam por tratamento no Power Query antes de serem disponibilizados no modelo analítico.

A tabela permite realizar análises relacionadas às ocorrências formalizadas por meio das R.A.s.

### 3.3. RA Motivos

Tabela analítica derivada dos registros de R.A.s, destinada ao detalhamento e à classificação dos motivos das não conformidades.

Sua estrutura permite separar a análise dos motivos da análise dos registros gerais de R.A.s.

A tabela possibilita:

- Identificação dos motivos das não conformidades.
- Análise da distribuição das ocorrências.
- Comparação entre categorias de motivos.
- Análise por produto.
- Análise por período.
- Identificação de possíveis recorrências.

A separação entre `fatoRA` e `RA Motivos` permite trabalhar com diferentes níveis de detalhamento sem comprometer a interpretação dos indicadores.

## 4. Tabelas dimensionais

### 4.1. Códigos

Dimensão responsável pela identificação dos produtos utilizados nos processos de monitoramento da qualidade.

A tabela centraliza os códigos dos produtos e permite sua associação aos diferentes conjuntos de informações.

**Chave de relacionamento:** `CÓD`

Sua utilização como dimensão compartilhada permite:

- Padronização da identificação dos produtos.
- Aplicação de filtros comuns.
- Integração entre os registros de qualidade e as R.A.s.
- Redução da necessidade de cadastros independentes.
- Análise comparativa entre produtos.

### 4.2. Calendário

Dimensão responsável pela contextualização temporal dos registros.

**Chave de relacionamento:** `Date`

A dimensão permite estruturar análises por diferentes períodos, incluindo:

- Data.
- Dia.
- Mês.
- Ano.
- Períodos de acompanhamento.

Sua utilização como dimensão compartilhada possibilita a aplicação de filtros temporais aos diferentes processos analíticos presentes no modelo.

## 5. Cadastro de parâmetros

### 5.1. Cadastro Parametros

Tabela responsável pelo armazenamento das informações relacionadas aos parâmetros de qualidade e às especificações aplicáveis aos produtos.

Sua finalidade é disponibilizar as referências necessárias para avaliação dos resultados registrados nos monitoramentos.

A estrutura considera que um mesmo produto pode possuir diferentes parâmetros e especificações, conforme as características do monitoramento.

A associação pode envolver:

- Código do produto.
- Parâmetro avaliado.
- Turno.
- Linha de produção.
- Limites de especificação.
- Chaves de identificação dos parâmetros.

A tabela permite relacionar os resultados operacionais às respectivas referências de controle.

## 6. Chaves de relacionamento

### 6.1. Código do produto

O código do produto é utilizado como identificador para integração entre os cadastros e os registros operacionais.

A utilização de uma dimensão centralizada permite relacionar diferentes tabelas ao mesmo cadastro de produtos.

### 6.2. Data

A data é utilizada para integração dos registros à dimensão Calendário.

Essa estrutura permite a aplicação de filtros temporais e o desenvolvimento de análises comparativas entre períodos.

### 6.3. ChaveParametro

A chave de identificação dos parâmetros permite associar os registros de monitoramento às respectivas especificações.

Sua utilização considera a necessidade de diferenciar parâmetros relacionados a um mesmo produto, evitando que a associação seja realizada exclusivamente pelo código do produto quando existem diferentes condições de monitoramento.

A chave permite contextualizar os resultados conforme os parâmetros aplicáveis.

## 7. Relacionamentos

### 7.1. Relacionamentos do monitoramento da qualidade

| Tabela de origem | Coluna | Tabela relacionada | Coluna | Cardinalidade |
|---|---|---|---|---|
| Cadastro Parametros | DESC_FORMULA | Códigos | CÓD | Muitos para um |
| fatoSISAPqualidade | ChaveParametro | Cadastro Parametros | ChaveParametro | Muitos para um |

A estrutura permite associar os produtos aos respectivos parâmetros e os registros de monitoramento às especificações correspondentes.

### 7.2. Relacionamentos dos registros de R.A.s

| Tabela fato | Coluna | Dimensão | Coluna | Cardinalidade |
|---|---|---|---|---|
| fatoRA | CÓDIGO DO PRODUTO | Códigos | CÓD | Muitos para um |
| fatoRA | DATA DO RA | Calendário | Date | Muitos para um |
| RA Motivos | CÓDIGO DO PRODUTO | Códigos | CÓD | Muitos para um |
| RA Motivos | DATA DO RA | Calendário | Date | Muitos para um |

Os relacionamentos das tabelas de R.A.s apresentam as seguintes características:

- Cardinalidade muitos para um (*:1).
- Relacionamentos ativos.
- Direção de filtragem unidirecional.
- Propagação de filtros das dimensões para as tabelas fato.

Essa configuração permite utilizar as dimensões existentes sem duplicar os cadastros de produtos e calendário.

## 8. Representação conceitual do modelo

```text
                         CÓDIGOS
                            │
             ┌──────────────┼──────────────┐
             │              │              │
             ▼              ▼              ▼
    Cadastro Parametros   fatoRA       RA Motivos
             │              ▲              ▲
             ▼              │              │
    fatoSISAPqualidade      └──────┬───────┘
                                   │
                              CALENDÁRIO
```

A representação apresenta os principais caminhos de integração dos cadastros de produtos, parâmetros e registros de R.A.s.

O diagrama possui finalidade conceitual e não representa necessariamente todos os relacionamentos existentes no modelo.

## 9. Granularidade dos dados

A modelagem considera que diferentes processos operacionais possuem diferentes níveis de detalhamento.

| Tabela | Granularidade analítica |
|---|---|
| fatoSISAPqualidade | Registros de monitoramento da qualidade. |
| fatoRA | Registros associados às R.A.s. |
| RA Motivos | Detalhamento dos motivos associados às R.A.s. |
| Cadastro Parametros | Especificações e combinações de parâmetros. |
| Códigos | Identificação dos produtos. |
| Calendário | Uma linha por data. |

Uma mesma R.A. pode estar associada a múltiplos registros operacionais.

Por esse motivo, a quantidade de linhas da tabela não deve ser interpretada automaticamente como quantidade de R.A.s distintas.

A definição dos indicadores deve considerar a granularidade da tabela utilizada e a chave adequada para identificação dos registros.

A separação entre os registros gerais e os motivos permite reduzir o risco de interpretações incorretas decorrentes da repetição de informações.

## 10. Integração com a automação de dados

Os registros de R.A.s são provenientes de uma base consolidada automaticamente utilizando Google Apps Script.

A automação é responsável pela extração dos arquivos mensais, consolidação histórica, atualização por período e identificação dos arquivos de origem.

O Power Query realiza o tratamento complementar necessário para disponibilização dos registros no modelo dimensional.

### 10.1. Fluxo de integração

```text
Planilhas mensais de R.A.s
             │
             ▼
     Google Apps Script
             │
      ┌──────┴─────────┐
      ▼                ▼
   DADOS_RA     LOG_ATUALIZACAO
      │                │
      ▼                ▼
  Power Query    Monitoramento
      │           da automação
      │
      ├── fatoRA
      │
      └── RA Motivos
             │
             ▼
    Modelagem dimensional
             │
             ▼
       Indicadores DAX
             │
             ▼
         Power BI
```

A estrutura estabelece uma separação entre as etapas de consolidação, monitoramento, transformação e análise dos dados.

### 10.2. Rastreabilidade

A automação acrescenta a coluna `ARQUIVO_ORIGEM` aos registros consolidados.

Essa informação permite identificar a planilha mensal da qual cada registro foi extraído.

A rastreabilidade contribui para:

- Investigação de inconsistências.
- Identificação da origem dos registros.
- Conferência dos períodos processados.
- Atualização seletiva das informações.
- Manutenção dos dados históricos.

### 10.3. Log de atualização

A automação possui uma estrutura de monitoramento armazenada na aba `LOG_ATUALIZACAO`.

O log registra informações relacionadas ao período processado, resultado da execução, quantidade de registros importados, duração do processamento e mensagens de sucesso ou erro.

Essa estrutura possui finalidade operacional e não deve ser confundida com uma tabela fato de monitoramento da qualidade.

O log é mantido separadamente da base consolidada de R.A.s.

## 11. Tratamento da qualidade dos dados

As bases operacionais apresentam características decorrentes de sua utilização para preenchimento e consulta manual.

O tratamento no Power Query considera situações como:

- Repetição de identificadores de R.A.s.
- Registros parcialmente preenchidos.
- Valores nulos.
- Erros provenientes das planilhas de origem.
- Inconsistências nos tipos de dados.
- Necessidade de padronização das informações.
- Diferentes níveis de detalhamento dos registros.
- Preparação dos motivos das não conformidades.

A etapa de transformação é necessária para garantir que os registros sejam disponibilizados em uma estrutura adequada à modelagem e ao desenvolvimento dos indicadores.

## 12. Contexto de filtragem

A utilização de dimensões compartilhadas permite que os filtros de produto e período sejam aplicados aos diferentes conjuntos de informações relacionados às R.A.s.

A dimensão `Códigos` permite contextualizar os registros conforme o produto selecionado.

A dimensão `Calendário` permite contextualizar os registros conforme o período selecionado.

Os relacionamentos unidirecionais permitem a propagação dos filtros das dimensões para as tabelas fato, reduzindo a necessidade de relacionamentos bidirecionais.

A estrutura favorece a construção de análises integradas sem estabelecer relacionamentos diretos entre `fatoRA` e `RA Motivos` no modelo dimensional.

## 13. Integridade e consistência da modelagem

A manutenção da integridade do modelo depende da consistência das chaves utilizadas nos relacionamentos.

Devem ser considerados:

- Unicidade das chaves nas dimensões.
- Compatibilidade dos tipos de dados.
- Correspondência dos códigos entre as tabelas.
- Correspondência das datas com a dimensão Calendário.
- Existência dos parâmetros associados aos registros de monitoramento.
- Tratamento de registros sem correspondência.
- Validação da granularidade das tabelas fato.
- Controle de duplicidades indevidas.
- Diferenciação entre quantidade de registros e quantidade de ocorrências distintas.
- Validação dos caminhos de propagação dos filtros.

Esses cuidados são especialmente relevantes porque inconsistências nos relacionamentos podem comprometer a interpretação dos indicadores de qualidade.

## 14. Benefícios da arquitetura

- Centralização dos cadastros dimensionais.
- Reutilização das dimensões existentes.
- Integração entre diferentes processos analíticos.
- Redução da redundância de informações.
- Separação entre registros gerais e detalhamento dos motivos.
- Aplicação de filtros compartilhados.
- Rastreabilidade das fontes de dados.
- Preservação dos registros históricos.
- Facilidade de manutenção.
- Possibilidade de expansão do modelo.
- Integração entre automação de dados e Business Intelligence.

## 15. Diferenciais técnicos

- Aplicação de conceitos de modelagem dimensional.
- Utilização de múltiplas tabelas fato.
- Estrutura de constelação de fatos.
- Utilização de dimensões compartilhadas.
- Desenvolvimento de chaves para associação de parâmetros.
- Integração de registros operacionais e especificações de qualidade.
- Integração dos registros de R.A.s ao modelo existente.
- Separação analítica entre registros e motivos.
- Tratamento de diferentes granularidades.
- Integração com processos automatizados de consolidação.
- Rastreabilidade das informações provenientes das planilhas mensais.
- Separação entre monitoramento operacional da automação e análise dos indicadores de qualidade.

## 16. Possíveis melhorias futuras

- Desenvolvimento de indicadores de integridade referencial.
- Monitoramento de códigos de produtos sem correspondência.
- Monitoramento de parâmetros não cadastrados.
- Identificação automatizada de motivos não classificados.
- Validação automatizada das chaves de relacionamento.
- Desenvolvimento de indicadores de qualidade das bases.
- Avaliação da criação de dimensões específicas para setores, turnos e motivos.
- Integração dos logs de atualização a uma estrutura de monitoramento analítico.
- Desenvolvimento de mecanismos complementares de auditoria dos dados.
- Aprimoramento da documentação do dicionário de dados.

## 17. Confidencialidade

A documentação apresenta os conceitos e a arquitetura técnica utilizados no desenvolvimento do projeto.

As bases originais, os códigos reais dos produtos, as especificações internas, os registros de não conformidades e as informações operacionais não serão disponibilizados publicamente sem autorização.

Eventuais representações demonstrativas deverão utilizar dados fictícios, preservando a lógica da modelagem sem comprometer a confidencialidade das informações corporativas.
