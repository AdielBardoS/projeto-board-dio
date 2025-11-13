# Board DIO - Projeto completo

Aplicação simples de _Board_ (notas/tarefas) construída com **Spring Boot**, pronta para rodar localmente.
Esta versão é feita do zero e inclui endpoints REST, persistência em H2 e instruções de execução.

## Estrutura
```
src/main/java/com/dio/board
├── BoardApplication.java
├── controller
│   └── BoardController.java
├── model
│   └── BoardNote.java
├── repository
│   └── BoardRepository.java
├── service
│   └── BoardService.java
└── exception
    └── ResourceNotFoundException.java
```

## Tecnologias
- Java 17
- Spring Boot 2.7.x
- Spring Data JPA
- H2 (in-memory)
- Maven

## Executando localmente

Pré-requisitos: JDK 17 e Maven instalados.

```bash
# Compile
mvn clean package

# Rodar com o plugin do Spring Boot
mvn spring-boot:run

# Ou executar o jar gerado
java -jar target/board-dio-1.0.0.jar
```

API base: `http://localhost:8080/api/boards`

### Endpoints
- `GET /api/boards` - lista todas as notas
- `GET /api/boards/{id}` - obtém nota por id
- `POST /api/boards` - cria nova nota (JSON: title, content)
- `PUT /api/boards/{id}` - atualiza nota
- `DELETE /api/boards/{id}` - remove nota

### H2 Console
Acesse `http://localhost:8080/h2-console`  
JDBC URL: `jdbc:h2:mem:boarddb`

---
Sinta-se à vontade para pedir alterações: adicionar DTOs, testes, autenticação ou montar um frontend.
