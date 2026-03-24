# AllPhi.HoGent

AllPhi.HoGent is een .NET 8-oplossing voor het beheren van bestuurders, voertuigen en tankkaarten.
De oplossing bestaat uit een Blazor Server frontend, een REST API, een data-access laag met Entity Framework Core, testprojecten en twee kleine hulpprogramma's.

## Inhoud

- `AllPhi.HoGent.Blazor`: Blazor Server UI
- `AllPhi.HoGent.RestApi`: ASP.NET Core Web API met Swagger
- `AllPhi.HoGent.Datalake.Data`: EF Core context, modellen en stores
- `AllPhi.HoGent.Testing`: xUnit unit tests
- `DatabaseDataGenerator`: console tool die SQL-insertdata genereert
- `RegisterNumberGenerator`: console tool voor Belgische rijksregisternummers

## Vereisten

- .NET SDK 8.0+
- SQL Server (LocalDB of een SQL Server instance)
- Visual Studio 2022 of VS Code met C#-ondersteuning

## Oplossing openen

Vanuit de solution-map:

```powershell
dotnet restore
```

## Configuratie

### 1) Connection string instellen

Zet een geldige SQL Server connection string op volgende plaatsen:

- `AllPhi.HoGent.RestApi/appsettings.json` bij `ConnectionStrings:Development`
- `AllPhi.HoGent.Datalake.Data/appsettings.json` bij `ConnectionStrings:Development`

Voorbeeld:

```json
"ConnectionStrings": {
  "Development": "Server=(localdb)\\MSSQLLocalDB;Database=AllPhiHoGent;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"
}
```

### 2) API base URL controleren

In `AllPhi.HoGent.Blazor/appsettings.json` staat:

```json
"ApiBaseURL": "https://localhost:7004/"
```

Deze URL moet overeenkomen met de URL waarop de API draait.

## Database aanmaken/migraties

Als je database nog niet bestaat, voer dan migraties uit vanuit de solution-root:

```powershell
dotnet ef database update --project AllPhi.HoGent.Datalake.Data --startup-project AllPhi.HoGent.RestApi
```

Als `dotnet ef` niet beschikbaar is:

```powershell
dotnet tool install --global dotnet-ef
```

## Applicatie starten

### API starten

```powershell
dotnet run --project AllPhi.HoGent.RestApi
```

Standaard development URL:

- `https://localhost:7004`
- Swagger: `https://localhost:7004/swagger`

### Blazor frontend starten

In een tweede terminal:

```powershell
dotnet run --project AllPhi.HoGent.Blazor
```

Standaard development URL:

- `https://localhost:7239`

## Tests uitvoeren

```powershell
dotnet test AllPhi.HoGent.Testing
```

## Hulpprogramma's

### DatabaseDataGenerator

Genereert SQL `INSERT`-statements voor drivers, voertuigen, tankkaarten en brandstoftypes.

```powershell
dotnet run --project DatabaseDataGenerator
```

### RegisterNumberGenerator

Interactieve console tool om geldige rijksregisternummers te genereren/valideren op basis van geboortedatumdeel.

```powershell
dotnet run --project RegisterNumberGenerator
```

## Handige cleanup

Om alle `bin` en `obj` mappen te verwijderen:

```powershell
./RemoveBinObjFolders.bat
```

## Architectuur in het kort

- UI (`Blazor`) communiceert via `HttpClient` met de API.
- API gebruikt stores uit `AllPhi.HoGent.Datalake.Data`.
- Data-laag bevat EF Core context, modellen en repositories/stores.
- Testproject bevat unit tests op controllers en API-gedrag.

## Veelvoorkomende problemen

- `Api base URL not found.`: controleer `ApiBaseURL` in Blazor `appsettings.json`.
- Database connectiefout: controleer `ConnectionStrings:Development` in API en Datalake-project.
- CORS/protocol issues lokaal: gebruik dezelfde `https` URL's als in launch settings.
