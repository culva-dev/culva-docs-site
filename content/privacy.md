---
title: Privacy Policy
description: Privacy policy for culva.dev and Culva services, including account, model traffic, memory, provider, billing, retention, and user-rights boundaries.
published: 2026-08-20
updated: 2026-12-04
applies_to: Culva Ledger
mode: reference
schema: WebPage
---

# Privacy Policy

**Effective date: December 4, 2026**

This Privacy Policy explains how Veridical Tech, Inc. ("Veridical Tech," "we," "us," or "our") collects, uses, discloses, and protects information when you use Culva. This includes our websites, documentation, console, hosted APIs, MCP server, optional Local Proxy software, and related services (the "Service").

## 1. Scope and roles

This policy covers information we process for our own business purposes, including account administration, billing, security, and support.

When an organization uses the Service to process prompts, conversations, memories, evidence, or other content for its users, that organization generally decides why and how the content is processed. In that context, the organization is the controller or business. Veridical Tech is the processor or service provider, as applicable law defines those terms.

## 2. Information we collect

### Account and organization information

We collect information needed to create and manage accounts, organizations, tenants, and access rights. This may include your name, email address, account identifiers, organization membership, roles, and authentication events.

If you use Sign in with Google, Google may provide basic account information, such as your name, email address, Google account identifier, and profile image. We use it for authentication, account creation or linking, security, and account administration. We do not request access to Gmail, Google Drive, Google Contacts, or Google Calendar.

### Customer Content

We process information submitted to the Service. This may include prompts, conversations, source text, memory records, retrieved evidence, deletion instructions, configuration, and related metadata ("Customer Content"). The customer controls the content and its sensitivity.

### Provider and integration information

If you connect an external AI model provider or another integration through the hosted Provider Proxy, we process the configuration and credentials needed to operate that connection. Hosted provider credentials are stored in a protected vault. The Service does not return them or intentionally write them into memory records.

With Local Proxy, the upstream provider credential stays in its protected local configuration and goes directly to the provider. Local Proxy still sends recall queries and eligible memory content to hosted Culva according to your selected memory mode.

### Usage, audit, and technical information

We collect information needed to operate, secure, measure, and audit the Service. This may include request and response metadata, timestamps, model and provider selections, status codes, latency, token accounting, memory and evidence counts, receipt records, IP address, device and browser information, and security logs.

### Billing information

Stripe processes payments. We receive subscription, transaction, plan, tax, and payment-status information needed to manage your account. We do not receive or store your complete payment-card number.

### Communications and local storage

We collect information you provide when you contact support, request access, answer a survey, or otherwise communicate with us.

Our websites and console may use cookies or similar storage for authentication, security, preferences, and core Service operation. We do not use Customer Content for targeted advertising.

## 3. How we use information

We use information to:

- provide, route, secure, and maintain the Service;
- ingest memory, run evidence-gated recall, compress content, delete content, and record audits at your request;
- authenticate users and manage accounts, tenants, permissions, plans, and billing;
- monitor reliability, prevent abuse, investigate incidents, and enforce our Terms of Service;
- provide support and communicate about operational, security, billing, or product matters;
- analyze and improve Service performance with operational and usage data; and
- comply with law and protect the rights, safety, and integrity of customers, Veridical Tech, and others.

Where applicable, our legal bases include contract performance, legitimate interests in operating and securing the Service, legal obligations, and consent when the law requires it.

## 4. How we disclose information

We may disclose information:

- **To service providers.** Vendors support authentication, infrastructure, database hosting, security, communications, analytics, and payment processing. They may process information only to provide services to us and under contractual restrictions.
- **To customer-selected providers.** When you configure an AI model provider or integration, the Service sends the content and metadata needed for that request. The provider's own terms and privacy policy apply.
- **At the customer's direction.** We disclose information when an authorized customer instructs us, including through configured integrations or organization access controls.
- **For legal and safety reasons.** We may disclose information when reasonably needed to comply with law or legal process, investigate fraud or abuse, protect rights or safety, or preserve Service security and integrity.
- **In a corporate transaction.** Information may be disclosed during financing, due diligence, a merger, acquisition, reorganization, or asset sale, subject to appropriate confidentiality protections.

We do not sell personal information or share it for cross-context behavioral advertising.

## 5. Controls you hold

You hold these controls today. This section describes current behavior, not a legal promise or warranty.

- **Partitions:** You can separate memory by partition. Partition-scoped operations require the `memory:partition` scope. A partition wipe purges sources in that partition and returns one receipt ID per source. It does not advance the namespace generation or purge sibling partitions.
- **Scoped delegate keys:** `POST /v2/keys/delegate` can issue a narrower key with a subset of the current scopes, one partition, and a chosen lifetime from 60 seconds to 24 hours. Delegation can be nested up to depth 3.
- **Export bundles:** `POST /v2/export` returns a portable bundle for the tenant or a selected partition. The checksum covers the sources in the bundle.
- **Import conflicts:** `POST /v2/import` verifies the checksum before importing. It re-tags source IDs to avoid collisions. With `conflict: skip`, an existing re-tagged ID is left alone. With `conflict: version`, the source is imported again instead of skipped.
- **Purge receipts:** `POST /v2/purge` purges one source and returns a signed receipt payload. A successful purge removes the affected data from active systems and records the deletion result.
- **Read tokens:** Read tokens are signed and bound to the requesting principal and live source. They last about 300 seconds by default. A read request accepts at most 32 tokens.
- **Lifecycle webhooks:** You can subscribe an endpoint to memory lifecycle events. Webhook bodies contain an event ID, event type, creation time, and event payload. Culva sends `application/json` with `x-culva-event`, `x-culva-event-id`, and an HMAC signature in `x-culva-signature`. Supported events include source acceptance, duplicates, purges, refused recalls, partition wipes, and imports. Delivery retries after network errors, server errors, and `429` responses.

## 6. Data retention and deletion

We retain information as long as reasonably needed to provide the Service, maintain security and auditability, comply with legal obligations, resolve disputes, and enforce agreements. Retention varies by data type, plan, customer configuration, and legal requirement.

Authorized users may delete memory sources, clear memory, or close an account through available Service controls. A successful purge removes affected data from active systems and records the deletion result. Copies in backups, write-ahead logs, or replicas may remain until normal rotation or expiration. We may retain limited records for security, fraud prevention, billing, legal compliance, or legal claims.

## 7. Security

We use administrative, technical, and organizational safeguards designed to protect information. These include tenant separation, access controls, protected credential storage, security logging, and deletion receipts. No system can be guaranteed completely secure. Customers remain responsible for securing their accounts, credentials, integrations, and use of the Service.

## 8. International data transfers

Veridical Tech is based in the United States. We and our service providers may process information in the United States and other countries. Where required, we use recognized transfer mechanisms and contractual safeguards.

## 9. Your rights and choices

Depending on where you live, you may have rights to request access to, correction of, deletion of, or a copy of certain personal information. You may also have rights to object to or restrict processing, withdraw consent, or appeal a privacy decision.

Account and organization administrators can manage some information through the Service. To exercise other rights, contact [contact@culva.dev](mailto:contact@culva.dev). We may verify your identity and authority before acting. If we process your information for an organization, we may direct your request to that organization.

Residents of the European Economic Area or United Kingdom may complain to their local data protection authority. California residents may request the categories and specific pieces of personal information we collect, correction or deletion of eligible information, and information about disclosures, without unlawful discrimination. We do not sell personal information or share it for cross-context behavioral advertising.

## 10. Children

The Service is intended for people who are at least 18 years old. We do not knowingly collect personal information from children through accounts directed to them. If you believe a child provided personal information to us, contact us so we can review it.

## 11. Changes to this policy

We may update this policy as the Service, our practices, or applicable law changes. We will post the updated policy with a new effective date and provide additional notice when required by law.

## 12. Contact

For privacy questions or requests, contact:

**Veridical Tech, Inc.**<br>
131 Continental Dr<br>
Suite 305<br>
Newark, DE 19713<br>
United States<br>
[contact@culva.dev](mailto:contact@culva.dev)

## Next

- [Review security](security.html)
- [Terms of Service](terms.html)
