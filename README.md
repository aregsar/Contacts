# README

## Creating a Minimal Solution

```bash
#create a new solution (creates a new .slnx format solution as of .NET 10)
dotnet new sln -n Contacts -o Contacts

#enter the solution directory
cd Contacts

#create src directory with a bare-bones template a minimal api project
dotnet new web -o src/Api/Contacts.Api

# Add the api project to the solution
dotnet sln Contacts.slnx add src/Api/Contacts.Api/Contacts.Api.csproj

# add a .NET specific .gitignore file in case you need to add the project to git
dotnet new gitignore

#add a readme for any project related notes
touch README.md
```

## Creating and adding a minimal test project

```bash
#create tests directory with a test project for the minimal api project
dotnet new xunit -o tests/Api/Contacts.Api.Tests

#add a reference from the test project to the minimal api project
dotnet add tests/Api/Contacts.Api.Tests/Contacts.Api.Tests.csproj reference src/Api/Contacts.Api/Contacts.Api.csproj

# Add the test project to the solution
dotnet sln Contacts.slnx add tests/Api/Contacts.Api.Tests/Contacts.Api.Tests.csproj
```

```bash
tree -L 3
```

## Adding packages

You can use your IDE to add nuget packages to specific projects in the solution or you can use the dotnet cli:

Add a package from the solution  directory:

```bash
dotnet package add Scalar.AspNetCore --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add Microsoft.AspNetCore.OpenApi --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add Azure.Extensions.AspNetCore.Configuration.Secrets --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add Azure.Identity --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add Microsoft.Extensions.Http.Diagnostics --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add Microsoft.Extensions.Http.Resilience --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add Microsoft.Extensions.ServiceDiscovery --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add OpenTelemetry.Exporter.OpenTelemetryProtocol --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add OpenTelemetry.Extensions.Hosting --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add OpenTelemetry.Instrumentation.AspNetCore --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add OpenTelemetry.Instrumentation.Http --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add OpenTelemetry.Instrumentation.Runtime --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add Microsoft.Extensions.Diagnostics.Enrichment --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add Microsoft.AspNetCore.Diagnostics.Middleware --project src/Api/Contacts.Api/Contacts.Api.csproj
###
dotnet package add Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add Microsoft.EntityFrameworkCore.Design --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add Microsoft.EntityFrameworkCore.Sqlite --project src/Api/Contacts.Api/Contacts.Api.csproj
dotnet package add Microsoft.AspNetCore.Authentication.JwtBearer --project src/Api/Contacts.Api/Contacts.Api.csproj
```

## Delete appsettings.Development.json

Delete `appsettings.Development.json` file since we will not use environment specific appsettings files.

```bash
rm src/Api/Contacts.Api/appsettings.Development.json
```

Instead we will use a copy of the single appsettings.json file in all environments except staging and production.

This copy of the appsettings.json file will contain all the same keys for all environments but some of those keys will have different values for each environment.

In staging and production we will not deploy the appsettings file and instead replace the settings in appsettings.json file with matching environment variables or Azure vault keys values.

So the same key will always exist in all environments but the values of some keys may be differet based on the environment.

The content of appsettings.json:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

## Launchsettings.json

Open the `src/Api/Contacts.Api/Properties/launchsettings.json` file:

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5284",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "https": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "https://localhost:7106;http://localhost:5284",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

Remove the https section as our services will be running behind a loadbalancer proxy or API Gateway that will handle SSL termination so that our API does not need to handle that.

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5284",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

When we run the project the values with the `http` profile (which will be the default since we only have one profile) the profile will specify the application URL for accessing the API and the ASP.NET environment the application will be running in.

# Add .http files for manual testing

```bash
mkdir src/Api/Contacts.Api/Client

touch src/Api/Contacts.Api/Client/Contacts.http
```

```http
@baseUrl = http://localhost:5083

### Get all dishes
GET {{baseUrl}}/
Accept: application/json
```

Note the base URL is the one specified as the "applicationUrl" property of the launch profile in Launchsettings.json

If you change this value in Launchsettings, be sure to update your .http file as well.

## Add an integration test

Expose the Program class: By default, the compiled Program class in a top-level project is internal. You must explicitly expose it to your test assembly. Add this line to your main API project's .csproj file:

```xml
<ItemGroup>
  <InternalsVisibleTo Include="YourTestProjectName" />
</ItemGroup>
```

or can add `xxx` to the end of Program.cs file

delete `UnitTest1.cs` file that was automatically generated by the test project template when we added the xunit test project to the solution.

then add the `TestWebApplicationFactory.cs` base test class file and the `RootEndpointTests.cs` file that will test our only endpoint currently in the project which is the root slash endppoint.

First we need to make a few changes that will make testing and debugging easier for our endpoints.
Replace:

```csharp
app.MapGet("/", () => "Hello World!");
```

with:

//TODO: add using statement for typed results

```csharp
app.MapGet("/", Ok<string> (ILogger<Program> logger) =>
{
    logger.LogInformation("logging hello world");
    return TypedResults.Ok("Hello World!");
});
```

WE have done a few things here:

- We switched to using strongly typed TypedResults.
- We added the `OK<string>` tyoed result as the return type.
- We added the `TypedResults.Ok` call to wrap the hello world string in a `Ok<string>` type.
- We injected a ILogger<> interface so we can utilize a scoped logger from our endpoint lambda.

## Update appsettings.json

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4317",
  "OTEL_SERVICE_NAME": "my-minimal-api-local",
  "AllowedHosts": "*"
}
```
