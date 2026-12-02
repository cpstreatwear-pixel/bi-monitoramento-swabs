# Power Query e Processos ETL

## 1. Visão geral

O Power Query é utilizado como camada de extração, tratamento, transformação e preparação dos dados do BI de Gestão da Qualidade Industrial.

O processo foi desenvolvido considerando a integração de diferentes fontes de informações operacionais, incluindo registros provenientes do SISAP, cadastros de produtos, parâmetros de qualidade e registros de R.A.s.

A estrutura de tratamento busca adequar as informações provenientes das bases operacionais às necessidades da modelagem dimensional e dos indicadores analíticos.

Com a incorporação dos registros de R.A.s, o processo ETL passou a contar também com uma etapa externa de consolidação automatizada, desenvolvida utilizando Google Apps Script e JavaScript.

## 2. Arquitetura do processo ETL

O processo foi organizado em diferentes camadas, considerando as responsabilidades de cada tecnologia utilizada.

| Camada | Tecnologia | Responsabilidade |
|---|---|---|
| Origem | SISAP | Disponibilização dos registros de monitoramento. |
| Armazenamento | Google Drive e Google Planilhas | Organização das bases complementares e dos registros operacionais. |
| Extração e consolidação | Google Apps Script | Consolidação automatizada dos registros de R.A.s. |
| Monitoramento | Google Apps Script | Registro das execuções da automação. |
| Transformação | Power Query | Higienização, padronização e estruturação dos dados. |
| Modelagem | Power BI | Integração das tabelas fato e dimensões. |
| Análise | DAX | Desenvolvimento dos indicadores analíticos. |
| Visualização | Power BI | Apresentação dos resultados. |

A separação das responsabilidades permite que cada ferramenta seja utilizada conforme sua finalidade dentro do fluxo de processamento.

## 3. Fontes de dados

### 3.1. SISAP

Fonte responsável pela disponibilização dos registros de monitoramento da qualidade industrial.

Os dados são preparados para permitir a associação dos resultados registrados aos produtos, parâmetros e limites de especificação aplicáveis.

### 3.2. Cadastro de produtos

Base complementar utilizada para identificação e contextualização dos produtos monitorados.

O tratamento busca garantir a compatibilidade dos códigos utilizados nos diferentes conjuntos de informações.

### 3.3. Cadastro de parâmetros

Base utilizada para disponibilização das especificações e dos limites estabelecidos para os parâmetros de qualidade.

A preparação dos dados considera a necessidade de associar corretamente os registros operacionais às respectivas referências de controle.

### 3.4. Registros de R.A.s

Os registros de R.A.s são provenientes de planilhas mensais armazenadas no Google Drive.

Essas planilhas são consolidadas automaticamente em uma base centralizada, denominada `DADOS_RA`, utilizando Google Apps Script.

A base consolidada é utilizada como fonte para a preparação das tabelas analíticas de R.A.s no Power Query.

## 4. Fluxo de processamento

```text
FONTES DE DADOS
│
├── SISAP
├── Cadastro de Produtos
├── Cadastro de Parâmetros
│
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

SISAP + CADASTROS + DADOS_RA
          │
          ▼
      POWER QUERY
          │
          ├── Higienização
          ├── Padronização
          ├── Tratamento de erros
          ├── Adequação dos tipos de dados
          ├── Preparação das chaves
          └── Estruturação das tabelas
          │
          ▼
    MODELO DIMENSIONAL
          │
          ▼
     MEDIDAS DAX
          │
          ▼
    DASHBOARD POWER BI
```

A arquitetura permite separar a consolidação dos arquivos de origem das transformações necessárias ao modelo analítico.

## 5. Tratamento dos registros do SISAP

Os registros provenientes do SISAP são preparados para utilização nas análises de monitoramento da qualidade.

O tratamento considera:

- Adequação dos tipos de dados.
- Padronização das informações.
- Preparação dos campos de identificação dos produtos.
- Estruturação dos registros de monitoramento.
- Preparação das informações temporais.
- Preparação das informações relacionadas aos parâmetros avaliados.
- Compatibilização dos dados com os cadastros complementares.
- Tratamento de inconsistências provenientes das fontes.

A finalidade dessa etapa é disponibilizar os registros em uma estrutura adequada para integração com os parâmetros de qualidade e desenvolvimento dos indicadores.

## 6. Tratamento dos cadastros complementares

### 6.1. Cadastro de produtos

A preparação do cadastro de produtos considera:

- Padronização dos códigos.
- Compatibilidade dos tipos de dados.
- Tratamento de inconsistências.
- Preparação das informações utilizadas na identificação dos produtos.
- Adequação da estrutura para utilização como dimensão compartilhada.

A consistência dos códigos é fundamental para permitir a integração entre os registros do SISAP, os parâmetros de qualidade e as R.A.s.

### 6.2. Cadastro de parâmetros

A preparação do cadastro de parâmetros considera a necessidade de associar os resultados de monitoramento às especificações aplicáveis.

O processo contempla a estruturação das informações utilizadas na identificação dos parâmetros e dos respectivos limites de controle.

A preparação dessa base é especialmente relevante porque um mesmo produto pode possuir diferentes parâmetros de qualidade.

Uma associação incorreta pode resultar na comparação de um resultado operacional com uma especificação inadequada.

## 7. Preparação das chaves de relacionamento

A etapa de transformação considera a necessidade de compatibilizar os campos utilizados nos relacionamentos do modelo dimensional.

Entre os principais identificadores utilizados estão:

| Identificador | Finalidade |
|---|---|
| Código do produto | Associação dos registros operacionais ao cadastro de produtos. |
| Data | Associação dos registros à dimensão Calendário. |
| Chave de parâmetro | Associação dos monitoramentos às especificações correspondentes. |
| Número da R.A. | Identificação dos registros de não conformidades. |
| Arquivo de origem | Rastreabilidade dos registros consolidados. |

A preparação das chaves considera a compatibilidade dos tipos de dados e a granularidade das informações.

A coluna `ARQUIVO_ORIGEM` é acrescentada pelo Google Apps Script durante a consolidação, não sendo originalmente gerada pelo Power Query.

## 8. Integração com a automação de R.A.s

A consolidação das planilhas mensais de R.A.s ocorre anteriormente à etapa de transformação no Power Query.

A automação desenvolvida em Google Apps Script é responsável por:

- Localizar os arquivos mensais.
- Identificar arquivos e atalhos compatíveis.
- Controlar a duplicidade de arquivos processados.
- Identificar a aba de origem.
- Validar a estrutura dos cabeçalhos.
- Identificar a última linha com data válida.
- Consolidar os registros.
- Identificar o arquivo de origem.
- Atualizar os registros por período.
- Preservar os registros dos demais meses.
- Registrar sucessos e falhas de processamento.

O Power Query recebe a base consolidada e realiza o tratamento complementar necessário para sua utilização no modelo analítico.

Essa arquitetura evita a necessidade de conectar individualmente cada planilha mensal ao Power BI.

## 9. Tratamento da base DADOS_RA

A base `DADOS_RA` apresenta características decorrentes da estrutura operacional utilizada para registro manual das não conformidades.

Entre as situações identificadas estão:

- Repetição dos números de R.A.s.
- Existência de múltiplos registros associados à mesma R.A.
- Linhas parcialmente preenchidas.
- Valores nulos.
- Erros de referência provenientes das planilhas.
- Inconsistências nos formatos de data e horário.
- Repetição de informações relacionadas aos produtos.
- Diferentes níveis de detalhamento das ocorrências.

Essas características são consideradas durante o tratamento no Power Query.

### 9.1. Tratamento de valores nulos

Os valores nulos e campos não preenchidos são tratados considerando a finalidade de cada informação.

A ausência de preenchimento não deve ser interpretada automaticamente como ausência de uma ocorrência ou como resultado conforme.

### 9.2. Tratamento de erros

O processo considera erros provenientes das planilhas de origem, incluindo referências inválidas e valores incompatíveis com os tipos de dados esperados.

O tratamento busca impedir que inconsistências das fontes comprometam o carregamento e a interpretação das informações.

### 9.3. Tratamento de registros incompletos

A estrutura original das planilhas pode apresentar linhas com preenchimento parcial, inclusive registros contendo apenas o identificador da R.A.

O tratamento considera essas características para evitar que linhas auxiliares ou incompletas sejam interpretadas indevidamente como novas ocorrências.

### 9.4. Tratamento de repetições

A repetição do número da R.A. não representa necessariamente uma duplicidade indevida.

Uma mesma R.A. pode possuir diferentes registros associados à não conformidade identificada.

Por esse motivo, o tratamento considera a granularidade das informações antes da aplicação de critérios de remoção de duplicidades.

### 9.5. Adequação dos tipos de dados

A preparação da base considera a compatibilidade dos campos utilizados nas análises e nos relacionamentos.

Entre os campos relevantes estão:

- Número da R.A.
- Data da R.A.
- Código do produto.
- Turno.
- Linha de produção.
- Horário.
- Descrição da não conformidade.
- Local da ocorrência.
- Setor de encaminhamento.

A adequação dos tipos de dados é necessária para permitir a correta associação às dimensões existentes.

## 10. Estruturação das tabelas analíticas

### 10.1. fatoRA

Tabela destinada à análise dos registros de R.A.s.

Sua preparação considera as informações gerais relacionadas às ocorrências formalizadas, incluindo os produtos, períodos, setores e descrições das não conformidades.

Após o tratamento, a tabela é integrada às dimensões `Códigos` e `Calendário`.

### 10.2. RA Motivos

Tabela destinada ao detalhamento analítico dos motivos associados às R.A.s.

A separação dos motivos em uma estrutura específica permite realizar análises direcionadas às características das não conformidades.

A tabela também é integrada às dimensões `Códigos` e `Calendário`.

### 10.3. Separação das granularidades

A utilização de estruturas analíticas distintas permite diferenciar:

- Registros gerais de R.A.s.
- Motivos associados às ocorrências.
- Quantidade de registros importados.
- Quantidade de R.A.s distintas.
- Quantidade de ocorrências por motivo.

Essas informações possuem finalidades analíticas diferentes e não devem ser interpretadas como indicadores equivalentes.

## 11. Rastreabilidade dos registros

Durante a consolidação automatizada, o Google Apps Script acrescenta a coluna `ARQUIVO_ORIGEM`.

Essa informação identifica a planilha mensal da qual cada registro foi extraído.

A rastreabilidade permite:

- Identificar a origem das informações.
- Investigar inconsistências.
- Conferir registros específicos.
- Identificar o período de origem.
- Apoiar a manutenção das bases.
- Auxiliar na identificação de falhas de preenchimento.
- Viabilizar a atualização seletiva dos registros.

A preservação dessa informação na base consolidada contribui para a investigação de divergências entre os dados operacionais e os resultados apresentados no BI.

## 12. Atualização das bases de dados

### 12.1. Atualização da base consolidada

A atualização dos registros de R.A.s é realizada por uma rotina desenvolvida em Google Apps Script.

A rotina identifica o mês vigente e substitui os registros correspondentes ao arquivo mensal processado, preservando os demais períodos.

Durante os primeiros cinco dias de cada mês, a automação considera também os registros do mês anterior.

Essa lógica contempla a possibilidade de lançamentos realizados após o encerramento do período.

Também foi desenvolvida uma rotina para atualização manual de meses específicos.

### 12.2. Atualização do modelo analítico

Após a disponibilização dos registros na base consolidada, o Power Query realiza as transformações configuradas durante a atualização do modelo semântico.

A atualização da base de origem e a atualização do modelo semântico constituem processos distintos.

O sucesso da consolidação realizada pelo Google Apps Script não garante, isoladamente, que a atualização do Power BI tenha sido concluída.

### 12.3. Dependência entre as etapas

A disponibilidade das informações atualizadas no dashboard depende do funcionamento das diferentes etapas do pipeline.

```text
Atualização das planilhas mensais
              │
              ▼
Execução do Google Apps Script
              │
              ▼
Atualização da base DADOS_RA
              │
              ▼
Atualização do modelo semântico
              │
              ▼
Execução das transformações Power Query
              │
              ▼
Disponibilização dos dados no Power BI
```

A organização das rotinas de atualização deve considerar essa dependência para reduzir o risco de disponibilização de informações desatualizadas.

## 13. Monitoramento das atualizações

A automação possui uma estrutura de registro das execuções armazenada na aba `LOG_ATUALIZACAO`.

| Campo | Finalidade |
|---|---|
| DATA_HORA | Identificação temporal da execução. |
| MES | Identificação do mês processado. |
| ANO | Identificação do ano processado. |
| STATUS | Registro de sucesso ou erro. |
| REGISTROS_IMPORTADOS | Quantidade de linhas importadas. |
| TEMPO_SEGUNDOS | Duração do processamento. |
| MENSAGEM | Detalhamento do resultado da execução. |

O log permite acompanhar a execução da consolidação automatizada e investigar possíveis falhas.

Essa estrutura é independente das transformações realizadas pelo Power Query e do histórico de atualização do Power BI Service.

## 14. Controle da qualidade dos dados

O tratamento das informações considera os riscos associados à utilização de bases operacionais originalmente estruturadas para preenchimento manual.

Entre os principais pontos de atenção estão:

| Risco | Impacto potencial |
|---|---|
| Código de produto incorreto | Associação inadequada dos registros ao cadastro de produtos. |
| Parâmetro incorreto | Comparação com limites de especificação inadequados. |
| Valores nulos | Ausência de informações necessárias à análise. |
| Erros de referência | Falhas no processamento ou carregamento dos dados. |
| Duplicidades indevidas | Superestimação dos indicadores. |
| Remoção inadequada de repetições | Perda de registros válidos. |
| Datas inconsistentes | Comprometimento das análises temporais. |
| Registros incompletos | Interpretação inadequada das ocorrências. |
| Alterações nos cabeçalhos | Incompatibilidade estrutural entre as fontes. |
| Falhas de atualização | Disponibilização de informações desatualizadas. |
| Chaves sem correspondência | Registros sem contextualização dimensional. |

A combinação entre as validações realizadas pelo Google Apps Script e o tratamento desenvolvido no Power Query contribui para reduzir esses riscos.

## 15. Separação de responsabilidades

A arquitetura foi desenvolvida considerando a utilização de ferramentas complementares.

### 15.1. Google Apps Script

Responsável principalmente pela:

- Extração dos arquivos mensais.
- Consolidação histórica.
- Atualização seletiva por período.
- Validação estrutural dos arquivos.
- Preservação dos demais
