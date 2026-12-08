# StudyFlow API

API REST para gerenciamento de materias de estudo para concursos publicos.

## Tecnologias

- Java 17
- Spring Boot 3
- Maven
- Spring Web
- Spring Data JPA
- H2 Database
- Bean Validation
- JUnit 5

## Executar

```powershell
mvn spring-boot:run
```

A API sera iniciada em `http://localhost:8080`.

O console do banco H2 fica em `http://localhost:8080/h2-console`.

Dados de acesso H2:

- JDBC URL: `jdbc:h2:mem:studyflow`
- Usuario: `sa`
- Senha: vazia

Esta primeira etapa contem apenas a estrutura inicial do projeto. Os endpoints serao implementados na etapa seguinte, com autorizacao previa.
