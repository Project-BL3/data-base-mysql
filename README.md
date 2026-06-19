# Zeta Bank — Banco de Dados MySQL

> Script SQL de criação do banco de dados relacional do sistema bancário Zeta Bank. Define todas as tabelas, colunas, tipos, constraints e relacionamentos utilizados pela [API Back-end](https://github.com/Zeta-Bank/Api-Back-end).

---

## Índice

- [Sobre](#sobre)
- [Pré-requisitos](#pré-requisitos)
- [Como executar](#como-executar)
  - [Criando o usuário da aplicação](#criando-o-usuário-da-aplicação)
- [Diagrama de Relacionamentos](#diagrama-de-relacionamentos)
- [Observações e Pontos de Atenção](#-observações-e-pontos-de-atenção)
- [Integração com o Back-end](#integração-com-o-back-end)
---

## Sobre

Este repositório contém o arquivo `ZetaDataBase.sql`, responsável por criar e estruturar o banco de dados `zeta_data_base` utilizado pela aplicação Zeta Bank.

O script cria **3 tabelas** que modelam:
- Contas de usuários com saldo
- Chaves Pix vinculadas a usuários
- Histórico de transferências via Pix

> ⚠️ O script executa `DROP DATABASE IF EXISTS` antes de recriar o banco. Use com cuidado em ambientes que já possuam dados.

---

##  Pré-requisitos

- MySQL **8.0+** (ou compatível)
- Usuário com permissão para criar banco de dados e tabelas

---

##  Como executar

1. Abra o cliente MySQ
2. Conecte-se ao servidor (padrão: `localhost:3308` para este projeto)
3. Abra o arquivo `ZetaDataBase.sql`
4. Execute o script completo

### Criando o usuário da aplicação

O back-end espera o usuário `springstudent`. 
Você pode criar esse usuário ou usar o próprio, se escolher utilizar o próprio
será necessário mudar as variáveis de ambiente do back-end, explicado melhor no README do mesmo.

```sql
CREATE USER 'springstudent'@'localhost' IDENTIFIED BY 'springstudent';
GRANT ALL PRIVILEGES ON zeta_data_base.* TO 'springstudent'@'localhost';
FLUSH PRIVILEGES;
```

## Diagrama de Relacionamentos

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

---

## Integração com o Back-end

Este banco de dados é consumido pela API [Zeta-Bank/Api-Back-end](https://github.com/Zeta-Bank/Api-Back-end).

As configurações de conexão esperadas pelo back-end são:

```properties
spring.datasource.url=jdbc:mysql://localhost:3308/zeta_data_base
spring.datasource.username=springstudent
spring.datasource.password=springstudent
```


---

*Parte do trabalho Zeta Bank. Veja também: [Api-Back-end](https://github.com/Zeta-Bank/Api-Back-end).*
