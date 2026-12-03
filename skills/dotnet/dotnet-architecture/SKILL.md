---
name: dotnet-architecture
description: Clean Architecture rules for .NET solutions - layers, dependencies, DI, Result pattern, base classes. Use when creating or changing the structure, services or shared abstractions of a .NET project.
---

# .NET Architecture

The conventions of the existing project come first. These rules apply to new projects and where the project has no convention.

Related skills: `dotnet-feature`, `dotnet-efcore`, `dotnet-api`.

## Stack
.NET 10, Clean Architecture, application services (no MediatR/CQRS), controllers, own `Result`, FluentValidation, Mapster, EF Core with PostgreSQL, Serilog, Scalar, `.env`.

Match package major versions to the target framework: on `net10.0` use 10.x of `Microsoft.*`, EF Core, Npgsql and EFCore.NamingConventions. The latest version may not support it.

## Layers

| Project | References | Contains |
|---------|------------|----------|
| `Domain` | nothing | entities, value objects, `Result`/`Error`, domain errors, repository interfaces |
| `Application` | Domain | service interfaces and implementations, DTOs, validators, mappings, `IUnitOfWork` and other abstractions |
| `Infrastructure` | Application, Domain | `DbContext`, configurations, repositories, external services |
| `Api` | Application, Infrastructure | controllers, middleware, `Program.cs` |

- Domain and Application never reference EF Core or ASP.NET Core.
- Api uses Infrastructure only to register dependencies.

## Abstractions and DI
- Depend on interfaces, not implementations. Implementations are `internal sealed` where possible.
- Add base classes and generics where they remove real duplication, not for possible future use.
- Each layer registers itself in `DependencyInjection.cs`: `AddApplication()`, `AddInfrastructure(IConfiguration)`.
- Constructor injection (primary constructors). No service locator.
- `DbContext`, repositories, unit of work and services are Scoped.

```csharp
public abstract class Entity<TId> where TId : notnull
{
    public TId Id { get; protected init; } = default!;
}
```

## Result instead of throw
- Expected failures (validation, not found, conflict) return `Result` / `Result<T>`.
- Exceptions are only for truly unexpected situations.
- Errors are declared in one place per entity, e.g. `ProductErrors`.

```csharp
public enum ErrorType { Failure, Validation, NotFound, Conflict, Unauthorized }

public record Error(string Code, string Message, ErrorType Type)
{
    public static readonly Error None = new(string.Empty, string.Empty, ErrorType.Failure);
}

public sealed record ValidationError(IDictionary<string, string[]> Errors)
    : Error("validation", "One or more validation errors occurred.", ErrorType.Validation);

public class Result
{
    protected Result(bool isSuccess, Error error)
    {
        IsSuccess = isSuccess;
        Error = error;
    }

    public bool IsSuccess { get; }
    public bool IsFailure => !IsSuccess;
    public Error Error { get; }

    public static Result Success() => new(true, Error.None);
    public static Result Failure(Error error) => new(false, error);

    public static implicit operator Result(Error error) => Failure(error);
}

public sealed class Result<T> : Result
{
    private readonly T? _value;

    private Result(T? value, bool isSuccess, Error error) : base(isSuccess, error) => _value = value;

    public T Value => IsSuccess
        ? _value!
        : throw new InvalidOperationException("A failed result has no value.");

    public static implicit operator Result<T>(T value) => new(value, true, Error.None);
    public static implicit operator Result<T>(Error error) => new(default, false, error);
}
```

C# does not apply implicit conversions from interface types. For `Result<T>` where `T` is an interface, use a concrete type or add a factory method.

## General
- `async` all the way, pass `CancellationToken` down.
- Nullable enabled, file-scoped namespaces.
- Log through `ILogger<T>`; Serilog is only the provider.
- No secrets in code or `appsettings`.
