# Fórum API - Desafio Alura

Este é um projeto de API REST para gerenciamento de tópicos, parte do desafio da Alura.

## Tecnologias utilizadas
- Java 17
- Spring Boot
- Spring Security com JWT
- H2 Database (em memória)
- Lombok

## Como rodar o projeto

1. Clone este repositório
2. Navegue até a pasta do projeto
3. Execute: `./mvnw spring-boot:run` ou abra no IntelliJ/VSCode

## Dados para login

- **Email:** admin@alura.com.br
- **Senha:** 123456

*(Senha criptografada com BCrypt já incluída no `data.sql`)*

## Endpoints principais

- `POST /login` → autenticação (token JWT)
- `GET /topicos` → listar tópicos
- `POST /topicos` → criar tópico (autenticado)
- `PUT /topicos/{id}` → atualizar tópico
- `DELETE /topicos/{id}` → deletar tópico

## Observações

- O banco de dados é apagado toda vez que reiniciar (H2 em memória).
- Acesse o H2 console em: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:forumdb`
