# LeadFlow CRM

A new multi-tenant SaaS CRM platform being built from zero.

## Product decisions

- Backend: ASP.NET Core with ABP Framework
- Frontend: Angular
- Persistence: Entity Framework Core + PostgreSQL
- Architecture: Modular Monolith first; extract services only when scale requires it
- Tenancy: ABP multi-tenancy, initially shared database/schema with tenant isolation
- Languages: Arabic and English from the first UI milestone
- Messaging: official Meta WhatsApp Business Cloud API
- Deployment target: Linux, alongside (not replacing) the existing Node.js application

## Repository status

This repository has been initialized. The application source solution has **not yet been generated**. The next implementation step is to generate the official ABP Angular application template with PostgreSQL, then commit the complete generated solution and validate its build.

We will pin the ABP, .NET, Angular, and EF Core versions together based on the current official ABP template and supported runtime matrix. Do not assume versions from this README.

## Planned milestones

1. Generate and build the official ABP Angular + EF Core + PostgreSQL solution.
2. Configure multi-tenancy, localization, and the initial CRM domain.
3. Implement leads, contacts, accounts, activities, notes, tags, and pipeline management.
4. Add WhatsApp Cloud API integration, webhook processing, and conversation management.
5. Add Meta lead ingestion, automation, analytics, subscription plans, and tenant administration.
6. Prepare Linux deployment and CI/CD without disrupting existing applications.

## Security

Never commit real credentials, access tokens, private keys, production connection strings, or customer data. Use environment variables or a secrets manager for runtime configuration.

## Documentation

- [Architecture](docs/architecture.md)
- [Development setup](docs/development-setup.md)
