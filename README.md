# API Simples em Java com Spring Boot

Esta é uma API REST simples para gerenciamento de produtos, criada com Java 21 e Spring Boot.

## Tecnologias Utilizadas
- Java 21
- Spring Boot 3.x
- Gradle (Gerenciador de dependências)

## Como Executar

1. Certifique-se de ter o Java 21 instalado.
2. No diretório raiz do projeto, execute:
   ```bash
   ./gradlew bootRun
   ```
3. A API estará disponível em `http://localhost:8080`.

## Endpoints

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/products` | Lista todos os produtos |
| GET | `/api/products/{id}` | Obtém um produto por ID |
| POST | `/api/products` | Cria um novo produto |
| DELETE | `/api/products/{id}` | Remove um produto |

### Exemplo de POST
```json
{
  "name": "Teclado Mecânico",
  "price": 350.0
}
```
