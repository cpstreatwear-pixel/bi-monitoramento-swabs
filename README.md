# BI — Gestão da Qualidade Industrial

## 1. Sobre o projeto

Projeto de Business Intelligence desenvolvido para o monitoramento, acompanhamento e análise dos indicadores de qualidade em ambiente industrial.

A solução integra registros de monitoramento da qualidade, especificações de produtos, parâmetros de controle e registros de não conformidades formalizados por meio de R.A.s.

O projeto contempla desde a extração, consolidação e transformação dos dados até a modelagem dimensional, desenvolvimento de indicadores, automação de processos e construção de dashboards interativos.

A arquitetura foi desenvolvida considerando a necessidade de integrar diferentes fontes de dados, reduzir atividades manuais e ampliar a rastreabilidade das informações utilizadas nas análises de qualidade.

## 2. Objetivos

- Centralizar informações relacionadas à qualidade industrial.
- Monitorar o atendimento às especificações dos produtos.
- Identificar ocorrências acima dos limites estabelecidos.
- Relacionar resultados de monitoramento aos respectivos parâmetros de qualidade.
- Acompanhar os registros de R.A.s.
- Identificar os principais motivos de não conformidades.
- Possibilitar análises por produto, período, turno e parâmetro.
- Automatizar a consolidação das bases de registros de R.A.s.
- Monitorar a execução das atualizações automatizadas.
- Reduzir a dependência de consolidações manuais.
- Ampliar a confiabilidade e a rastreabilidade dos dados.
- Fornecer suporte à tomada de decisão.

## 3. Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Power BI Desktop | Desenvolvimento do modelo analítico e dos dashboards. |
| Power BI Service | Disponibilização e atualização dos relatórios. |
| Power BI Dataflows | Integração dos dados provenientes do SISAP. |
| Power Query | Extração, tratamento e transformação dos dados. |
| Linguagem M | Desenvolvimento das transformações no Power Query. |
| DAX | Desenvolvimento de medidas e indicadores analíticos. |
| Google Planilhas | Armazenamento das bases complementares e consolidadas. |
| Google Drive | Organização e armazenamento dos arquivos mensais. |
| Google Apps Script | Desenvolvimento da automação de consolidação e atualização. |
| JavaScript | Desenvolvimento das rotinas de processamento, validação e monitoramento. |
| GitHub | Documentação técnica do projeto. |

## 4. Fontes de dados

O projeto utiliza diferentes fontes de informações relacionadas aos processos de monitoramento da qualidade.

### 4.1. SISAP

Fonte utilizada para obtenção dos registros de monitoramento da qualidade industrial.

Os dados permitem acompanhar os parâmetros avaliados, os resultados registrados e as informações associadas aos produtos monitorados.

### 4.2. Cadastro de produtos

Base complementar utilizada para identificação dos produtos por meio de seus respectivos códigos e características.

### 4.3. Cadastro de parâmetros

Base utilizada para associação dos parâmetros de qualidade às respectivas especificações e limites estabelecidos.

### 4.4. Registros de R.A.s

Planilhas mensais utilizadas para registro das não conformidades identificadas durante os processos industriais.

As informações são consolidadas automaticamente por meio de uma rotina desenvolvida no Google Apps Script.

## 5. Arquitetura da solução

O projeto foi estruturado em camadas de processamento, transformação, modelagem e visualização.

```text
FONTES DE DADOS
│
├── SISAP / Dataflow
├── Cadastro de Produtos
├── Cadastro de Parâmetros
└── Planilhas Mensais de R.A.s
         │
         ▼
    Google Apps Script
         │
         ├── DADOS_RA
         └── LOG_ATUALIZACAO
                  │
                  ▼
         Monitoramento da Automação

SISAP + Cadastros + DADOS_RA
         │
         ▼
     Power Query
         │
         ▼
  Modelagem Dimensional
         │
         ▼
   Medidas e Indicadores DAX
         │
         ▼
    Dashboard Power BI
```

A separação das etapas permite atribuir responsabilidades específicas às ferramentas utilizadas, facilitando a manutenção e a evolução da solução.

## 6. Modelagem de dados

A modelagem foi desenvolvida utilizando conceitos de modelagem dimensional, com tabelas fato e dimensões compartilhadas.

### 6.1. Principais tabelas

| Tabela | Finalidade |
|---|---|
| fatoSISAPqualidade | Registros dos monitoramentos de qualidade. |
| fatoRA | Registros relacionados às R.A.s. |
| RA Motivos | Detalhamento analítico dos motivos das R.A.s. |
| Códigos | Cadastro e identificação dos produtos. |
| Calendário | Dimensão temporal. |
| Cadastro Parametros | Informações relacionadas aos parâmetros e especificações de qualidade. |

### 6.2. Integração dos registros de R.A.s

As tabelas `fatoRA` e `RA Motivos` foram integradas às dimensões de produtos e calendário existentes.

Os relacionamentos utilizam:

- Cardinalidade muitos para um.
- Direção de filtragem unidirecional.
- Relacionamentos ativos.
- Dimensões compartilhadas.

Essa estrutura permite a utilização de filtros comuns entre diferentes conjuntos de informações, possibilitando análises integradas de qualidade e não conformidades.

A incorporação de múltiplas tabelas fato amplia a arquitetura dimensional para uma estrutura de constelação de fatos.

## 7. Tratamento e transformação dos dados

O Power Query é utilizado como camada de preparação dos dados para o modelo analítico.

As etapas de tratamento contemplam:

- Conexão com diferentes fontes de dados.
- Padronização dos registros.
- Adequação dos tipos de dados.
- Tratamento de valores nulos.
- Tratamento de erros provenientes das fontes.
- Tratamento de registros incompletos.
- Tratamento das repetições conforme a granularidade das informações.
- Estruturação das tabelas analíticas.
- Preparação dos registros de R.A.s.
- Preparação dos dados relacionados aos motivos das não conformidades.
- Integração das informações ao modelo dimensional.

O tratamento considera as particularidades das bases operacionais, que originalmente são estruturadas para preenchimento e consulta manual.

## 8. Automação da consolidação de R.A.s

Foi desenvolvida uma solução utilizando Google Apps Script e JavaScript para automatizar a consolidação dos registros de R.A.s armazenados em planilhas mensais no Google Drive.

A automação permite centralizar os registros em uma única base, reduzindo a necessidade de consolidações manuais e facilitando a integração com o Power BI.

### 8.1. Consolidação histórica

A rotina de consolidação realiza:

- Identificação dos arquivos disponíveis na pasta de origem.
- Reconhecimento de atalhos do Google Drive.
- Identificação dos arquivos compatíveis com Google Planilhas.
- Controle de duplicidade de arquivos processados.
- Identificação da aba de origem.
- Identificação da última linha válida.
- Padronização dos cabeçalhos.
- Validação da compatibilidade estrutural.
- Consolidação dos registros.
- Identificação do arquivo de origem.

Os dados são armazenados na aba `DADOS_RA`.

### 8.2. Atualização automatizada por período

A rotina de atualização foi desenvolvida para processar os registros do mês vigente, preservando os dados históricos dos demais períodos.

O processo contempla:

- Identificação automática do mês e ano vigentes.
- Localização do arquivo mensal correspondente.
- Validação da estrutura da planilha.
- Importação dos registros atualizados.
- Substituição dos registros referentes ao período processado.
- Preservação dos registros dos demais meses.
- Atualização manual de períodos específicos, quando necessário.

A atualização ocorre por substituição dos registros do período, evitando a necessidade de realizar uma nova extração de todos os arquivos históricos a cada execução.

### 8.3. Controle de transição mensal

Durante os primeiros cinco dias de cada mês, a rotina considera também os registros do mês anterior.

Essa estratégia permite incorporar possíveis lançamentos ou alterações realizados após o encerramento do período.

A lógica contempla também a transição entre dezembro e janeiro, considerando a alteração do ano de referência.

### 8.4. Validação e controle de execução

Foram implementados mecanismos de controle destinados a reduzir riscos durante o processamento.

Entre eles:

- Validação da existência dos arquivos.
- Identificação de arquivos duplicados.
- Validação da existência da aba de origem.
- Validação dos cabeçalhos.
- Identificação de registros com datas válidas.
- Normalização textual.
- Controle de execuções simultâneas utilizando `LockService`.
- Tratamento de exceções.
- Preservação da base existente diante de inconsistências identificadas antes da escrita dos dados.

## 9. Monitoramento das atualizações

Foi desenvolvido um mecanismo de registro das execuções da rotina de atualização dos dados de R.A.s.

As informações são armazenadas na aba `LOG_ATUALIZACAO`, permitindo acompanhar o comportamento da automação e identificar possíveis falhas.

### 9.1. Estrutura do log

| Campo | Descrição |
|---|---|
| DATA_HORA | Data e horário do registro da execução. |
| MES | Mês de referência processado. |
| ANO | Ano de referência processado. |
| STATUS | Resultado da execução: sucesso ou erro. |
| REGISTROS_IMPORTADOS | Quantidade de linhas importadas. |
| TEMPO_SEGUNDOS | Tempo de processamento da atualização. |
| MENSAGEM | Descrição do resultado ou da falha identificada. |

### 9.2. Finalidade do monitoramento

- Acompanhamento das execuções automatizadas.
- Identificação de falhas de processamento.
- Monitoramento do volume de registros importados.
- Acompanhamento do tempo de execução.
- Identificação dos períodos processados.
- Apoio à investigação de inconsistências.
- Manutenção do histórico das atualizações.

O mecanismo representa uma camada de observabilidade do pipeline de consolidação dos registros de R.A.s.

O log monitora a atualização da base consolidada, não sendo equivalente ao histórico de atualização do Power BI Service.

## 10. Indicadores e análises

### 10.1. Monitoramento da qualidade

- Resultados dos monitoramentos realizados.
- Acompanhamento dos parâmetros de qualidade.
- Comparação dos resultados com os limites estabelecidos.
- Identificação de ocorrências acima dos limites de especificação.
- Análise por código e características do produto.
- Análise por período e turno.

### 10.2. Gestão de R.A.s

A integração dos registros de R.A.s ao modelo permite desenvolver análises relacionadas a:

- Registros de não conformidades.
- Motivos das ocorrências.
- Produtos associados às não conformidades.
- Distribuição temporal dos registros.
- Identificação de recorrências.
- Comparação entre produtos e períodos.

A utilização das dimensões compartilhadas permite contextualizar essas informações em conjunto com os demais dados de qualidade.

## 11. Diferenciais técnicos

- Integração de diferentes fontes de dados.
- Parametrização dos limites de qualidade por produto e especificação.
- Desenvolvimento de indicadores utilizando DAX.
- Tratamento de bases operacionais utilizando Power Query.
- Modelagem dimensional com múltiplas tabelas fato.
- Compartilhamento de dimensões entre diferentes processos analíticos.
- Desenvolvimento de automações utilizando JavaScript.
- Integração entre Google Drive, Google Planilhas e Power BI.
- Consolidação automatizada de arquivos mensais.
- Atualização seletiva por período.
- Preservação dos registros históricos.
- Controle de transição mensal e anual.
- Validação estrutural das fontes de dados.
- Controle de concorrência das execuções.
- Tratamento de exceções.
- Rastreabilidade dos arquivos de origem.
- Desenvolvimento de logs de atualização.
- Monitoramento operacional do pipeline de dados.
- Separação das responsabilidades entre extração, consolidação, transformação e análise.

## 12. Estrutura do repositório

```text
bi-qualidade/
│
├── README.md
│
├── documentacao/
│   ├── modelagem.md
│   ├── power-query.md
│   ├── medidas-dax.md
│   ├── regras-de-negocio.md
│   ├── design-e-visualizacao.md
│   └── automacao-e-monitoramento.md
│
├── scripts/
│   └── consolidacao-ra.gs
│
├── dashboard/
│
└── imagens/
```

A documentação técnica apresenta os conceitos, processos, regras e tecnologias aplicados durante o desenvolvimento da solução.

## 13. Possíveis melhorias futuras

- Ampliação dos indicadores de reincidência de não conformidades.
- Desenvolvimento de análises de tendência temporal.
- Monitoramento integrado das atualizações do Power BI Service.
- Implementação de notificações automáticas em caso de falhas.
- Desenvolvimento de indicadores de qualidade das bases de dados.
- Monitoramento de registros incompletos.
- Implementação de mecanismos complementares de backup e recuperação.
- Desenvolvimento de indicadores de desempenho das rotinas automatizadas.
- Aprimoramento da integração entre os registros de qualidade e as R.A.s.

## 14. Competências aplicadas

- Business Intelligence.
- Análise de dados.
- Engenharia de dados.
- Modelagem dimensional.
- Processos ETL.
- Power Query.
- Linguagem M.
- DAX.
- JavaScript.
- Google Apps Script.
- Automação de processos.
- Qualidade de dados.
- Validação de estruturas de dados.
- Tratamento de exceções.
- Monitoramento de pipelines.
- Rastreabilidade de informações.
- Desenvolvimento de dashboards.
- Documentação técnica.
- Gestão da qualidade industrial.

## 15. Confidencialidade

O projeto foi desenvolvido em contexto industrial real.

Por questões de segurança e confidencialidade, as bases originais, informações operacionais, identificadores de arquivos, credenciais, registros de qualidade e demais informações corporativas não serão disponibilizados publicamente sem autorização.

Os códigos disponibilizados no repositório deverão ser anonimizados, preservando a lógica técnica desenvolvida sem expor informações internas da organização.

Este repositório possui finalidade demonstrativa e profissional, apresentando as competências e soluções técnicas aplicadas durante o desenvolvimento do projeto.

## 16. Autoria

**Anne Caroline Marquez Bragante**

Desenvolvimento de soluções de Business Intelligence, automação de processos, análise de dados e gestão da qualidade industrial.
