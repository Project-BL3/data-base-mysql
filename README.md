# 🗄️ Zeta Bank — Banco de Dados MySQL

> Script SQL de criação do banco de dados relacional do sistema bancário Zeta Bank. Define todas as tabelas, colunas, tipos, constraints e relacionamentos utilizados pela [API Back-end](https://github.com/Zeta-Bank/Api-Back-end).

---

## 📋 Índice

- [Sobre](#-sobre)
- [Pré-requisitos](#-pré-requisitos)
- [Como executar](#-como-executar)
- [Estrutura do Banco](#-estrutura-do-banco)
  - [user\_table](#-user_table)
  - [pix\_key\_table](#-pix_key_table)
  - [transferencias\_pix\_table](#-transferencias_pix_table)
- [Diagrama de Relacionamentos](#-diagrama-de-relacionamentos)
- [Observações e Pontos de Atenção](#-observações-e-pontos-de-atenção)
- [Integração com o Back-end](#-integração-com-o-back-end)

---

## 📌 Sobre

Este repositório contém o arquivo `ZetaDataBase.sql`, responsável por criar e estruturar o banco de dados `zeta_data_base` utilizado pela aplicação Zeta Bank.

O script cria **3 tabelas** que modelam:
- Contas de usuários com saldo
- Chaves Pix vinculadas a usuários
- Histórico de transferências via Pix

> ⚠️ O script executa `DROP DATABASE IF EXISTS` antes de recriar o banco. Use com cuidado em ambientes que já possuam dados.

---

## 🛠 Pré-requisitos

- MySQL **8.0+** (ou compatível)
- Cliente MySQL: `mysql` CLI, MySQL Workbench, DBeaver, TablePlus, etc.
- Usuário com permissão para criar banco de dados e tabelas

---

## ▶️ Como executar

### Via terminal (MySQL CLI)

```bash
mysql -u root -p < ZetaDataBase.sql
```

### Via MySQL Workbench ou DBeaver

1. Abra o cliente MySQL de sua preferência
2. Conecte-se ao servidor (padrão: `localhost:3308` para este projeto)
3. Abra o arquivo `ZetaDataBase.sql`
4. Execute o script completo

### Criando o usuário da aplicação

O back-end espera o usuário `springstudent`. Crie-o após executar o script:

```sql
CREATE USER 'springstudent'@'localhost' IDENTIFIED BY 'springstudent';
GRANT ALL PRIVILEGES ON zeta_data_base.* TO 'springstudent'@'localhost';
FLUSH PRIVILEGES;
```

---

## 🏗 Estrutura do Banco

### 📁 `user_table`

Armazena os dados dos usuários (correntistas) do banco.

| Coluna | Tipo | Obrigatório | Único | Descrição |
|---|---|---|---|---|
| `id` | `INT` | ✅ | ✅ | Chave primária, auto incremento |
| `first_name` | `VARCHAR(45)` | ✅ | ❌ | Primeiro nome do usuário |
| `last_name` | `VARCHAR(45)` | ✅ | ❌ | Sobrenome do usuário |
| `email` | `VARCHAR(100)` | ✅ | ✅ | E-mail (único por conta) |
| `password` | `VARCHAR(255)` | ✅ | ❌ | Senha (campo para hash) |
| `cpf` | `CHAR(14)` | ✅ | ✅ | CPF no formato `000.000.000-00` |
| `money_amount` | `DECIMAL(15,2)` | ❌ | ❌ | Saldo atual. Default: `0.00` |

```sql
CREATE TABLE `user_table`(
    `id`           INT           NOT NULL AUTO_INCREMENT,
    `first_name`   VARCHAR(45)   NOT NULL,
    `last_name`    VARCHAR(45)   NOT NULL,
    `email`        VARCHAR(100)  NOT NULL UNIQUE,
    `password`     VARCHAR(255)  NOT NULL,
    `cpf`          CHAR(14)      NOT NULL UNIQUE,
    `money_amount` DECIMAL(15,2)          DEFAULT 0.00,
    PRIMARY KEY(`id`)
);
```

---

### 🔑 `pix_key_table`

Armazena as chaves Pix cadastradas, cada uma vinculada a um usuário.

| Coluna | Tipo | Obrigatório | Único | Descrição |
|---|---|---|---|---|
| `id` | `INT` | ✅ | ✅ | Chave primária, auto incremento |
| `id_user` | `INT` | ✅ | ❌ | FK → `user_table.id` |
| `key_pix` | `VARCHAR(55)` | ✅ | ✅ | Valor da chave Pix (e-mail ou UUID) |

```sql
CREATE TABLE `pix_key_table`(
    `id`      INT         NOT NULL AUTO_INCREMENT,
    `id_user` INT         NOT NULL,
    `key_pix` VARCHAR(55) NOT NULL UNIQUE,
    PRIMARY KEY(`id`),
    FOREIGN KEY (`id_user`) REFERENCES `user_table`(`id`)
);
```

> Um usuário pode ter **múltiplas chaves Pix**, mas cada chave é única no sistema.

---

### 💸 `transferencias_pix_table`

Registra o histórico de todas as transferências Pix realizadas entre usuários.

| Coluna | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | `INT` | ✅ | Chave primária, auto incremento |
| `id_remetente` | `INT` | ✅ | FK → `user_table.id` (quem enviou) |
| `id_destinatario` | `INT` | ✅ | FK → `user_table.id` (quem recebeu) |
| `id_key_destinatario` | `INT` | ✅ | FK → `pix_key_table.id` (chave Pix usada) |
| `money_amount` | `DECIMAL(15,2)` | ✅ | Valor transferido. Default: `0` |
| `created_at` | `DATETIME` | ✅ | Data/hora da transferência. Default: `CURRENT_TIMESTAMP` |

```sql
CREATE TABLE `transferencias_pix_table`(
    `id`                   INT           NOT NULL AUTO_INCREMENT,
    `id_remetente`         INT           NOT NULL,
    `id_destinatario`      INT           NOT NULL,
    `id_key_destinatario`  INT           NOT NULL,
    `money_amount`         DECIMAL(15,2) NOT NULL DEFAULT 0,
    `created_at`           DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY(`id`),
    FOREIGN KEY(`id_remetente`)        REFERENCES `user_table`(`id`),
    FOREIGN KEY(`id_destinatario`)     REFERENCES `user_table`(`id`),
    FOREIGN KEY(`id_key_destinatario`) REFERENCES `pix_key_table`(`id`)
);
```

---

## 🔗 Diagrama de Relacionamentos

```
┌─────────────────────┐          ┌──────────────────────┐
│     user_table      │          │    pix_key_table      │
├─────────────────────┤  1     N ├──────────────────────┤
│ PK id               │◄─────────│ FK id_user            │
│    first_name       │          │ PK id                 │
│    last_name        │          │    key_pix (UNIQUE)   │
│    email (UNIQUE)   │          └──────────────────────┘
│    password         │                      ▲
│    cpf (UNIQUE)     │                      │ 1
│    money_amount     │          ┌────────────────────────────────┐
└─────────────────────┘          │   transferencias_pix_table     │
          ▲                      ├────────────────────────────────┤
          │ 1 (remetente)        │ PK id                          │
          │ 1 (destinatario)  N  │ FK id_remetente                │
          └──────────────────────│ FK id_destinatario             │
                                 │ FK id_key_destinatario         │
                                 │    money_amount                │
                                 │    created_at                  │
                                 └────────────────────────────────┘
```

**Relacionamentos:**
- `user_table` → `pix_key_table`: **1 para N** — um usuário pode ter várias chaves Pix
- `user_table` → `transferencias_pix_table`: **1 para N** (duas vezes — como remetente e como destinatário)
- `pix_key_table` → `transferencias_pix_table`: **1 para N** — uma chave pode ser usada em várias transferências

---

## ⚠️ Observações e Pontos de Atenção

### Comportamento do DROP DATABASE
O script começa com `DROP DATABASE IF EXISTS zeta_data_base`, o que **apaga todos os dados existentes** antes de recriar o banco. Isso é intencional para um ambiente de desenvolvimento, mas deve ser removido ou protegido em produção.

### Constraints pendentes
O código fonte contém o comentário `/* constraint? Colocar dps */` na `pix_key_table`, indicando que regras adicionais de integridade (como `ON DELETE` / `ON UPDATE`) ainda podem ser necessárias.

### Deleção de chaves Pix
Há uma questão em aberto no código: `/* E se o usuário deletar a chave pix dps? */`. Atualmente não há política de `ON DELETE` definida nas foreign keys da `transferencias_pix_table`, o que pode causar erros de integridade referencial caso uma chave Pix seja removida após ter sido usada em transferências. Possíveis soluções:

```sql
-- Opção 1: impedir deleção da chave se houver transferências vinculadas
FOREIGN KEY(`id_key_destinatario`) REFERENCES `pix_key_table`(`id`) ON DELETE RESTRICT

-- Opção 2: manter o registro histórico mesmo após deleção (SET NULL)
`id_key_destinatario` INT NULL,
FOREIGN KEY(`id_key_destinatario`) REFERENCES `pix_key_table`(`id`) ON DELETE SET NULL
```

### Senha sem hash
O campo `password` em `user_table` é `VARCHAR(255)`, dimensionado para armazenar um hash (ex: bcrypt). Certifique-se de que a aplicação nunca salve senhas em texto puro.

### CPF
O tipo `CHAR(14)` assume o formato com máscara: `000.000.000-00`. Garanta que a validação e formatação do CPF seja feita na camada de aplicação antes da persistência.

---

## 🔌 Integração com o Back-end

Este banco de dados é consumido pela API [Zeta-Bank/Api-Back-end](https://github.com/Zeta-Bank/Api-Back-end).

As configurações de conexão esperadas pelo back-end são:

```properties
spring.datasource.url=jdbc:mysql://localhost:3308/zeta_data_base
spring.datasource.username=springstudent
spring.datasource.password=springstudent
```

> O JPA/Hibernate do back-end pode complementar a criação de tabelas via `spring.jpa.hibernate.ddl-auto`. Para usar exclusivamente este script SQL, configure `ddl-auto=validate` ou `ddl-auto=none`.

---

## 📁 Arquivos

| Arquivo | Descrição |
|---|---|
| `ZetaDataBase.sql` | Script completo de criação do banco de dados |

---

*Parte do ecossistema Zeta Bank. Veja também: [Api-Back-end](https://github.com/Zeta-Bank/Api-Back-end).*
