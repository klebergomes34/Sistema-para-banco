# Sistema para Banco

API RESTful em Java para sistema de banco, com cadastro de usuários, contas, cartões, funcionalidades e notícias. Projeto de estudo desenvolvido com Spring Boot.

## 🛠️ Principais tecnologias

- **Java 17**
- **Spring Boot 3.1.2**
- **Spring Data JPA** — camada de acesso a dados com bancos SQL
- **OpenAPI (Swagger)** — documentação da API com springdoc-openapi 2.1.0
- **H2 e PostgreSQL** — banco em memória para desenvolvimento e PostgreSQL em produção
- **Gradle** — build do projeto
- **JUnit** — testes

## 📁 Estrutura do projeto

```
src/main/java/me/dio/
├── Application.java   # ponto de entrada da aplicação
├── controller/        # endpoints REST
├── domain/            # entidades do domínio (User, Account, Feature, Card, News)
└── service/           # regras de negócio
```

## 📖 Diagrama de classes (domínio da API)

```mermaid
classDiagram
  class User {
    -String name
    -Account account
    -Feature[] features
    -Card card
    -News[] news
  }

  class Account {
    -String number
    -String agency
    -Number balance
    -Number limit
  }

  class Feature {
    -String icon
    -String description
  }

  class Card {
    -String number
    -Number limit
  }

  class News {
    -String icon
    -String description
  }

  User "1" *-- "1" Account
  User "1" *-- "N" Feature
  User "1" *-- "1" Card
  User "1" *-- "N" News
```

## ▶️ Como rodar o projeto

```bash
git clone https://github.com/klebergomes34/Sistema-para-banco.git
cd Sistema-para-banco
./gradlew bootRun
```

A API fica disponível em `http://localhost:8080` e a documentação Swagger em `http://localhost:8080/swagger-ui.html`.

## ☁️ Deploy

O projeto inclui um `Procfile` para deploy na Railway, com suporte a bancos de dados como serviço e pipelines de CI/CD.
