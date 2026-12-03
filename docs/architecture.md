# Architecture

## Initial architectural choice

Start with a **layered modular monolith**. This keeps the first release straightforward to develop and deploy while preserving clear module boundaries. Do not introduce microservices, Kubernetes, message brokers, or distributed infrastructure until a measured requirement justifies them.

## Logical modules

- **Platform**: tenants, tenant administration, subscription plans, feature entitlements, usage.
- **CRM**: leads, contacts, companies/accounts, sources, tags, notes, activities, custom fields.
- **Sales**: pipelines, stages, opportunities, stage history, tasks, reminders.
- **Conversations**: WhatsApp accounts, phone numbers, conversations, messages, assignments, templates, delivery events.
- **Integrations**: Meta lead forms, external lead ingestion, webhook receipts, sync logs.
- **Automation**: event triggers, conditions, actions, execution history.
- **Analytics**: operational dashboards and tenant-scoped reports.

These are logical boundaries first. They do not all need separate deployable projects.

## Tenant isolation

Use ABP's multi-tenancy facilities. The first deployment model is a shared PostgreSQL database and schema with tenant-aware entities and ABP data filters. Every query, background job, webhook, cache key, file path, and SignalR group that contains tenant data must preserve tenant context.

Never trust a tenant identifier supplied by an unauthenticated client or external webhook. Resolve it from a verified integration mapping or authenticated host context. Add database constraints and tests that prevent relationships across tenants.

A future database-per-tenant option can be evaluated for enterprise customers without changing the default architecture.

## External webhooks

1. Verify the provider signature and request authenticity.
2. Resolve the owning tenant using a persisted integration mapping.
3. Persist the inbound event with a provider event ID and idempotency key.
4. Return a successful response quickly after durable receipt.
5. Process asynchronously with retries and observable failure states.
6. Update CRM records and notify connected clients only after successful processing.

Never store access tokens in logs. Encrypt integration secrets at rest and keep them out of source control.

## Persistence

Use EF Core with Npgsql/PostgreSQL. Use explicit tenant-aware indexes and unique constraints. Database migrations must be reviewed, tested against a disposable development database, and backed up before production application.

## Localization

Ship Arabic and English resources from the first user-facing milestone. Verify right-to-left layout, date/time formatting, number formatting, validation messages, and generated Angular component behavior.

## Deployment

The target is Linux. Deploy the CRM as a separate application/service behind the existing reverse proxy. Do not overwrite or stop the existing Node.js application. Actual ports, service names, paths, and proxy configuration must be discovered on the server before deployment scripts are authored.
