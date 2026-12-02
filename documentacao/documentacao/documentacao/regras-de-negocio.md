# Regras de Negócio

## 1. Visão geral

As regras de negócio do BI de Gestão da Qualidade Industrial foram estabelecidas considerando as particularidades dos processos de monitoramento da qualidade, as especificações dos produtos, os registros operacionais e as não conformidades formalizadas por meio de R.A.s.

A definição dessas regras busca garantir que os indicadores sejam interpretados corretamente, respeitando os critérios de avaliação, as características dos produtos e a granularidade das informações.

A incorporação dos registros de R.A.s e das rotinas automatizadas de atualização ampliou a necessidade de estabelecer critérios relacionados à integridade, rastreabilidade e disponibilidade dos dados.

## 2. Identificação dos produtos

O código do produto constitui um dos principais identificadores utilizados na integração das informações.

A identificação dos produtos deve considerar:

- Código do produto registrado na origem.
- Correspondência com o cadastro de produtos.
- Compatibilidade dos tipos de dados.
- Consistência dos identificadores entre as diferentes fontes.
- Existência de parâmetros de qualidade associados ao produto, quando aplicável.

A descrição do produto possui finalidade complementar e não deve substituir o código como identificador principal nos relacionamentos estabelecidos.

Registros sem correspondência no cadastro devem ser considerados situações de inconsistência cadastral.

## 3. Parâmetros de qualidade

Um mesmo produto pode possuir diferentes parâmetros de qualidade, conforme as características avaliadas durante os monitoramentos.

Os resultados devem ser interpretados considerando as especificações aplicáveis ao respectivo parâmetro.

A associação dos registros aos parâmetros deve respeitar as chaves estabelecidas na modelagem.

A utilização exclusiva do código do produto pode ser insuficiente quando existem diferentes especificações associadas ao mesmo produto.

Uma associação inadequada pode comprometer a classificação dos resultados e a confiabilidade dos indicadores.

## 4. Limites de especificação

Os limites utilizados nas análises devem corresponder às especificações aplicáveis ao produto e ao parâmetro avaliado.

A avaliação dos resultados deve considerar:

- Identificação do produto.
- Identificação do parâmetro.
- Resultado registrado.
- Limite de especificação aplicável.
- Unidade de medida, quando aplicável.
- Critérios de avaliação estabelecidos para o monitoramento.

A existência de diferentes parâmetros exige que os resultados sejam comparados com suas respectivas referências.

Resultados associados a parâmetros inexistentes ou incorretos não devem ser automaticamente classificados como conformes.

## 5. Identificação de resultados acima do limite

O BI contempla indicadores destinados à identificação de resultados acima dos limites estabelecidos.

A lógica analítica considera a comparação entre o resultado registrado e o limite aplicável ao monitoramento.

A interpretação desses indicadores deve respeitar:

- A especificação correspondente.
- A compatibilidade das unidades de medida.
- A validade do resultado registrado.
- A existência de um limite de referência.
- A granularidade dos registros analisados.

A identificação de resultados acima do limite não deve ser interpretada automaticamente como quantidade total de não conformidades formalizadas por meio de R.A.s.

São processos analíticos distintos, ainda que relacionados à gestão da qualidade.

## 6. Registros de monitoramento do SISAP

Os registros provenientes do SISAP representam informações relacionadas aos monitoramentos realizados nos processos industriais.

A interpretação dos dados deve considerar as características do monitoramento e os respectivos parâmetros de qualidade.

Os indicadores podem ser contextualizados conforme as informações disponíveis, incluindo:

- Produto.
- Período.
- Turno.
- Linha de produção.
- Parâmetro avaliado.
- Resultado registrado.
- Limite de especificação.

A quantidade de registros de monitoramento não representa necessariamente a quantidade de produtos, lotes ou não conformidades distintas.

## 7. Registros de R.A.s

As R.A.s representam registros operacionais utilizados para formalização de ocorrências de não conformidade.

As informações são provenientes de planilhas mensais e disponibilizadas ao modelo analítico por meio de uma base consolidada.

Os registros podem conter informações relacionadas a:

- Número da R.A.
- Data da ocorrência.
- Local da não conformidade.
- Setor de encaminhamento.
- Turno.
- Linha de produção.
- Código do produto.
- Descrição do produto.
- Horário.
- Descrição da não conformidade.
- Motivos associados à ocorrência.

A interpretação das informações deve respeitar o contexto e o nível de detalhamento dos registros de origem.

## 8. Granularidade das R.A.s

Uma mesma R.A. pode estar associada a múltiplas linhas na base de dados.

A repetição do número da R.A. não representa necessariamente uma duplicidade indevida.

A análise deve diferenciar:

| Informação | Interpretação |
|---|---|
| Quantidade de linhas | Volume de registros existentes na tabela. |
| Quantidade de R.A.s distintas | Quantidade de ocorrências identificadas por uma chave válida de R.A. |
| Quantidade de motivos | Volume de registros associados aos motivos das ocorrências. |
| Quantidade de produtos distintos | Volume de produtos diferentes associados aos registros. |
| Registros importados | Quantidade de linhas processadas pela automação. |

A definição da chave utilizada para contagem de R.A.s distintas deve considerar a possibilidade de repetição da numeração entre diferentes períodos.

Caso a numeração não seja globalmente única, deverá ser utilizada uma chave complementar adequada.

A remoção de duplicidades deve considerar a granularidade dos registros, evitando a exclusão de informações operacionais válidas.

## 9. Motivos das não conformidades

A tabela `RA Motivos` foi incorporada ao modelo para permitir análises específicas relacionadas aos motivos das não conformidades.

A separação entre os registros gerais de R.A.s e seus motivos permite trabalhar com diferentes níveis de detalhamento.

As análises podem contemplar:

- Distribuição das ocorrências por motivo.
- Frequência dos motivos registrados.
- Comparação entre produtos.
- Distribuição temporal.
- Identificação de possíveis recorrências.
- Identificação dos motivos mais representativos.

A quantidade de motivos não deve ser interpretada automaticamente como quantidade de R.A.s distintas.

A classificação dos motivos deve respeitar os critérios utilizados na preparação dos dados e as informações registradas na origem.

## 10. Integração entre monitoramentos e R.A.s

Os registros provenientes do SISAP e os registros de R.A.s representam diferentes processos de acompanhamento da qualidade.

Embora possam ser analisados em um mesmo contexto, não possuem necessariamente correspondência direta entre suas ocorrências.

A integração analítica utiliza dimensões compartilhadas, permitindo contextualizar as informações conforme os produtos e períodos selecionados, de acordo com os relacionamentos existentes.

A utilização dessas dimensões permite:

- Comparação dos indicadores de qualidade por produto.
- Contextualização das ocorrências registradas.
- Identificação de possíveis padrões.
- Análise da distribuição das não conformidades.
- Acompanhamento dos indicadores em diferentes períodos.

A existência de resultados acima do limite e de R.A.s associadas ao mesmo produto não comprova, isoladamente, uma relação causal entre os registros.

Uma associação direta entre ocorrências exige identificadores e critérios de correspondência adequados.

## 11. Contexto temporal

As análises temporais devem considerar as datas registradas nas respectivas fontes de dados.

A dimensão `Calendário` permite contextualizar os registros de R.A.s conforme os períodos selecionados.

A interpretação temporal deve diferenciar:

- Data do monitoramento.
- Data registrada na R.A.
- Horário da ocorrência.
- Mês de referência do arquivo de origem.
- Data e horário da atualização automatizada.
- Data e horário da atualização do modelo semântico.

Essas informações representam eventos distintos e não devem ser utilizadas como referências temporais equivalentes.

A data de atualização da base não representa necessariamente a data de realização do monitoramento ou da ocorrência da não conformidade.

## 12. Registros incompletos

As bases operacionais podem apresentar registros parcialmente preenchidos em decorrência da estrutura utilizada para lançamento manual das informações.

Entre as situações possíveis estão:

- Número da R.A. sem preenchimento dos demais campos.
- Ausência de código do produto.
- Ausência de data.
- Ausência de descrição da não conformidade.
- Ausência de informações relacionadas ao turno ou setor.
- Campos auxiliares sem preenchimento.
- Erros provenientes de fórmulas das planilhas.

Essas situações são consideradas durante o tratamento realizado no Power Query.

A ausência de preenchimento não deve ser interpretada automaticamente como ausência de ocorrência, conformidade ou resultado igual a zero.

## 13. Tratamento de erros e valores nulos

Os erros e valores nulos devem ser tratados conforme a finalidade de cada campo.

A substituição indiscriminada de valores ausentes pode comprometer a interpretação dos indicadores.

Devem ser considerados:

- Erros de referência das planilhas.
- Valores incompatíveis com os tipos de dados esperados.
- Datas inválidas.
- Horários inconsistentes.
- Códigos de produtos sem correspondência.
- Resultados não preenchidos.
- Parâmetros sem especificação correspondente.

A etapa de tratamento deve buscar preservar as informações válidas e evitar que inconsistências sejam interpretadas como resultados operacionais.

## 14. Integridade referencial

A integração das tabelas fato às dimensões depende da consistência dos campos utilizados nos relacionamentos.

Devem ser considerados:

- Unicidade das chaves nas dimensões.
- Compatibilidade dos tipos de dados.
- Correspondência dos códigos dos produtos.
- Correspondência das datas com a dimensão Calendário.
- Existência das especificações associadas aos monitoramentos.
- Tratamento dos registros sem correspondência.
- Consistência das chaves utilizadas na associação dos parâmetros.

Registros sem correspondência dimensional podem comprometer a distribuição dos indicadores e devem ser considerados durante a validação do modelo.

## 15. Consolidação histórica dos registros de R.A.s

A consolidação histórica é realizada utilizando Google Apps Script.

A rotina considera os arquivos disponíveis na pasta de origem e realiza a centralização dos registros na aba `DADOS_RA`.

O processamento respeita os seguintes critérios:

- Utilização de arquivos compatíveis com Google Planilhas.
- Identificação dos documentos associados aos atalhos.
- Controle de duplicidade dos arquivos processados.
- Exclusão da própria planilha de destino.
- Identificação da aba de origem.
- Identificação dos cabeçalhos na linha 5.
- Identificação da última linha contendo uma data válida.
- Validação da compatibilidade estrutural.
- Desconsideração de linhas totalmente vazias.
- Identificação do arquivo de origem.

A consolidação histórica substitui o conteúdo existente da base consolidada.

Sua utilização deve ser reservada à consolidação inicial ou às situações em que seja necessário reconstruir integralmente a base.

## 16. Atualização seletiva dos registros

A atualização automatizada utiliza uma estratégia de substituição dos registros por período de origem.

Em condições normais, a rotina realiza uma nova extração do arquivo correspondente ao mês vigente.

Os registros anteriormente importados desse período são substituídos pelos registros atualizados.

Os registros dos demais períodos são preservados.

A estratégia permite incorporar:

- Novos lançamentos.
- Correções de registros existentes.
- Complementação das informações.
- Alterações realizadas na origem.
- Exclusões realizadas na planilha mensal.

A substituição depende da correta identificação do período por meio da nomenclatura dos arquivos de origem.

A atualização seletiva não corresponde à atualização incremental nativa do Power BI, uma vez que a base consolidada é reconstruída e reescrita durante o processamento.

## 17. Janela de transição mensal

Durante os primeiros cinco dias de cada mês, a automação considera também o mês anterior.

Essa regra permite incorporar possíveis lançamentos e alterações realizados após o encerramento mensal.

| Período de execução | Regra aplicada |
|---|---|
| Dias 1 a 5 | Atualização do mês anterior e do mês vigente. |
| A partir do dia 6 | Atualização somente do mês vigente. |

Durante a transição entre dezembro e janeiro, a rotina considera corretamente a alteração do ano de referência.

Alterações realizadas em períodos anteriores após o encerramento da janela de transição exigem reprocessamento específico.

## 18. Reprocessamento de períodos históricos

A automação possui uma função destinada à atualização manual de períodos específicos.

Essa funcionalidade pode ser utilizada em situações como:

- Correções retroativas.
- Inclusão de registros históricos.
- Complementação de informações.
- Correção de inconsistências identificadas.
- Recuperação de períodos cuja atualização apresentou falha.

O mês e o ano devem ser informados na configuração da função correspondente.

O reprocessamento utiliza os mesmos critérios de validação e monitoramento aplicados à atualização mensal.

## 19. Nomenclatura dos arquivos

A localização dos arquivos mensais depende de uma estrutura padronizada de nomenclatura.

O padrão utilizado pela rotina de atualização é:

```text
MES QUALIDADE ANO
```

A identificação considera:

- Nome do mês.
- Ano de referência.
- Normalização de acentos.
- Padronização de letras maiúsculas e minúsculas.
- Remoção de espaços excedentes.
- Tratamento de prefixos numéricos.

Exemplo demonstrativo:

```text
01. JANEIRO QUALIDADE 2026
```

A existência de mais de um arquivo distinto correspondente ao mesmo período impede a atualização daquele período.

Alterações na nomenclatura devem considerar a dependência existente entre a localização dos arquivos e a identificação dos registros históricos.

## 20. Validação estrutural das fontes

Os arquivos utilizados na consolidação devem possuir estruturas compatíveis.

A rotina considera:

- Existência da aba esperada.
- Posicionamento dos cabeçalhos.
- Ordem das colunas.
- Identificação dos campos.
- Compatibilidade dos cabeçalhos.
- Existência de registros.
- Existência de pelo menos uma data válida para delimitação dos registros.

A atualização mensal utiliza o intervalo de colunas B:T.

A consolidação histórica utiliza a última coluna identificada na planilha de origem.

Alterações na estrutura dos arquivos devem ser avaliadas antes da atualização, considerando a necessidade de compatibilidade entre as duas rotinas.

A identificação de cabeçalhos incompatíveis interrompe o processamento antes da substituição dos registros.

## 21. Preservação histórica

A atualização seletiva deve preservar os registros dos períodos não selecionados para processamento.

A identificação dos registros históricos utiliza a coluna `ARQUIVO_ORIGEM`.

Essa regra depende da consistência dos nomes dos arquivos e da correta identificação dos períodos.

A preservação histórica não representa um mecanismo de backup.

Alterações indevidas, falhas durante a escrita ou inconsistências na identificação dos arquivos podem exigir procedimentos complementares de recuperação.

## 22. Rastreabilidade dos registros

A coluna `ARQUIVO_ORIGEM` é acrescentada durante a consolidação automatizada.

Sua finalidade é identificar a planilha da qual cada registro foi extraído.

A rastreabilidade permite:

- Identificar a origem das informações.
- Conferir registros específicos.
- Investigar divergências.
- Identificar períodos que necessitam de reprocessamento.
- Apoiar a manutenção da base consolidada.
- Auxiliar na identificação de inconsistências.

A identificação do arquivo de origem deve ser preservada na base consolidada.

Alterações na nomenclatura dos documentos devem ser avaliadas considerando seu impacto na rastreabilidade e na substituição dos registros.

## 23. Controle de concorrência

As rotinas de atualização mensal e de períodos específicos utilizam um mecanismo de controle de concorrência implementado por meio do `LockService`.

Quando uma execução já está em andamento e o bloqueio não pode ser obtido, a nova tentativa é encerrada.

Essa regra busca reduzir o risco de alterações simultâneas na base consolidada.

A consolidação histórica possui uma estrutura independente e não utiliza o mesmo mecanismo de bloqueio.

Por esse motivo, deve-se evitar a execução simultânea da consolidação histórica e das rotinas de atualização seletiva.

## 24. Monitoramento das atualizações

As execuções da rotina de atualização são registradas na aba `LOG_ATUALIZACAO`.

O monitoramento considera:

- Data e horário do registro.
- Mês processado.
- Ano de referência.
- Status da execução.
- Quantidade de linhas importadas.
- Tempo de processamento.
- Mensagem associada ao resultado.

Os registros são acrescentados ao histórico de monitoramento, permitindo acompanhar as atualizações realizadas.

## 25. Interpretação dos status da automação

A rotina utiliza duas classificações principais.

| Status | Interpretação |
|---|---|
| SUCESSO | Processamento do período concluído conforme a rotina implementada. |
| ERRO | Falha identificada durante o processamento do período. |

O status `SUCESSO` representa a conclusão do processamento da base de origem.

Esse status não comprova:

- Ausência de inconsistências nos dados operacionais.
- Preenchimento integral dos registros.
- Correta classificação de todas as não conformidades.
- Atualização bem-sucedida do Power BI Service.
- Disponibilidade imediata dos dados no dashboard.

O status `ERRO` indica a necessidade de investigação da mensagem registrada.

O valor zero no campo de registros importados em situações de erro não comprova que nenhuma alteração parcial tenha ocorrido.

Tentativas encerradas por indisponibilidade do bloqueio são registradas no console, mas não possuem registro estruturado na aba de monitoramento na implementação atual.

## 26. Interpretação do volume de registros importados

A quantidade registrada no campo `REGISTROS_IMPORTADOS` corresponde ao volume de linhas importadas durante o processamento do período.

Esse indicador possui finalidade operacional.

Não deve ser interpretado como:

- Quantidade de R.A.s distintas.
- Quantidade de novas não conformidades.
- Quantidade de novos registros desde a atualização anterior.
- Quantidade de produtos não conformes.
- Quantidade de motivos distintos.

Como a rotina substitui os registros do período, uma mesma linha pode ser contabilizada em diferentes execuções.

A soma dos registros importados em diferentes atualizações representa volume acumulado de processamento, e não quantidade acumulada de ocorrências.

## 27. Disponibilidade e atualização das informações

A disponibilização das informações atualizadas no Power BI depende do funcionamento das diferentes etapas do pipeline.

```text
Planilhas de origem
        │
        ▼
Google Apps Script
        │
        ▼
Base consolidada
        │
        ▼
Power Query
        │
        ▼
Modelo semântico
        │
        ▼
Dashboard
```

A atualização da base consolidada e a atualização do modelo semântico são processos independentes.

Uma falha em qualquer uma dessas etapas pode resultar na disponibilização de informações desatualizadas.

O monitoramento deve considerar a origem dos dados, as permissões de acesso, a execução das transformações e a atualização do modelo.

## 28. Interpretação dos indicadores

Os indicadores devem ser interpretados conforme o contexto de filtragem e a granularidade das informações.

Devem ser considerados:

- Período selecionado.
- Produto selecionado.
- Parâmetro avaliado.
- Quantidade de monitoramentos realizados.
- Quantidade de registros de R.A.s.
- Quantidade de motivos associados.
- Disponibilidade dos dados.
- Integridade das informações de origem.

Comparações entre produtos, períodos ou processos devem considerar possíveis diferenças no volume de monitoramentos e registros.

Uma maior quantidade absoluta de ocorrências não representa necessariamente uma maior taxa de não conformidade.

Quando aplicável, indicadores proporcionais devem utilizar denominadores coerentes com o processo avaliado.

## 29. Matriz de regras de negócio

| Código | Regra | Aplicação |
|---|---|---|
| RN-001 | Utilizar o código do produto como identificador dimensional. | Modelagem |
| RN-002 | Associar os resultados aos parâmetros correspondentes. | Qualidade |
| RN-003 | Comparar os resultados com os limites aplicáveis. | Indicadores |
| RN-004 | Não interpretar valores ausentes como conformidade. | Qualidade dos dados |
| RN-005 | Diferenciar registros de monitoramento e R.A.s. | Análise |
| RN-006 | Considerar a granularidade antes da contagem de ocorrências. | Modelagem e DAX |
| RN-007 | Diferenciar quantidade de R.A.s e quantidade de motivos. | Análise |
| RN-008 | Não remover repetições sem avaliar sua finalidade. | Power Query |
| RN-009 | Utilizar dimensões compartilhadas conforme os relacionamentos existentes. | Modelagem |
| RN-010 | Validar a estrutura dos arquivos antes da atualização. | Automação |
| RN-011 | Evitar processamento duplicado dos arquivos de origem. | Automação |
| RN-012 | Preservar os registros dos períodos não selecionados. | Automação |
| RN-013 | Atualizar o mês anterior durante os primeiros cinco dias do mês vigente. | Automação |
| RN-014 | Considerar a transição entre dezembro e janeiro. | Automação |
| RN-015 | Permitir o reprocessamento de períodos específicos. | Automação |
| RN-016 | Identificar os arquivos de origem dos registros. | Rastreabilidade |
| RN-017 | Controlar execuções concorrentes das rotinas de atualização. | Automação |
| RN-018 | Registrar sucessos e falhas do processamento mensal. | Monitoramento |
| RN-019 | Registrar o volume de linhas importadas. | Monitoramento |
| RN-020 | Registrar a duração do processamento. | Monitoramento |
| RN-021 | Diferenciar atualização da origem e atualização do modelo semântico. | Disponibilidade |
| RN-022 | Não interpretar sucesso da automação como garantia de qualidade dos dados. | Monitoramento |
| RN-023 | Não interpretar volume importado como quantidade de R.A.s distintas. | Monitoramento |
| RN-024 | Não estabelecer relações causais sem critérios de correspondência adequados. | Análise |
| RN-025 | Preservar a confidencialidade das informações operacionais. | Governança |

## 30. Riscos relacionados às regras de negócio

| Risco | Consequência potencial |
|---|---|
| Associação incorreta de parâmetros | Classificação inadequada dos resultados. |
| Código de produto incorreto | Distribuição incorreta dos indicadores. |
| Contagem inadequada das R.A.s | Superestimação ou subestimação das ocorrências. |
| Remoção indevida de registros repetidos | Perda de informações válidas. |
| Interpretação de valores nulos como conformidade | Indicadores incorretos. |
| Alteração dos cabeçalhos | Falha na consolidação ou transformação. |
| Alteração da nomenclatura dos arquivos | Falha na localização ou substituição dos períodos. |
| Alterações retroativas fora da janela de transição | Divergência entre origem e base consolidada. |
| Execuções simultâneas não controladas | Inconsistências na base. |
| Falhas durante a escrita | Possibilidade de alterações parciais. |
| Falhas na atualização do modelo semântico | Dashboard desatualizado. |
| Interpretação inadequada dos logs | Avaliação incorreta da disponibilidade dos dados. |
| Ausência de mecanismos de recuperação | Dificuldade de restauração das informações. |

## 31. Manutenção das regras de negócio

As regras devem ser revisadas sempre que ocorrerem alterações relevantes nas fontes, nos processos operacionais ou na arquitetura do modelo.

Entre as situações que exigem avaliação estão:

- Alterações nas especificações dos produtos.
- Inclusão de novos parâmetros.
- Alterações nos códigos dos produtos.
- Mudanças nos critérios de avaliação.
- Alterações na estrutura das planilhas.
- Inclusão de novos campos.
- Mudanças na classificação dos motivos.
- Alterações na numeração das R.A.s.
- Mudanças na periodicidade das atualizações.
- Alterações nas rotinas automatizadas.
- Modificações nos relacionamentos.
- Desenvolvimento de novos indicadores.

A manutenção das regras de negócio deve considerar os impactos sobre as transformações, os relacionamentos, as medidas DAX e os resultados apresentados nos dashboards.

## 32. Possíveis melhorias futuras

- Desenvolvimento de um dicionário formal de regras de negócio.
- Validação automatizada dos campos obrigatórios.
- Desenvolvimento de indicadores de integridade referencial.
- Monitoramento de parâmetros sem especificação.
- Monitoramento de registros incompletos.
- Padronização complementar dos motivos das não conformidades.
- Desenvolvimento de indicadores proporcionais de não conformidade.
- Identificação automatizada de alterações retroativas.
- Implementação de mecanismos de reconciliação entre origem e destino.
- Desenvolvimento de alertas automáticos de inconsistências.
- Integração do monitoramento da automação ao Power BI Service.
- Implementação de mecanismos de backup e recuperação.
- Versionamento das regras de negócio e dos critérios de avaliação.

## 33. Confidencialidade

As regras apresentadas nesta documentação descrevem os princípios técnicos e analíticos utilizados no desenvolvimento do projeto.

Os limites reais de especificação, os códigos dos produtos, os registros de não conformidades, os critérios operacionais restritos e as informações corporativas não serão disponibilizados publicamente sem autorização.

A documentação possui finalidade demonstrativa e profissional, preservando a lógica da solução sem comprometer a confidencialidade das informações industriais.
