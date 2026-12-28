# Busca vetorial - Spring Boot (Rinha de backend)

Solução em **Spring Boot 3 / Java 19** para a **Rinha de Backend**: uma API de cadastro de pessoas com busca textual, feita para aguentar teste de carga.

## Endpoints

- `POST /pessoas` — cria pessoa (nome, apelido único, nascimento, stack), valida os campos, salva no Postgres e cacheia no Redis
- `GET /pessoas/{id}` — busca por ID (Redis primeiro, fallback Postgres)
- `GET /pessoas?t=termo` — busca textual (full-text search do Postgres com `unaccent` + stemming de português, limite 50)
- `GET /contagem-pessoas` — total de pessoas

## Infra (docker-compose)

Dentro dos limites de 1.5 CPU / 1.5GB da Rinha:

- **Postgres 15** com coluna `search TSVECTOR` gerada + índice GIN
- **2 instâncias da API** atrás de um **Nginx** com proxy cache
- **Redis** como cache de leitura por ID
- Virtual threads, ZGC e `--enable-preview`

## Estrutura

- `src/main/java/com/example/demo/PessoaController.java` — endpoints e validação
- `src/main/java/com/example/demo/PessoaRepository.java` — acesso via JDBC direto (sem JPA)
- `src/main/java/com/example/demo/PessoaModel.java` — modelo de pessoa
- `db/v01_create_people.sql` — schema, extensão `unaccent` e função de busca
- `docker-compose.yml`, `nginx.conf` — infraestrutura

## Rodando

```sh
docker compose up --build
```

A API fica exposta em `http://localhost:9999`.
