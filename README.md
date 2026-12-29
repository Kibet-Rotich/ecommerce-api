# Ecommerce API

ASP.NET Core product catalogue API with full CRUD operations, built with clean service abstractions and automated testing.

## Stack

- **ASP.NET Core** (.NET 10) with Controllers
- **Entity Framework Core** + SQLite
- **Service abstraction** (`IProductService` → `EfProductService` / `InMemoryProductService`)
- **xUnit** unit tests and **WebApplicationFactory** integration tests
- **GitHub Actions** CI on every push
- Scalar API docs, CORS, ProblemDetails, request-timing middleware

## Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/health` | Health check |
| GET | `/api/products` | List products (optional `?category=` and `?maxPrice=` filters) |
| GET | `/api/products/{id}` | Get product by ID |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/{id}` | Update a product |
| DELETE | `/api/products/{id}` | Delete a product |

## Running

```bash
cd src/EcommerceApi
dotnet run
```

API docs available at `/scalar/v1` in development.

## Testing

```bash
dotnet test
```

Runs unit tests (in-memory service) and integration tests (WebApplicationFactory with SQLite).

## Project Structure

```
Ecommerce.slnx
src/
  EcommerceApi/
    Controllers/ProductController.cs
    Models.cs
    IProductService.cs
    EfProductService.cs
    InMemoryProductService.cs
    AppDbContext.cs
    Program.cs
    Migrations/
tests/
  EcommerceApi.Tests/
    InMemoryProductServiceTests.cs
    ProductApiTests.cs
```
