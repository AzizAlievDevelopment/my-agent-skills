---
name: dotnet-api
description: ASP.NET Core API rules - controllers, API versioning (v1 by default), Result to HTTP mapping, validation, Scalar/OpenAPI, .env configuration. Use when adding or changing endpoints or API setup in a .NET project.
---

# .NET API

Packages: `Asp.Versioning.Mvc`, `Asp.Versioning.Mvc.ApiExplorer`, `Asp.Versioning.OpenApi`, `Scalar.AspNetCore`, `Serilog.AspNetCore`, `DotNetEnv`.

## Controllers
- Thin: call a service and translate its `Result` to HTTP. No business logic, no `DbContext`.
- URL versioning `api/v{version}/...`, new controllers start at `1.0`.
- Pass `CancellationToken`; declare response types with `ProducesResponseType`.

```csharp
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
public abstract class ApiController : ControllerBase
{
    protected ActionResult Problem(Error error)
    {
        if (error is ValidationError validation)
        {
            foreach (var (field, messages) in validation.Errors)
                foreach (var message in messages)
                    ModelState.AddModelError(field, message);

            return ValidationProblem(ModelState);
        }

        var status = error.Type switch
        {
            ErrorType.Validation => StatusCodes.Status400BadRequest,
            ErrorType.Unauthorized => StatusCodes.Status401Unauthorized,
            ErrorType.NotFound => StatusCodes.Status404NotFound,
            ErrorType.Conflict => StatusCodes.Status409Conflict,
            _ => StatusCodes.Status500InternalServerError
        };

        return Problem(statusCode: status, title: error.Code, detail: error.Message);
    }
}

[ApiVersion("1.0")]
public sealed class ProductsController(IProductService products) : ApiController
{
    [HttpGet("{id:guid}")]
    [ProducesResponseType<ProductResponse>(StatusCodes.Status200OK)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetById(Guid id, CancellationToken ct)
    {
        var result = await products.GetByIdAsync(id, ct);
        return result.IsSuccess ? Ok(result.Value) : Problem(result.Error);
    }
}
```

## Errors and validation
- All errors are returned as ProblemDetails.
- FluentValidation runs in the application service and returns a `ValidationError`; it does not throw.
- Unhandled exceptions go to one `IExceptionHandler` that logs them and returns 500 without internal details.

## Program.cs

```csharp
Env.NoClobber().TraversePath().Load(); // before CreateBuilder; real environment variables win

var builder = WebApplication.CreateBuilder(args);

builder.Host.UseSerilog((context, logger) => logger
    .ReadFrom.Configuration(context.Configuration)
    .WriteTo.Console());

builder.Services
    .AddApplication()
    .AddInfrastructure(builder.Configuration);

builder.Services.AddControllers();
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();

builder.Services
    .AddApiVersioning(options =>
    {
        options.DefaultApiVersion = new ApiVersion(1, 0);
        options.ApiVersionReader = new UrlSegmentApiVersionReader();
        options.ReportApiVersions = true;
    })
    .AddMvc()
    .AddApiExplorer(options =>
    {
        options.GroupNameFormat = "'v'VVV";
        options.SubstituteApiVersionInUrl = true;
    })
    .AddOpenApi();

var app = builder.Build();

app.UseExceptionHandler();
app.UseSerilogRequestLogging();

app.MapControllers();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi().WithDocumentPerVersion();
    app.MapScalarApiReference(options =>
    {
        foreach (var description in app.DescribeApiVersions())
            options.AddDocument(description.GroupName);
    });
}

app.Run();
```

- Map controllers before OpenAPI and Scalar.
- OpenAPI and Scalar (`/scalar`) are exposed only in development unless asked otherwise.

## Configuration
- Values come from `.env` / environment variables and are read through `IConfiguration` or the Options pattern.
- Nested keys use `__`: `ConnectionStrings__Default`, `Jwt__Key`.
- Update `.env.example` with every new variable (see `env-config`).
