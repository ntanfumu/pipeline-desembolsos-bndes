# Pipeline ELT de Desembolsos do BNDES

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-container-2496ED?logo=docker&logoColor=white)
![Google Cloud Storage](https://img.shields.io/badge/Google_Cloud_Storage-Data_Lake-4285F4?logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-Data_Warehouse-669DF6?logo=googlebigquery&logoColor=white)
![dbt](https://img.shields.io/badge/dbt_Core-transforma%C3%A7%C3%A3o-FF694B?logo=dbt&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker_Studio-dashboard-4285F4?logo=looker&logoColor=white)

Pipeline ELT que extrai dados abertos de desembolsos do BNDES pela API CKAN, grava o resultado em Parquet no Google Cloud Storage, expõe os arquivos no BigQuery por meio de uma tabela externa, modela os dados com dbt (camadas *staging* e *marts*) e alimenta um relatório no Looker Studio.

> **Escopo atual da extração:** o script lê apenas os **100 primeiros registros** da API (`limit: 100`, sem paginação). O relatório do Looker Studio foi construído sobre essa amostra (o cartão "Total de Operações" exibe 100). Os valores mostrados **não representam o total de desembolsos do BNDES**. Veja [Limitações conhecidas](#limitações-conhecidas).

## Sumário

- [Objetivo](#objetivo)
- [Arquitetura](#arquitetura)
- [Tecnologias](#tecnologias)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Fonte de dados](#fonte-de-dados)
- [Etapas do pipeline](#etapas-do-pipeline)
- [Modelos dbt e dicionário de dados](#modelos-dbt-e-dicionário-de-dados)
- [Como executar](#como-executar)
- [Resultados e evidências](#resultados-e-evidências)
- [Segurança](#segurança)
- [Limitações conhecidas](#limitações-conhecidas)
- [Melhorias futuras](#melhorias-futuras)
- [Autor e licença](#autor-e-licença)

## Objetivo

Construir, de ponta a ponta, uma solução de engenharia de dados baseada em *Modern Data Stack*: ingestão automatizada de uma fonte pública, armazenamento em Data Lake, modelagem analítica com dbt e visualização em um painel.

O cenário simulado no projeto é o de pequenas empresas com pouco acesso a dados estratégicos de financiamento, que precisam de uma estrutura analítica para identificar tendências de investimento a partir dos desembolsos do BNDES.

## Arquitetura

```mermaid
flowchart LR
    A["API CKAN do BNDES<br/>(datastore_search)"] -->|requests| B["extract_bndes.py<br/>(container Docker)"]
    B -->|Parquet| C[("Google Cloud Storage<br/>raw/desembolsos_bndes/")]
    C -->|tabela externa| D[("BigQuery<br/>raw_bndes.ext_desembolsos")]
    D -->|dbt: view| E["staging.stg_desembolsos"]
    E -->|dbt: table| F["marts.mart_desembolsos_por_setor"]
    F --> G["Looker Studio"]
```

O projeto segue a organização em camadas do padrão medalhão:

| Camada | Onde está | Conteúdo |
|---|---|---|
| Bronze | Parquet no GCS e tabela externa `raw_bndes.ext_desembolsos` | Dados brutos, exatamente como retornados pela API |
| Silver | `staging.stg_desembolsos` (view dbt) | Tipagem e limpeza básica das colunas |
| Gold | `marts.mart_desembolsos_por_setor` (tabela dbt) | Agregação por ano e setor, pronta para consumo em BI |

## Tecnologias

| Finalidade | Tecnologia |
|---|---|
| Extração e conversão | Python, `requests`, `pandas`, `pyarrow` |
| Conteinerização | Docker (imagem `python:3.11-slim`) |
| Data Lake | Google Cloud Storage (`google-cloud-storage`) |
| Data Warehouse | BigQuery (tabela externa sobre arquivos Parquet) |
| Transformação | dbt Core com adaptador `dbt-bigquery` |
| Visualização | Looker Studio |

## Estrutura do repositório

```text
pipeline-desembolsos-bndes/
├── extract_bndes.py              # Ingestão: API CKAN -> Parquet -> GCS
├── Dockerfile                    # Imagem que executa a ingestão
├── requirements.txt              # Dependências Python (ingestão e dbt)
├── dbt_bndes/                    # Projeto dbt
│   ├── dbt_project.yml
│   ├── profiles.yml.example      # Modelo de profile (copiar para ~/.dbt/profiles.yml)
│   ├── macros/
│   │   └── generate_schema_name.sql
│   └── models/
│       ├── staging/
│       │   ├── src_bndes.yml     # Declaração da fonte (raw_bndes.ext_desembolsos)
│       │   └── stg_desembolsos.sql
│       └── marts/
│           └── mart_desembolsos_por_setor.sql
├── docs/
│   ├── img/                      # Capturas de tela usadas como evidência
│   ├── Dashboard_Bndes.pdf       # PDF do dashboard
│   └── publicacao-linkedin.md    # Texto da publicação sobre o projeto
├── .gitignore
└── .dockerignore
```

## Fonte de dados

- **Origem:** portal de dados abertos do BNDES, API CKAN (`https://dadosabertos.bndes.gov.br/api/3/action/datastore_search`).
- **Recurso consultado:** `resource_id = 179950b8-b504-4cc7-b0db-9c9eed99e9ba` (conjunto de desembolsos).
- **Colunas utilizadas pelo dbt:** `ano`, `mes`, `setor_bndes`, `subsetor_bndes` e `desembolsos_reais`.

## Etapas do pipeline

1. **Extração.** `extract_bndes.py` faz uma requisição `GET` à API (timeout de 30 s) com `resource_id` e `limit=100`, valida `status_code == 200` e o campo `success` da resposta CKAN e carrega os registros em um `DataFrame`.
2. **Carga no Data Lake.** O `DataFrame` é convertido para Parquet **em memória** (sem gravar no disco do contêiner) e enviado ao bucket do GCS no caminho `raw/desembolsos_bndes/ano_mes=2026/dados_brutos.parquet`. A autenticação usa a variável `GOOGLE_APPLICATION_CREDENTIALS`.
3. **Tabela externa no BigQuery.** O dataset `raw_bndes` contém a tabela externa `ext_desembolsos`, que lê os arquivos Parquet diretamente do GCS. O comando de criação dessa tabela **não está versionado neste repositório** (veja [Limitações conhecidas](#limitações-conhecidas)).
4. **Transformação com dbt.** O modelo de *staging* tipa e limpa as colunas; o *mart* agrega os valores por ano e setor.
5. **Visualização.** O relatório do Looker Studio apresenta total desembolsado, número de operações e distribuição por setor e por ano.

## Modelos dbt e dicionário de dados

| Modelo | Camada | Materialização | Schema no BigQuery | Descrição |
|---|---|---|---|---|
| `stg_desembolsos` | Silver | view | `staging` | Converte tipos com `safe_cast`, aplica `trim` nos textos e renomeia colunas |
| `mart_desembolsos_por_setor` | Gold | table | `marts` | Agrega por `ano_desembolso` e `nome_setor` |

O macro `generate_schema_name` faz o dbt usar o nome do schema configurado (`staging` e `marts`) diretamente, sem prefixar o schema padrão do profile.

**`stg_desembolsos`**

| Coluna | Tipo | Origem / regra |
|---|---|---|
| `ano_desembolso` | INT64 | `safe_cast(ano as int64)` |
| `mes_desembolso` | INT64 | `safe_cast(mes as int64)` |
| `nome_setor` | STRING | `trim(setor_bndes)` |
| `nome_subsetor` | STRING | `trim(subsetor_bndes)` |
| `valor_desembolsado_reais` | FLOAT64 | `safe_cast(desembolsos_reais as float64)` |

**`mart_desembolsos_por_setor`**

| Coluna | Tipo | Descrição |
|---|---|---|
| `ano_desembolso` | INT64 | Ano do desembolso |
| `nome_setor` | STRING | Setor do BNDES |
| `quantidade_operacoes` | INT64 | Número de registros no grupo (`count(*)`) |
| `total_desembolsado_reais` | FLOAT64 | Soma dos valores desembolsados, arredondada a 2 casas |
| `media_desembolsada_reais` | FLOAT64 | Média dos valores desembolsados, arredondada a 2 casas |

## Como executar

### Pré-requisitos

- Docker.
- Python 3.11 ou superior, para executar o dbt.
- Um projeto no Google Cloud com: bucket no Cloud Storage, dataset `raw_bndes` no BigQuery com a tabela externa `ext_desembolsos` e uma conta de serviço com permissão de escrita no bucket e de leitura/escrita no BigQuery.

### 1. Clonar o repositório

```bash
git clone https://github.com/ntanfumu/pipeline-desembolsos-bndes.git
cd pipeline-desembolsos-bndes
```

### 2. Ajustar a configuração do ambiente

Hoje a configuração está fixa no código. Antes de executar em outro projeto GCP, altere:

| Arquivo | Valor |
|---|---|
| `extract_bndes.py` | `NOME_BUCKET` e `NOME_ARQUIVO_ALVO` |
| `dbt_bndes/models/staging/src_bndes.yml` | `database` (ID do projeto GCP) |

### 3. Credenciais

Salve o JSON da conta de serviço como `credentials.json` na raiz do projeto. O arquivo é ignorado pelo Git (`.gitignore`) e **não entra na imagem Docker** (`.dockerignore`).

### 4. Executar a ingestão

```bash
docker build -t ingestao-bndes .
docker run --rm -v "$(pwd)/credentials.json:/app/credentials.json:ro" ingestao-bndes
```

Em caso de sucesso, o log termina com o caminho `gs://<bucket>/raw/desembolsos_bndes/ano_mes=2026/dados_brutos.parquet`.

### 5. Executar as transformações dbt

```bash
pip install -r requirements.txt
mkdir -p ~/.dbt && cp dbt_bndes/profiles.yml.example ~/.dbt/profiles.yml
# edite ~/.dbt/profiles.yml com o projeto, a região e o caminho da chave
cd dbt_bndes
dbt debug
dbt run
```

O `dbt run` cria a view `staging.stg_desembolsos` e a tabela `marts.mart_desembolsos_por_setor`. O projeto ainda **não define testes** (`dbt test` não executa verificações).

## Resultados e evidências

**Dataset `raw_bndes` no BigQuery:** tabela externa `ext_desembolsos` e os modelos dbt. A captura é anterior à reorganização dos modelos para `models/staging` e `models/marts`; naquela versão os dois modelos eram criados como *view* no dataset padrão.

![Dataset raw_bndes no BigQuery](docs/img/bigquery_datasets.png)

**Consulta ao mart no BigQuery:**

![Consulta ao mart no BigQuery](docs/img/bigquery_consulta_mart.png)

**Relatório no Looker Studio** (amostra de 100 operações; os textos de "Principais Insights" descrevem somente essa amostra):

![Relatório no Looker Studio](docs/img/looker_studio_relatorio.png)

## Segurança

- Credenciais e chaves **não são versionadas**: `.gitignore` cobre `.env`, `credentials.json`, `credenciais-gcp.json` e `profiles.yml`.
- `.dockerignore` impede que credenciais sejam copiadas para a imagem; o arquivo é montado como volume somente leitura na execução do contêiner.
- Logs (`logs/`, `*.log`) e artefatos do dbt (`target/`) também são ignorados.

## Limitações conhecidas

- **Amostra de 100 registros.** A API é consultada com `limit=100` e sem paginação; os resultados e o relatório refletem apenas essa amostra.
- **Caminho de saída fixo.** O arquivo é gravado sempre em `ano_mes=2026/dados_brutos.parquet` e sobrescrito a cada execução.
- **Tratamento de erros.** O script captura qualquer exceção e apenas a imprime; o contêiner termina com código de saída 0 mesmo em caso de falha.
- **Configuração fixa no código.** Bucket e ID do projeto GCP estão escritos no código e na declaração da fonte do dbt.
- **DDL da tabela externa não versionado.** O comando que cria `raw_bndes.ext_desembolsos` não está no repositório.
- **Sem testes dbt.** Não há testes de qualidade de dados definidos.
- **Execução manual.** Não há orquestração; cada etapa é disparada manualmente.
- **Permissões amplas na conta de serviço.** Durante o desenvolvimento, a conta de serviço recebeu papéis administrativos de armazenamento e de BigQuery; em produção, o ideal é restringi-los ao mínimo necessário.

## Melhorias futuras

- Paginar a extração (parâmetros `limit` e `offset` da API CKAN) para ingerir o conjunto completo.
- Particionar os arquivos no Data Lake por data de ingestão em vez de usar um caminho fixo.
- Retornar código de saída diferente de zero quando a ingestão falhar.
- Ler bucket, projeto e caminhos de variáveis de ambiente.
- Versionar o DDL da tabela externa.
- Criar testes dbt (por exemplo `not_null` e `accepted_values`) e documentar as colunas em arquivos `schema.yml`.
- Orquestrar o pipeline com Apache Airflow (próximo passo citado em [`docs/publicacao-linkedin.md`](docs/publicacao-linkedin.md)).
- Adotar o princípio do menor privilégio nas permissões da conta de serviço.

## Autor e licença

**Manuel Ntanfumu** — [github.com/ntanfumu](https://github.com/ntanfumu)

Licença: ainda não definida.
