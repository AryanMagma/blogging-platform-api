# Blogging Platform API

A REST API for a simple blogging platform. You can create, read, update and delete blog posts, each with a title, content, category and tags.

## Tech stack

- Java 21
- Spring Boot 3.3.2 (Web, Data JPA)
- MySQL 8.3 (runs in Docker)
- Flyway for database migrations
- springdoc-openapi (Swagger UI)
- Maven, Lombok

## Requirements

- [JDK 21](https://adoptium.net)
- [Maven 3](https://maven.apache.org)
- [Docker Desktop](https://www.docker.com/products/docker-desktop)

## Running locally

1. Start the MySQL database:

   ```
   docker compose up -d
   ```

2. Wait about 30 seconds for MySQL to finish starting, then run the app:

   ```
   mvn spring-boot:run
   ```

3. Open the API docs in your browser:

   - Swagger UI: http://localhost:8080/swagger-ui.html
   - OpenAPI JSON: http://localhost:8080/api-docs

To stop the app, press `Ctrl + C`. To stop the database, run `docker compose down`.

## Endpoints

| Method | Path          | Description               |
|--------|---------------|---------------------------|
| GET    | `/posts`      | List all posts            |
| GET    | `/posts/{id}` | Get a single post by id   |
| POST   | `/posts`      | Create a new post         |
| PUT    | `/posts/{id}` | Update an existing post   |
| DELETE | `/posts/{id}` | Delete a post             |

### Example request body (POST and PUT)

```json
{
  "title": "My first post",
  "content": "Hello world",
  "category": "Tech",
  "tags": ["java", "spring"]
}
```

## Known limitations

- Requesting or updating a post id that doesn't exist returns a 500 error instead of a 404.

## License

Released under the Apache License 2.0.
