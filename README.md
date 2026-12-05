# Online Store

[![Build](https://github.com/eng-Youssef-sva/Online-Store/actions/workflows/build.yml/badge.svg)](https://github.com/eng-Youssef-sva/Online-Store/actions/workflows/build.yml)
[![GitHub stars](https://img.shields.io/github/stars/eng-Youssef-sva/Online-Store?style=flat-square)](https://github.com/eng-Youssef-sva/Online-Store/stargazers)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)

A C# and Entity Framework Core learning project with an online-store data model and LINQ query examples for customers, products, orders, order items, and reviews.

## Features

- Store domain entities and EF Core migrations
- LINQ examples for filtering, grouping, totals, and relationships
- Console-based query runner

## Requirements

- .NET 10 SDK
- SQL Server (LocalDB, Express, or a full SQL Server instance)

## Run locally

```powershell
dotnet restore "Online Store.slnx"
dotnet build "Online Store.slnx" --configuration Release
dotnet run --project "Online Store.csproj"
```

The query examples expect the database to contain data. Import or seed records before running the console program.

### Database

The database context uses a local SQL Server connection string in `DataAccess/ApplicationDbContext.cs`. Update it for your SQL Server instance before applying migrations or running queries.

## Project structure

```text
DataAccess/
Enums/
Design-Prototype/
Migrations/
Models/
Online Store.csproj
Online Store.slnx
Program.cs
README.md
```

## Contributing

Issues and pull requests are welcome. Please describe the change and include steps to reproduce or verify it.
