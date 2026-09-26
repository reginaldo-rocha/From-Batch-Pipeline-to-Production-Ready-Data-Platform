# 🍽️ FoodFlow Data Platform

## From Batch Pipeline to Production-Ready Data Platform

<img width="2172" height="724" alt="image" src="https://github.com/user-attachments/assets/a7f1cbbf-d218-49e0-812f-b4ab480039a7" />


# 🍽️ FoodFlow Data Platform

## From Batch Pipeline to Production-Ready Data Platform

![FoodFlow Data Platform](assets/foodflow-banner.png)

Este projeto demonstra a evolução de uma arquitetura de Engenharia de Dados
desde uma primeira implementação funcional até uma plataforma preparada
para ambientes de produção.

O objetivo não é apenas demonstrar ferramentas.

A proposta é mostrar como uma arquitetura evolui à medida que novos
requisitos, problemas e necessidades de negócio aparecem.

---

## 🎯 Contexto

A FoodFlow Restaurants é uma empresa fictícia composta por diversas unidades.

Diariamente, cada unidade gera informações relacionadas a:

- pedidos;
- itens dos pedidos;
- valores;
- status;
- canais de venda.

Além disso, a matriz mantém dados mestres relacionados a:

- produtos;
- unidades;
- estados;
- países.

O desafio é construir uma plataforma de dados capaz de centralizar,
processar e disponibilizar essas informações para análise.

---

# 🏗️ Arquitetura

A primeira versão do projeto utiliza o seguinte fluxo:

CSV + PostgreSQL  
↓  
Ingestão  
↓  
Bronze  
↓  
Silver  
↓  
Gold  
↓  
BigQuery  
↓  
Analytics

A arquitetura segue uma abordagem de camadas baseada no padrão Medalhão.

---

## 🥉 Bronze

Responsável por armazenar os dados próximos da origem.

### Objetivos

- preservação do histórico;
- rastreabilidade;
- auditoria;
- possibilidade de reprocessamento;
- desacoplamento entre origem e processamento.

Tabelas:

- `orders`
- `order_items`
- `product`
- `store`
- `state`
- `country`

---

## 🥈 Silver

Responsável pelo tratamento e padronização dos dados.

### Transformações iniciais

- conversão de tipos;
- tratamento de strings;
- padronização de status;
- tratamento de valores vazios;
- preparação para integração entre fontes.

Nesta versão foram utilizados recursos como:

- `SAFE_CAST`
- `TRIM`
- `NULLIF`
- padronização de tipos
- padronização de valores

---

## 🥇 Gold

Responsável por disponibilizar os dados preparados para consumo analítico.

A V1.0 implementa:

- `dim_product`
- `dim_store`
- `fact_order_items`

A granularidade principal da tabela fato é o item do pedido.

Essa camada permite análises como:

- receita por período;
- vendas por unidade;
- produtos mais vendidos;
- quantidade de pedidos;
- vendas por canal.

---

# ✅ V1.0 — MVP Funcional

A primeira versão do FoodFlow Data Platform já foi implementada no BigQuery.

### Resultados

- camada Bronze criada;
- camada Silver criada;
- camada Gold criada;
- modelo dimensional inicial implementado;
- relacionamento entre pedidos e itens validado;
- integridade entre fato e dimensões verificada;
- consultas analíticas executadas com sucesso.

O objetivo da V1.0 foi construir uma arquitetura funcional e simples,
criando a base para as próximas evoluções do projeto.

---

# 🚀 Roadmap

## ✅ V1.0 — MVP Funcional

Construção inicial do pipeline e organização das camadas.

---

## V1.1 — Data Quality + Schema Validation

Implementação de validações para:

- valores nulos;
- registros duplicados;
- tipos de dados;
- valores inválidos;
- integridade referencial;
- regras de negócio;
- alterações inesperadas de schema.

---

## V1.2 — Idempotência + Reprocessamento

Garantir que múltiplas execuções do pipeline não provoquem duplicação.

Implementações previstas:

- business keys;
- `MERGE`;
- `UPSERT`;
- deduplicação;
- reprocessamento controlado.

---

## V1.3 — Incremental Load

Redução da necessidade de cargas completas.

Processamento apenas de registros:

- novos;
- alterados.

Possíveis estratégias:

- watermark;
- coluna `updated_at`;
- controle da última execução;
- particionamento por data.

---

## V1.4 — Observabilidade

Implementação de:

- logs estruturados;
- métricas de execução;
- alertas;
- retry;
- status das cargas;
- monitoramento de freshness;
- volume de registros processados;
- tratamento de falhas.

---

## V1.5 — Schema Evolution

Tratamento de mudanças nas estruturas das fontes.

Exemplos:

- novas colunas;
- remoção de campos;
- mudança de tipos;
- mudanças incompatíveis de schema.

---

## V1.6 — Governança e Segurança

Implementação de:

- catálogo de dados;
- data lineage;
- ownership;
- IAM;
- princípio de menor privilégio;
- controle de acesso;
- mascaramento de dados quando necessário.

---

## V1.7 — FinOps + Performance

Otimização de:

- processamento;
- armazenamento;
- consultas;
- particionamento;
- utilização do BigQuery;
- custos de cloud.

---

## V2.0 — Data Intelligence

Evolução da plataforma para:

- alertas de negócio;
- recomendações;
- previsão de demanda;
- apoio à gestão de estoque;
- identificação de anomalias;
- apoio à tomada de decisão.

---

# 🧠 Estratégia de evolução

Cada nova versão do projeto seguirá a mesma lógica:

Problema  
↓  
Risco  
↓  
Decisão  
↓  
Implementação  
↓  
Resultado

Isso permite demonstrar não apenas a utilização de ferramentas,
mas principalmente o raciocínio de Engenharia de Dados por trás
de cada decisão.

---

# 💡 Filosofia do projeto

Uma arquitetura de dados não precisa nascer complexa.

Ela precisa resolver corretamente o problema atual e possuir capacidade
de evolução.

O FoodFlow Data Platform foi criado para demonstrar exatamente essa jornada:

**de um pipeline funcional para uma plataforma de dados mais confiável,
observável, governada, escalável e eficiente.**

---

# 👨‍💻 Autor

**Reginaldo Rocha**

Engenharia de Dados | Cloud | Observabilidade | FinOps
Engenharia de Dados | Cloud | Observabilidade | FinOps
