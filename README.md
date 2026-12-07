# Testes automatizados de API com Rest Assured

Este projeto demonstra a automação de testes para a API pública **Restful Booker** usando Java, JUnit 5 e Rest Assured.

Os testes verificam operações de consulta e criação de reservas, validando status HTTP, conteúdo das respostas, tempo de resposta e formato dos dados por meio de JSON Schema.

## Cenários cobertos

- Consulta de todas as reservas: espera uma resposta HTTP `200`.
- Consulta de reservas pelo primeiro nome: verifica HTTP `200`, conteúdo JSON e presença de resultados.
- Criação de uma reserva com dados válidos gerados pelo Java Faker:
  - envia o payload em JSON;
  - espera uma resposta HTTP `200`;
  - valida o conteúdo JSON;
  - exige um tempo de resposta inferior a 2 segundos.

Os dados das reservas são montados a partir das entidades `Booking`, `BookingDates` e `User`.

## Tecnologias utilizadas

- Java 8
- Maven
- JUnit 5
- Rest Assured
- Hamcrest
- Java Faker
- JSON Schema Validator
- Allure Report

## Estrutura do projeto

```text
src
├── main/java/Entities
│   ├── Booking.java
│   ├── BookingDates.java
│   └── User.java
└── test
    ├── java/BookingTests.java
    └── resources
        ├── createBookingRequestSchema.json
        └── createBookingResponseSchema.json
```

## Pré-requisitos

- JDK 8 ou superior
- Maven
- Conexão com a internet para acessar a API:
  `https://restful-booker.herokuapp.com`

## Como executar os testes

Na raiz do projeto, execute:

```bash
mvn test
```

Durante a execução, as requisições e respostas são exibidas no console quando há falha de validação. Os filtros também registram requisições, respostas e erros.

Os resultados do Allure são gravados em:

```text
target/allure-results
```

Para gerar e abrir o relatório Allure:

```bash
mvn allure:serve
```