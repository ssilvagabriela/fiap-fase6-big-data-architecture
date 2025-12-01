# Fase 6 – Big Data Architecture (FIAP)

Projeto acadêmico da Fase 6 – **Big Data Architecture**, com foco em projeto de arquitetura distribuída, pipelines de dados em larga escala, ingestão, armazenamento, processamento e visualização.

---

## Sobre o Projeto

Esta fase apresentou os fundamentos e práticas de **engenharia de dados e arquitetura Big Data**, aplicados ao cenário da empresa fictícia **Melhores Compras LTDA**. O objetivo foi:

* identificar um problema real da empresa;
* mapear fontes de dados e metadados;
* planejar um pipeline completo (capture → ingest → store → compute → use);
* propor uma arquitetura Big Data escalável e orientada ao negócio;
* documentar todas as escolhas técnicas.

Nosso grupo escolheu o problema **Abandono de carrinho em larga escala**, um dos maiores gargalos de e-commerce.

---

# Estrutura do Repositório

```
/docs
   NextGenIA_PBL_TSCO_1o_Ano_Fase6.docx      → Documento técnico completo (problema, fontes, pipeline, arquitetura)
/README.md                                    → Este arquivo
```

---

# Problema Escolhido – Abandono de Carrinho

Segundo a atividade da fase, a Melhores Compras enfrenta múltiplos desafios operacionais. Entre eles, escolhemos o abandono de carrinho, que exige análise combinada de:

* comportamento de navegação (clickstream)
* catálogo de produtos
* dados do cliente
* histórico de transações

Esse problema destaca-se por exigir **alto volume de dados, múltiplas fontes, variedade de formatos e necessidades de processamento distribuído**.

---

# Planejamento – Kanban das Atividades

O planejamento seguiu metodologia ágil, com quadro Kanban:

✔ backlog
✔ prioridades
✔ execução
✔ conclusão

---

# Fontes de Dados Mapeadas

Conforme solicitado na atividade, cada fonte foi analisada segundo:

* formato
* velocidade
* volume
* localização
* proprietário
* retenção
* interessados

**Resumo geral**:

| Fonte                   | Formato          | Velocidade | Volume   | Origem           | Proprietário |
| ----------------------- | ---------------- | ---------- | -------- | ---------------- | ------------ |
| Clickstream             | Semi-estruturado | Streaming  | ~1M/dia  | Google Analytics | Marketing    |
| Catálogo de produtos    | Estruturado      | Batch      | ~1k/dia  | S3               | Vendas       |
| CRM (clientes)          | Estruturado      | Batch      | ~5k/dia  | Salesforce       | Comercial    |
| Histórico de transações | Estruturado      | Streaming  | ~50k/dia | Google Analytics | Comercial    |

Cada fonte foi detalhada com tabelas próprias, apelidos, donos e interessados.

---

# Arquitetura Big Data Proposta

A arquitetura segue a estrutura solicitada no template e nos conteúdos da fase:

**Stacks usadas**

* **Google Analytics** (eventos e streaming)
* **Salesforce API**
* **AWS S3** (data lake – Bronze/Silver/Gold)
* **AWS Glue** (ETL e catálogo de dados)
* **Apache Airflow** (orquestração)
* **Apache Spark** (processamento distribuído)
* **Amazon Athena** (consulta SQL no data lake)
* **Amazon Quicksight** (dashboard e visualização)

---

## Camada 1 – Capture (Coleta)

> Google Analytics (streaming)
> Salesforce (API)
> Produtos no S3 (batch)

Objetivo: unificar pontos de entrada, mesmo com formatos heterogêneos.

---

## Camada 2 – Ingest (Ingestão e Orquestração)

> AWS Glue (jobs, crawlers, transformações iniciais)
> Apache Airflow (orquestração, agendamentos, DAGs, chamadas de API)

Responsável por padronizar, limpar e preparar os dados para o data lake.

---

## Camada 3 – Store (Data Lake em AWS S3)

Arquitetura de medalhão:

* **Bronze** → dados brutos
* **Silver** → dados tratados (Parquet)
* **Gold** → dados analíticos prontos

Essa estrutura facilita governança, auditoria, performance e reprocessamentos.

---

## Camada 4 – Compute (Processamento)

> Apache Spark + AWS Glue

Transformações distribuídas, agregações, enriquecimento, cálculos e modelagens analíticas.

---

## Camada 5 – Use (Consumo e Visualização)

> Amazon Athena (consultas SQL)
> Amazon QuickSight (painéis e indicadores)

Entrega insights para times de negócio tomarem decisões orientadas a dados.

---

# Justificativa Técnica da Arquitetura

A solução foi escolhida pela:

> escalabilidade horizontal
> integração nativa entre serviços AWS
> baixo custo de armazenamento
> facilidade de versionamento e governança
> suporte a batch + streaming de maneira unificada
> robustez em ambientes de alto volume e alta variedade

---

# Referências

Incluídas no documento (Reis & Housley, AWS, Dehghani – Data Mesh, Apache Software Foundation) .

---

# Integrantes do Grupo

* Carlos Vinícius Rodrigues Silva
* Gabriela Sena da Silva
* Gustavo Almeira Scardini
* Tatiana Espinola
* Vitor Fernandes Antunes

---

# 📩 Contato

**Gabriela Sena da Silva**

🔗 LinkedIn: [https://www.linkedin.com/in/gabrielasena](https://www.linkedin.com/in/gabrielasena)

📧 [gabisena@outlook.com](mailto:gabisena@outlook.com)


Se quiser conversar sobre Big Data, pipelines, cloud, Spark, arquitetura distribuída ou engenharia de dados, será um prazer!
