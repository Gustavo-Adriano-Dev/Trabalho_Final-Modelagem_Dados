# 🦆 P.A.T.O. — Plataforma de Acesso a Tickets Online

Projeto de modelagem e implementação de banco de dados relacional para um sistema de bilheteria e gestão de eventos presenciais, estruturado no schema `pato` utilizando **PostgreSQL**.

## 📌 Contexto e Problema

A **P.A.T.O.** necessita de um sistema para controlar a venda de ingressos de eventos presenciais, com o objetivo de impedir vendas acima da capacidade física dos ambientes, estruturar a gestão de lotes por sessão e garantir a emissão correta de notas fiscais.

### Regras de Domínio

* **Eventos e Estrutura:** Cada evento pode ter um ou mais organizadores, utilizar um ou mais ambientes e possuir uma ou mais sessões. As sessões dividem-se em lotes de ingressos vinculados a ambientes específicos.
* **Vendas e Faturamento:** Um cliente pode realizar múltiplas compras, com a emissão de uma nota fiscal por compra (relacionamento `1:1`).
* **Dados e Consultas:** O sistema registra os ingressos vendidos, as informações dos organizadores e os dados de contato (multivalorados) dos clientes e organizadores, permitindo a consulta de atributos derivados como a **idade dos clientes** e o **valor total das compras**.

## 🛠️ Tecnologias Utilizadas

* **SGBD:** PostgreSQL
* **Linguagem:** SQL (DDL, DML e DQL)
* **Modelagem:** Modelo Conceitual (DER) e Modelo Lógico Relacional (16 tabelas normalizadas)

## 🧩 Modelagem do Banco de Dados

### Modelagem Conceitual (DER)

Representação das entidades, atributos (simples, compostos, multivalorados e derivados) e cardinalidades do domínio de bilheteria.

![Modelagem Conceitual (DER)](Imagens/1.png)

### Modelagem Lógica Relacional

Transformação do DER em **16 tabelas normalizadas** no schema `pato`, com chaves primárias (`PK`), chaves estrangeiras (`FK`), tipos de dados e cardinalidades definidas.

![Modelagem Lógica Relacional](Imagens/2.png)

## 🗂️ Arquitetura e DDL do Banco de Dados

### 1. Tabelas Principais (Entidades Fortes) e 2. Tabelas Dependentes (`1:N` e `1:1`)

| Tabela | Categoria / Relacionamento | Principais Restrições |
| :--- | :--- | :--- |
| `pato.cliente` | Entidade Forte | `cpf` (`UNIQUE`, `NOT NULL`) |
| `pato.organizador` | Entidade Forte | `cnpj` (`UNIQUE`, `NOT NULL`) |
| `pato.evento` | Entidade Forte | `nome_evento` (`NOT NULL`) |
| `pato.ambiente` | Entidade Forte | `capacidade > 0` (`CHECK`) |
| `pato.sessao` | `N:1` com `evento` | `data_hora_fim > data_hora_inicio` (`CHECK`) |
| `pato.lote_ingresso` | `N:1` com `sessao` | `valor >= 0` (`CHECK`) |
| `pato.compra` | `N:1` com `cliente` | `data_compra`, `status` (`NOT NULL`) |
| `pato.ingresso` | `N:1` com `cliente`, `compra` e `lote_ingresso` | `status` (`NOT NULL`) |
| `pato.nota_fiscal` | `1:1` com `compra` | `numero_nf`, `chave_acesso`, `id_compra` (`UNIQUE`) |

![DDL - Tabelas Principais e Dependentes](Imagens/3.png)

### 3. Tabelas de Atributos Multivalorados e 4. Tabelas Associativas (`N:N`)

* **Atributos Multivalorados:** `pato.telefone_cliente`, `pato.email_cliente`, `pato.telefone_organizador` e `pato.email_organizador`.
* **Tabelas Associativas (`PK` composta):** `pato.evento_organizador`, `pato.evento_ambiente` e `pato.lote_ingresso_ambiente`.

![DDL - Atributos Multivalorados e Tabelas Associativas](Imagens/4.png)

## 📦 Carga Inicial de Dados

O banco foi populado com **500 registros por tabela** por meio de comandos `INSERT INTO`, cobrindo clientes, organizadores, contatos, eventos, ambientes, sessões, lotes, compras, ingressos e notas fiscais para simular um ambiente realista de consultas e testes.

![Carga Inicial de Dados - 500 registros por tabela](Imagens/5.png)

## 🔄 Prática de CRUD (Ponta a Ponta)

Para validar a integridade referencial de todo o schema, foi executado um fluxo completo de operações **CRUD** com registros de teste (`ID = 501`).

### 1. CREATE (`INSERT ... RETURNING *`)

Fluxo em 12 etapas cadastrando organizador (*Cleberson Producoes Culturais*), evento (*Summit de Engenharia de Dados 2026*), ambiente (*Auditorio Principal - Bloco A*), sessão, lote VIP, cliente (*Lucas Andrade Pereira*), compra, ingresso e nota fiscal (`NF-9999001`).

![CRUD - INSERT de ponta a ponta](Imagens/6.png)

### 2. READ (`SELECT`)

Consultas individuais por chave primária (organizador, evento, cliente, ambiente, compra e nota fiscal) e uma consulta consolidada unindo **11 tabelas** (`JOIN`) a partir do número da Nota Fiscal (`NF-9999001`).

![CRUD - SELECT Parte 1](Imagens/7.png)

![CRUD - SELECT Parte 2 e JOIN completo](Imagens/8.png)

### 3. UPDATE

Atualização de endereço do cliente, aumento da capacidade do ambiente (`1200` para `1500`), reajuste de valor do lote (`250.00` para `280.00`) e alteração do status do ingresso (`Emitido` para `Utilizado`).

![CRUD - UPDATE de ponta a ponta](Imagens/9.png)

### 4. DELETE

Remoção em 12 etapas na ordem inversa das dependências de chave estrangeira (de `nota_fiscal`, `ingresso` e `compra` até `evento` e `organizador`), preservando a integridade referencial.

![CRUD - DELETE Parte 1 (Nota Fiscal, Ingresso e Compra)](Imagens/10.png)

![CRUD - DELETE Parte 2 (Cliente, Lote x Ambiente e Lote)](Imagens/11.png)

![CRUD - DELETE Parte 3 (Sessão, Evento x Ambiente, Ambiente e Evento x Organizador)](Imagens/12.png)

![CRUD - DELETE Parte 4 (Evento e Organizador)](Imagens/13.png)

## 📊 Relatórios SQL Implementados

Foram desenvolvidas **10 consultas analíticas** para responder a perguntas de negócio:

### Consultas 1 e 2 — Clientes e Contatos
1. **Idade e e-mail dos clientes de Franca:** Cálculo do atributo derivado `idade` com `EXTRACT(YEAR FROM AGE(c.data_nascimento))`.
2. **Contatos de clientes em Campinas:** Listagem de telefones e e-mails a partir das tabelas multivaloradas.

![Relatórios SQL - Consultas 1 e 2](Imagens/14.png)

### Consultas 3 e 4 — Compras e Faturamento
3. **Compras aprovadas com Nota Fiscal:** Validação do relacionamento `1:1` entre `compra` e `nota_fiscal`.
4. **Valor total por compra aprovada:** Cálculo do atributo derivado `valor_total` utilizando `SUM(l.valor)` e `GROUP BY`.

![Relatórios SQL - Consultas 3 e 4](Imagens/15.png)

### Consultas 5 e 6 — Eventos e Sessões
5. **Eventos em Minas Gerais (`MG`) e seus organizadores:** Consulta de relacionamento `N:N` via `evento_organizador`.
6. **Sessões do 2º semestre de 2026:** Filtro temporal para sessões a partir de `2026-07-01`.

![Relatórios SQL - Consultas 5 e 6](Imagens/16.png)

### Consultas 7 e 8 — Ambientes e Lotes Premium
7. **Ambientes de grande porte por evento:** Relacionamento `N:N` filtrando ambientes com capacidade `>= 2000`.
8. **Lotes premium:** Lotes de ingresso com valor acima de `R$ 300,00` e seus respectivos eventos.

![Relatórios SQL - Consultas 7 e 8](Imagens/17.png)

### Consultas 9 e 10 — Acessos VIP e Rastreamento de Ingressos
9. **Ambientes liberados por lotes Camarote ou VIP:** Relacionamento `N:N` com filtro `LIKE` em `lote_ingresso_ambiente`.
10. **Rastreamento de ingressos utilizados:** Junção de 5 tabelas (`ingresso`, `cliente`, `lote_ingresso`, `sessao` e `evento`) filtrando `status = 'Utilizado'`.

![Relatórios SQL - Consultas 9 e 10](Imagens/18.png)


## 👥 Autoria

Projeto desenvolvido para a disciplina de **Modelagem de Banco de Dados**.

* Gustavo Adriano Almeida Limeira
