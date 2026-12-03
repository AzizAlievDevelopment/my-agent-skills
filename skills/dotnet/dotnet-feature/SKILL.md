---
name: dotnet-feature
description: Step-by-step order for adding a feature (entity, service, endpoint) across Clean Architecture layers in .NET. Use when implementing a new feature or CRUD in a .NET project.
---

# .NET Feature

First find a similar feature in the project and repeat its structure and naming.

Layer rules: `dotnet-architecture`. Data access: `dotnet-efcore`. Endpoints: `dotnet-api`.

## Order

### 1. Domain: entity and errors
Private setters, creation through a factory that returns `Result`.

```csharp
public sealed class Product : Entity<Guid>
{
    private Product() { }

    public string Name { get; private set; } = null!;
    public decimal Price { get; private set; }

    public static Result<Product> Create(string name, decimal price)
    {
        if (price <= 0)
            return ProductErrors.InvalidPrice;

        return new Product { Id = Guid.CreateVersion7(), Name = name, Price = price };
    }
}

public static class ProductErrors
{
    public static readonly Error InvalidPrice =
        new("product.invalid_price", "Price must be positive.", ErrorType.Validation);

    public static readonly Error NameTaken =
        new("product.name_taken", "A product with this name already exists.", ErrorType.Conflict);

    public static Error NotFound(Guid id) =>
        new("product.not_found", $"Product {id} was not found.", ErrorType.NotFound);
}
```

### 2. Domain: repository interface

```csharp
public interface IProductRepository : IRepository<Product, Guid>
{
    Task<bool> ExistsByNameAsync(string name, CancellationToken ct);
}
```

### 3. Infrastructure
Configuration, repository, DI registration, migration (see `dotnet-efcore`).

### 4. Application: contracts, validator, mapping

```csharp
public sealed record CreateProductRequest(string Name, decimal Price);
public sealed record ProductResponse(Guid Id, string Name, decimal Price);

internal sealed class CreateProductValidator : AbstractValidator<CreateProductRequest>
{
    public CreateProductValidator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(200);
        RuleFor(x => x.Price).GreaterThan(0);
    }
}

internal sealed class ProductMapping : IRegister
{
    public void Register(TypeAdapterConfig config) =>
        config.NewConfig<Product, ProductResponse>();
}
```

Never expose entities from the API.

### 5. Application: service
`IProductService` plus an implementation: validate → check rules → domain → repository → save → map.

```csharp
internal sealed class ProductService(
    IProductRepository products,
    IUnitOfWork unitOfWork,
    IValidator<CreateProductRequest> validator,
    IMapper mapper) : IProductService
{
    public async Task<Result<ProductResponse>> CreateAsync(CreateProductRequest request, CancellationToken ct)
    {
        var validation = await validator.ValidateAsync(request, ct);
        if (!validation.IsValid)
            return new ValidationError(validation.ToDictionary());

        if (await products.ExistsByNameAsync(request.Name, ct))
            return ProductErrors.NameTaken;

        var product = Product.Create(request.Name, request.Price);
        if (product.IsFailure)
            return product.Error;

        products.Add(product.Value);
        await unitOfWork.SaveChangesAsync(ct);

        return mapper.Map<ProductResponse>(product.Value);
    }
}
```

### 6. Application: registration
`Mapster.DependencyInjection` provides `ServiceMapper`. `includeInternalTypes` is required for `internal` validators.

```csharp
var assembly = Assembly.GetExecutingAssembly();

var mapping = new TypeAdapterConfig();
mapping.Scan(assembly);
services.AddSingleton(mapping);
services.AddScoped<IMapper, ServiceMapper>();

services.AddValidatorsFromAssembly(assembly, includeInternalTypes: true);
services.AddScoped<IProductService, ProductService>();
```

### 7. Api
Controller for version 1 (see `dotnet-api`).

### 8. Verify
`dotnet build`, `dotnet test` if there are tests, then call the endpoint. Say what you did not verify.
