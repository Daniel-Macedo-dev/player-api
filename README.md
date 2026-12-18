# player-api

API REST em Java e Spring Boot para gerenciar jogadores, com persistência no Amazon DynamoDB. A [pet-api](https://github.com/Daniel-Macedo-dev/pet-api) consome esta API para associar cada pet a um jogador.

## Stack

- Java 24
- Spring Boot 3.5.6 (Web)
- AWS SDK v2: DynamoDB Enhanced Client
- Lombok
- Maven (wrapper incluído) e Docker

## Estrutura

O projeto Maven fica na pasta `playerAPI/`. Pacote base: `com.daniel.player.playerAPI`.

- `controller`: `PlayerController`
- `business`: regras de negócio do CRUD
- `infrastructure/entities`: `Player` (`id`, `name`, `level`)
- `infrastructure/repository`: acesso à tabela `Players`
- `infrastructure/config`: `DynamoDbConfig` (região `sa-east-1`)
- `Swagger/openapi.yaml`: especificação OpenAPI escrita à mão, na raiz do repositório

## Como rodar

Requisitos: JDK 24, uma tabela DynamoDB chamada `Players` na região `sa-east-1` e credenciais AWS disponíveis para o SDK (por exemplo `AWS_ACCESS_KEY_ID` e `AWS_SECRET_ACCESS_KEY`). A aplicação não cria a tabela.

```bash
cd playerAPI
./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run
```

A API sobe em `http://localhost:8081` (`server.port=8081`).

Com Docker, dentro de `playerAPI/`:

```bash
docker build -t player-api .
docker run --rm -p 8081:8081 -e AWS_ACCESS_KEY_ID=... -e AWS_SECRET_ACCESS_KEY=... player-api
```

## Endpoints

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/player` | Cria um jogador |
| `GET` | `/player` | Lista os jogadores |
| `GET` | `/player/{id}` | Busca um jogador |
| `PUT` | `/player/{id}` | Substitui o jogador |
| `PATCH` | `/player/{id}` | Atualiza parte dos campos |
| `DELETE` | `/player/{id}` | Remove o jogador |

## Licença

MIT. Veja [LICENSE](LICENSE).
