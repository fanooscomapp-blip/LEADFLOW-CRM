# WhatsApp Business App Coexistence

## Product requirement

LeadFlow CRM must support the official Meta WhatsApp Business Platform onboarding path for existing WhatsApp Business app numbers using **WhatsApp Business App Coexistence**.

The intended customer experience is to connect an eligible existing WhatsApp Business app number to the Cloud API while continuing to use the WhatsApp Business mobile app on that same number. Do not present ordinary Cloud API phone-number registration as equivalent to Coexistence.

Official Meta overview: https://developers.facebook.com/documentation/business-messaging/whatsapp/overview

## Onboarding approach

1. A tenant admin chooses **Connect existing WhatsApp Business app** in LeadFlow.
2. LeadFlow starts Meta's current Embedded Signup flow with the Coexistence-capable configuration approved for the app.
3. The business owner authenticates with Meta and completes the confirmation steps in the WhatsApp Business mobile app.
4. The Meta callback and webhook events are validated and associated with the correct LeadFlow tenant.
5. LeadFlow stores the WABA ID, phone number ID, display phone number, business identifiers, granted scopes, connection state and token reference securely.
6. The UI shows clear states: Not connected, Setup in progress, Connected (Coexistence), Action required, Disconnected, and Error.

The exact Embedded Signup version, configuration ID, scopes, permissions, eligibility rules and available regions must be verified against the Meta app dashboard and current Meta documentation before implementation and release. Do not hardcode assumptions about regional eligibility.

## Architecture requirements

- Keep WhatsApp integration in an isolated application module; do not couple it to CRM Lead or Conversation domain entities.
- Model connection mode explicitly: CloudApi vs BusinessAppCoexistence.
- Support multiple WhatsApp business connections per tenant subject to plan limits and Meta rules.
- Resolve tenant ownership using a server-side, verified onboarding state. Never trust a tenant ID supplied by a webhook payload or browser.
- Verify Meta webhook signatures; validate subscription/object; persist raw event metadata safely; process asynchronously and idempotently.
- Handle standard inbound messages, message status updates, and Coexistence app-originated message echoes (including the smb_message_echoes event where provided by Meta).
- Keep app-originated and API-originated messages distinguishable in the conversation timeline, with source metadata and timestamps.
- Prevent echo loops: a message received as an app echo must never be sent back to WhatsApp as a new outbound message.
- Reconcile contacts, conversations and message history only to the extent supported by the current Meta Coexistence APIs and the customer's consent/settings.
- Store access tokens encrypted at rest; never log tokens, verification codes, app secrets, or full authorization headers.
- Implement token expiry/revocation handling, disconnect flow, webhook retries, deduplication and audit logs.
- Use Meta-approved templates and enforce the applicable customer-service window and messaging policies for API-originated outbound messages.
- Clearly disclose that Coexistence eligibility and supported capabilities are determined by Meta and may vary by market, account and rollout.

## Suggested domain model

- WhatsAppConnection: TenantId, Mode, WabaId, PhoneNumberId, DisplayPhoneNumber, BusinessId, Status, ConnectedAt, DisconnectedAt.
- WhatsAppCredential: ConnectionId, EncryptedAccessToken, TokenExpiresAt, GrantedScopes, RotatedAt.
- WhatsAppWebhookEvent: ProviderEventId, ConnectionId, EventType, ReceivedAt, ProcessingStatus, PayloadHash, ErrorCode.
- WhatsAppConversation: ConnectionId, CustomerWaId, LastMessageAt, AssignmentId, Status.
- WhatsAppMessage: ConversationId, ProviderMessageId, Direction, Origin (Api/App), MessageType, Text, SentAt, DeliveryStatus, ContextMessageId.
- WhatsAppTemplate: ConnectionId, ProviderTemplateId, Name, Language, Category, Status.

All tenant-owned entities must implement ABP tenant isolation and use tenant-aware unique indexes. Avoid persisting unnecessary personal data from webhook payloads.

## Acceptance criteria

- A tenant admin can initiate the official Meta Embedded Signup path intended for Coexistence.
- Eligible businesses can finish linking without being instructed to delete or deregister their WhatsApp Business app account.
- LeadFlow shows the connection mode as **Business App + Cloud API (Coexistence)**.
- Incoming customer messages and supported app-originated echoes appear once in the correct tenant conversation.
- API-originated outbound messages and status updates appear once and are correctly correlated.
- Duplicate webhook deliveries do not create duplicate messages or side effects.
- A webhook cannot access or mutate another tenant's data.
- Tokens and secrets are never exposed to the browser or logs.
- Ineligible or unsupported accounts receive a clear actionable error; LeadFlow must not silently fall back to a destructive number migration.

## Non-goals for initial milestone

- Unofficial WhatsApp Web automation, QR-session libraries, browser scraping or reverse-engineered APIs.
- Guaranteeing that every historical message or every linked-device event is synchronized. The supported sync behavior must be confirmed with Meta for the actual Coexistence flow.
- Claiming all countries, phone numbers or WABAs are eligible without checking Meta's current rules.