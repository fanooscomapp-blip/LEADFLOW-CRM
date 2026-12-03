# LeadFlow CRM

A multi-tenant SaaS CRM platform built with ABP Framework, ASP.NET Core, Angular, EF Core and PostgreSQL.

## Current foundation

This repository starts the LeadFlow CRM codebase from zero. The first milestone establishes the backend host, ABP module wiring, PostgreSQL DbContext, tenant-aware CRM domain entities, configuration templates, and architecture notes.

## Technology baseline

- .NET 11 / ABP Framework 11
- ASP.NET Core
- Entity Framework Core with PostgreSQL (Npgsql)
- Angular 22.1 frontend foundation (client workspace will be scaffolded with the ABP CLI)
- ABP multi-tenancy; shared database/schema as the initial deployment model
- Arabic and English localization planned from the first UI milestone
- Official Meta WhatsApp Business Cloud API integration planned as a separate module

## Repository layout

```
src/
  LeadFlow.HttpApi.Host/       ASP.NET Core + ABP host
  LeadFlow.Domain/             CRM domain entities
  LeadFlow.EntityFrameworkCore/ PostgreSQL persistence
  LeadFlow.Web/                Angular workspace placeholder and setup notes
docs/
  architecture.md
  development-setup.md
```

## Important

This is the initial source foundation, not a production-ready CRM release. Run the ABP CLI/template generation and build/test steps documented in `docs/development-setup.md` before deploying. Never commit real credentials or production connection strings.

## Getting started

See [Development Setup](docs/development-setup.md) and [Architecture](docs/architecture.md).
