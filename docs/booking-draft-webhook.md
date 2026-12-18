# Booking Draft Webhook

> [**Create**](https://docs.roller.app/docs/api/rest/operations/create-webhook), [**view**](https://docs.roller.app/docs/api/rest/operations/get-webhooks) and [**delete**](https://docs.roller.app/docs/api/rest/operations/delete-webhook) webhooks using our REST API.

## Payload

The endpoint at the specified URL will receive a [**webhook message definition**](../models/WebhookMessageDefinition.yaml) with a [**booking draft payload**](../models/BookingDraftDetail.yaml) under the `bookingDraft` property of the `data` object.

---

## Event types

The following are events compatible with the booking draft webhook

Enum | ID | Description
-|-|-
`Expired`|`5`|An online checkout's capacity reservation expired before the booking was completed.

Messages for this webhook have a `type` of `BookingDraft` (`10`).

---

## Subscribing

Add `bookingDraft` to the `webhooks` object when you [**create**](https://docs.roller.app/docs/api/rest/operations/create-webhook) or [**update**](https://docs.roller.app/docs/api/rest/operations/update-webhook) a webhook, and subscribe to the `Expired` event:

```json
{
    "url": "https://your-url-to-receive-webhook.com/12345",
    "enabled": true,
    "authentication": {
        "apiKey": "CRM Trigger Webhook 002"
    },
    "webhooks": {
        "bookingDraft": {
            "events": [
                "Expired"
            ]
        }
    }
}
```

This webhook has no optional filters or fields.

---

## When it's triggered

This webhook fires when an online checkout's [**capacity reservation**](https://docs.roller.app/docs/api/rest/operations/validate-and-reserve-capacity) expires before the booking is completed — that is, the guest held capacity during an online checkout but did not finish paying, and no booking was created.

It is sent only for checkouts on the consumer (online) sales channel, and only when no booking exists for the draft at the time the reservation expires.

---

## Important notes

* The payload identifies the expired reservation (`capacityReservationId`), the draft booking that held it (`bookingUniqueIdentifier`), and the checkout it was created in (`checkoutSlug`).
* `guestId`, `amountOwing`, `name`, and `items` are populated from the draft booking where available, and may be empty if the draft can no longer be loaded.
* If the draft booking is completed before its reservation expires, no webhook is sent.
