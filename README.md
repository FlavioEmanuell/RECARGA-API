# Recarga API

API REST desenvolvida em Java com Quarkus para simular recargas digitais de celular e jogos.

O projeto foi desenvolvido como trabalho acadêmico utilizando conceitos de Clean Architecture, organização em camadas e boas práticas de desenvolvimento backend.

Para testes e consumo dos endpoints da API foi utilizado o Insomnia.

---

# Tecnologias utilizadas

- Java 17
- Quarkus
- Maven
- REST APIs
- Insomnia

---

# Arquitetura

O projeto segue princípios de Clean Architecture e separação de responsabilidades.

## Estrutura de pastas

```bash
src/main/java/com/fag
├── controllers
├── domain
│   ├── dto
│   ├── entities
│   ├── mappers
│   ├── repositories
│   └── usecases
├── infra
├── service
```

---

# Funcionalidades

- Recarga de créditos para celular
- Recarga para jogos digitais
- Processamento de requisições REST
- Organização em arquitetura limpa
- Serialização JSON

---

# Como executar o projeto

## Rodar aplicação

```bash
./mvnw quarkus:dev
```

A aplicação ficará disponível em:

```bash
http://localhost:8080
```

---

# Testes da API

Os endpoints foram testados utilizando o Insomnia.

---

# Build do projeto

```bash
./mvnw package
```

Executar aplicação:

```bash
java -jar target/quarkus-app/quarkus-run.jar
```

---

# Autor

## Flávio Leite
