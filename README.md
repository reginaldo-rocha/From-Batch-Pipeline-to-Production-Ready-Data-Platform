# 🍽️ FoodFlow Data Platform

## From Batch Pipeline to Production-Ready Data Platform

<img width="2172" height="724" alt="image" src="https://github.com/user-attachments/assets/a7f1cbbf-d218-49e0-812f-b4ab480039a7" />


Este projeto demonstra a evolução de uma arquitetura de Engenharia de Dados
desde uma primeira implementação funcional até uma plataforma preparada
para ambientes de produção.

O objetivo não é apenas demonstrar ferramentas.

A proposta é mostrar como uma arquitetura evolui à medida que novos
requisitos, problemas e necessidades de negócio aparecem.

---

## 🎯 Contexto

A FoodFlow Restaurants é uma empresa fictícia composta por diversas
unidades.

Diariamente, cada unidade gera arquivos contendo informações sobre:

- pedidos;
- itens dos pedidos;
- valores;
- status;
- canais de venda.

Além disso, a matriz mantém dados mestres em PostgreSQL relacionados a:

- produtos;
- unidades;
- estados;
- países.

O desafio é construir uma plataforma de dados capaz de centralizar,
processar e disponibilizar essas informações para análise.

---

## 🏗️ Arquitetura inicial

A primeira versão do projeto utiliza:

CSV + PostgreSQL
→ Ingestão
→ Bronze
→ Silver
→ Gold
→ BigQuery
→ Analytics

A arquitetura segue uma abordagem de camadas baseada no padrão Medalhão.

### Bronze

Dados próximos da origem.

Objetivos:

- preservação do histórico;
- rastreabilidade;
- auditoria;
- reprocessamento.

### Silver

Dados tratados e padronizados.

Responsabilidades:

- limpeza;
- padronização;
- tratamento de tipos;
- integração entre fontes;
- aplicação de regras de negócio.

### Gold

Dados preparados para consumo analítico.

Responsabilidades:

- fatos;
- dimensões;
- indicadores;
- métricas;
- datasets para analytics.

---

## 🚀 Roadmap

### V1.0 — MVP funcional

Construção inicial do pipeline e organização das camadas.

### V1.1 — Data Quality + Schema Validation

Validação de:

- valores nulos;
- duplicidades;
- tipos de dados;
- valores inválidos;
- integridade referencial.

### V1.2 — Idempotência + Reprocessamento

Garantir que múltiplas execuções não provoquem duplicação.

Implementação de:

- business keys;
- MERGE;
- UPSERT;
- reprocessamento controlado.

### V1.3 — Incremental Load

Redução de cargas completas.

Processamento somente de dados:

- novos;
- alterados.

### V1.4 — Observabilidade

Implementação de:

- logs estruturados;
- métricas;
- alertas;
- retries;
- monitoramento de freshness.

### V1.5 — Schema Evolution

Tratamento de mudanças nas estruturas das fontes.

### V1.6 — Governança e Segurança

Implementação de:

- catálogo;
- lineage;
- ownership;
- IAM;
- controle de acesso.

### V1.7 — FinOps e Performance

Otimização de:

- processamento;
- armazenamento;
- consultas;
- particionamento;
- custos cloud.

### V2.0 — Data Intelligence

Evolução para:

- alertas;
- recomendações;
- previsão de demanda;
- apoio à gestão de estoque.

---

## 💡 Filosofia do projeto

Uma arquitetura de dados não precisa nascer complexa.

Ela precisa nascer correta o suficiente para resolver o problema atual
e possuir capacidade de evolução.

Neste projeto, cada nova versão parte de um problema real ou potencial
e adiciona uma nova camada de maturidade à plataforma.

---

## 👨‍💻 Autor

Reginaldo Rocha

Engenharia de Dados | Cloud | Observabilidade | FinOps
