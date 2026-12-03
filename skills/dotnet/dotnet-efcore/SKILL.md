---
name: dotnet-efcore
description: EF Core rules with PostgreSQL - DbContext, IEntityTypeConfiguration, snake_case naming, repositories, Unit of Work, migrations. Use when changing the database model, data access or migrations in a .NET project.
---

# .NET EF Core

Packages: `Npgsql.EntityFrameworkCore.PostgreSQL`, `EFCore.NamingConventions`; `Microsoft.EntityFrameworkCore.Design` in the startup project. Use the major version matching the target framework.

## Naming
All database names are snake_case through `UseSnakeCaseNamingConvention()`. Do not set table or column names by hand unless mapping an existing schema.

```csharp
var connectionString = configuration.GetConnectionString("Default")
    ?? throw new InvalidOperationException("ConnectionStrings__Default is not set.");

services.AddDbContext<AppDbContext>(options => options
    .UseNpgsql(connectionString)
    .UseSnakeCaseNamingConvention());

services.AddScoped<IUnitOfWork>(sp => sp.GetRequiredService<AppDbContext>());
services.AddScoped<IProductRepository, ProductRepository>();
```

The connection string comes from the environment (`.env`), not from `appsettings`.

## DbContext and configurations
- Mapping lives only in `IEntityTypeConfiguration<T>`; no data annotations in Domain.
- State keys, string lengths, required fields, precision, indexes, relationships and `DeleteBehavior` explicitly.

```csharp
internal sealed class AppDbContext(DbContextOptions<AppDbContext> options)
    : DbContext(options), IUnitOfWork
{
    public DbSet<Product> Products => Set<Product>();

    protected override void OnModelCreating(ModelBuilder modelBuilder) =>
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
}

internal sealed class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        builder.HasKey(x => x.Id);
        builder.Property(x => x.Id).ValueGeneratedNever();
        builder.Property(x => x.Name).HasMaxLength(200).IsRequired();
        builder.Property(x => x.Price).HasPrecision(18, 2);
        builder.HasIndex(x => x.Name).IsUnique();
    }
}
```

## Repository and Unit of Work
- Interfaces: `IRepository<TEntity, TId>` in Domain, `IUnitOfWork` in Application.
- Generic base repository plus specific methods in the concrete one.
- Do not return `IQueryable` from repositories.
- Repositories never call `SaveChangesAsync`; the service saves once per operation. Add transactions to the unit of work only when one save is not enough.
- Read-only queries: `AsNoTracking()`, projections for lists, always paginate.

```csharp
public interface IRepository<TEntity, TId>
    where TEntity : Entity<TId>
    where TId : notnull
{
    Task<TEntity?> GetByIdAsync(TId id, CancellationToken ct);
    void Add(TEntity entity);
    void Remove(TEntity entity);
}

public interface IUnitOfWork
{
    Task<int> SaveChangesAsync(CancellationToken ct);
}

internal abstract class Repository<TEntity, TId>(AppDbContext context) : IRepository<TEntity, TId>
    where TEntity : Entity<TId>
    where TId : notnull
{
    protected DbSet<TEntity> Set => context.Set<TEntity>();

    public Task<TEntity?> GetByIdAsync(TId id, CancellationToken ct) =>
        Set.FirstOrDefaultAsync(x => x.Id.Equals(id), ct);

    public void Add(TEntity entity) => Set.Add(entity);

    public void Remove(TEntity entity) => Set.Remove(entity);
}

internal sealed class ProductRepository(AppDbContext context)
    : Repository<Product, Guid>(context), IProductRepository
{
    public Task<bool> ExistsByNameAsync(string name, CancellationToken ct) =>
        Set.AnyAsync(x => x.Name == name, ct);
}
```

## Migrations

```bash
dotnet ef migrations add <Name> -p <Infrastructure project> -s <Api project> -o Persistence/Migrations
dotnet ef database update -p <Infrastructure project> -s <Api project>
```

- Give migrations meaningful names and review the generated code, especially drops and renames.
- Never edit or remove a migration that was already applied to a shared database; add a new one.
- Apply migrations automatically at startup only in development.
- Run `database update` only against a local database unless the user asks otherwise.
