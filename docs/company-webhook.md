# Company Webhook

> [**Create**](https://docs.roller.app/docs/api/rest/operations/create-webhook), [**view**](https://docs.roller.app/docs/api/rest/operations/get-webhooks) and [**delete**](https://docs.roller.app/docs/api/rest/operations/delete-webhook) webhooks using our REST API.

## Payload

The endpoint at the specified URL will receive a [**webhook message definition**](../models/WebhookMessageDefinition.yaml) with a [**company payload**](../models/WebhookCompany.yaml) under the `company` property of the `data` object.

The message has no venue id. `company` carries `companyId`, `taxIdentificationNumber`, and the active `contacts`. Each contact has `guestId`, `isPrimaryContact`, and `isBillingContact`. `changedGuestId` is set when a contact change triggered the event, and is `null` when the change was to the company itself.

---

## Event types

The following are events compatible with the company webhook

Enum | ID | Description
-|-|-
`Created`|`1`|A new company is created.
`Updated`|`2`|An existing company is updated, or a contact is linked, unlinked, or has primary or billing changed.
`Deleted`|`4`|An existing company is deleted.

Messages for this webhook have a `type` of `Company` (`11`).

---

## Subscribing

Add `company` to the `webhooks` object when you [**create**](https://docs.roller.app/docs/api/rest/operations/create-webhook) or [**update**](https://docs.roller.app/docs/api/rest/operations/update-webhook) a webhook, and list the events you want to receive:

```json
{
    "url": "https://your-url-to-receive-webhook.com/12345",
    "enabled": true,
    "authentication": {
        "apiKey": "CRM Trigger Webhook 002"
    },
    "webhooks": {
        "company": {
            "events": [
                "Created",
                "Updated",
                "Deleted"
            ]
        }
    }
}
```

---

## When it's triggered

This webhook fires when a company is created, when a company is updated (including its tax id), and when a guest is linked, unlinked, or has primary or billing changed. Those writes include Venue Manager, not only the public API.

A company ROLLER generates automatically, such as during checkout, does not trigger the webhook.

Changing only the company on a booking does not send this webhook. The booking webhook still carries that company id.

---

## Optional Filters

None.

---

## Optional Fields

None.
