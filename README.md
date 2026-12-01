# Scriptum · Backend

API REST do **Scriptum**, um app de notas com tags e busca. Ela cuida do cadastro com verificação por e-mail, do login com JWT e do CRUD de notas e tags. O frontend fica em [scriptum-frontend](https://github.com/dudaclw/scriptum-frontend).

**🔗 [scriptum-self.vercel.app](https://scriptum-self.vercel.app)** (app no ar)

![Tela inicial do Scriptum](docs/screenshot.png)

Projeto em grupo: Giovane Comelli, Rafael Gonçalves, Eduarda Kacprzak, Giullia Vilanova e Maria Eduarda Kolitski.

## Stack

Java 21 · Spring Boot 3.4 (Web, Security, Data JPA, Validation, Mail) · PostgreSQL · JWT · springdoc/OpenAPI · Docker · GitHub Actions (testes unitários, de integração e de sistema)

## Endpoints

| Recurso | Base | Exemplos |
|---|---|---|
| Auth | `/api/auth` | `POST /register`, `POST /login`, `GET /verify-email`, `POST /resend-verification` |
| Usuários | `/api/users` | `GET /me`, `PUT /{id}`, `DELETE /{id}` |
| Notas | `/api/notes` | CRUD, `GET /search/title`, `GET /search/content`, `GET /tag/{tagId}` |
| Tags | `/api/tags` | CRUD |

## Rodando localmente

```bash
docker compose up -d   # Postgres
./mvnw spring-boot:run
```

Com a API rodando, a documentação Swagger fica em `/swagger-ui.html`.
