# Development setup

## Prerequisites

Install the .NET SDK supported by the selected ABP release, Node.js version supported by the generated Angular workspace, Git, and PostgreSQL for local development. Confirm exact versions against the official ABP prerequisites and the generated `global.json`, project files, and Angular `package.json`.

Official references:
- [ABP CLI](https://abp.io/docs/latest/cli)
- [ABP prerequisites](https://abp.io/docs/latest/Prerequisites)
- [ABP Angular UI](https://abp.io/docs/latest/UI/Angular)

## Generate the official application template

The application source has not been generated yet. Use the ABP CLI's classic application template with Angular, EF Core, PostgreSQL, and multi-tenancy enabled. Do not select a modern React template because this product decision is Angular.

The ABP CLI supports Angular UI, EF Core, PostgreSQL, and multi-tenancy options. Follow the current CLI documentation for the exact command syntax for the installed CLI version, then commit the complete generated solution.

After generation:

1. Record the ABP package version, .NET target framework, EF Core version, Npgsql provider version, and Angular version.
2. Restore backend and frontend dependencies.
3. Configure a local PostgreSQL connection using user secrets or environment variables (never commit credentials).
4. Run the generated database migration/update procedure against a local development database.
5. Build the backend and Angular frontend.
6. Run the generated test projects.
7. Commit the verified generated baseline before adding custom CRM modules.

## Secrets and configuration

- Keep real connection strings, Meta app secrets, WhatsApp tokens, signing keys, and SMTP credentials out of Git.
- Use .NET user secrets for local development and environment variables or a secrets manager in hosted environments.
- Commit only sanitized example configuration files.

## Database safety

Never run migrations against production as part of a local development step. Review generated SQL, test migrations on a disposable database, and take a verified backup before production changes.

## Current status

This document is a setup plan. No generated ABP solution or build has been committed yet.
