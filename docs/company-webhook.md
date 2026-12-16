# Company Webhook

> [**Create**](https://docs.roller.app/docs/api/rest/operations/create-webhook), [**view**](https://docs.roller.app/docs/api/rest/operations/get-webhooks) and [**delete**](https://docs.roller.app/docs/api/rest/operations/delete-webhook) webhooks using our REST API.

## Payload

The endpoint at the specified URL will receive a [**webhook message definition**](../models/WebhookMessageDefinition.yaml) with a [**company payload**](../models/WebhookCompany.yaml) under the `company` property of the `data` object.

---

## When it's triggered

This webhook fires when a venue company is created, and when an existing company's details or contacts change.

Companies that ROLLER generates automatically — for example during checkout — do not trigger the webhook.

The payload carries the company profile, its active `contacts`, and, when a contact change triggered the event, the `changedGuestId` of that contact.

---

## Optional Filters

None.

---

## Optional Fields

None.
