---
stoplight-id: iglgjf34psufs
---

# Changelog

All notable changes to ROLLER's public APIs are documented here.

Releases are grouped by month and listed most-recent-first. Within each release, changes are grouped by type:

- **Added** — New endpoints, webhooks, properties, or capabilities.
- **Changed** — Changes to naming, behaviour, performance, or documentation.
- **Deprecated** — Features still available but scheduled for removal.
- **Fixed** — Corrections that align actual behaviour with expected behaviour.

Each entry notes the affected API (Reporting API or REST API) and links to the relevant reference.

> **🚧 Upcoming release —** Please note changes below may not be available in production yet. Operations and links referenced may return a `404` until that release is published. 
>
>To get a preview of the schema for upcoming changes, use the sidebar on the left to select the next release (if available).


## 2026-12

### Added

- [**Link company contact**](https://docs.roller.app/docs/api/rest/operations/link-company-contact) endpoint (`PUT /companies/{companyId}/contacts/{guestId}`) links an existing guest. The first active contact is primary and billing. A guest outside the company's venue group is rejected. Repeating an active link returns the stored flags (REST API).
- [**Company Webhook**](company-webhook.md) notifies you when a venue company is created or updated, or when a contact is linked, unlinked, or has primary or billing changed. The body has the company id, tax id, and active contacts. It does not include a venue id (REST API).
- [**Create company**](https://docs.roller.app/docs/api/rest/operations/create-company) endpoint (`POST /companies`) to create a venue company profile. `companyName` and `phone` are required. An optional `primaryContactId` links an existing guest in the same venue group as the primary and billing contact (REST API).
- [**Get company contacts**](https://docs.roller.app/docs/api/rest/operations/get-company-contacts) endpoint (`GET /companies/{companyId}/contacts`) returning the active contacts linked to a company, each with its guest ID and whether the guest is the primary or billing contact (REST API).
- [**Booking Draft Webhook**](booking-draft-webhook.md) — a new webhook that notifies you when an online checkout's capacity reservation expires before a booking is completed, including the draft booking's items and amount owing (REST API).
- `calendarId` and `daysOfWeek` properties on `productFee` for each variation returned by [**Get product detail**](https://docs.roller.app/docs/api/rest/operations/get-product-detail), identifying the calendar and days of the week the product fee rule applies on (REST API).

---

## 2026-11

### Changed

- [**Update staff**](https://docs.roller.app/docs/api/rest/operations/update-staff) clarifies `posPin` handling: omit the field or send `null` to keep the staff member's existing PIN, or send an empty string to remove it (REST API).
- [**Redeem tickets**](https://docs.roller.app/docs/api/rest/operations/redeem-tickets) no longer returns the `Duplicate custom ticket IDs found` error when a `customTicketId` matches more than one ticket. The earliest-created matching ticket that passes the redemption checks is redeemed instead. If none of the matching tickets can be redeemed, the `409` response returns the reason a ticket failed, such as `Ticket usage exhausted` (REST API).
- `resourceGuestCounts` property on each item of [**Create a booking**](https://docs.roller.app/docs/api/rest/operations/create-a-booking), setting the number of guests on each resource for products that split guests evenly across resources (e.g. bowling lanes). Requires ROLLER to first enable a setting for your venue (REST API).
- `entitlementAllocations` property on [**Get booking costs**](https://docs.roller.app/docs/api/rest/operations/get-booking-costs), listing the units covered at no cost by the membership entitlements of the membership codes in the request (REST API).
- `recognisedServiceCharge`, `deferredServiceCharge`, `recognisedServiceChargeTax`, `deferredServiceChargeTax`, and `serviceChargeRuleId` properties on [**Get revenue entries**](https://docs.roller.app/docs/api/reporting/operations/get-revenue-entries), exposing the service charge and its tax for each entry and the rule that charged it (Reporting API).
 
### Fixed

- Issue where [**Get booking detail**](https://docs.roller.app/docs/api/rest/operations/get-booking-detail) returned `GroupMembership` as the ticket `membershipStatus` for group memberships. Each ticket now returns its group membership's status, along with its `membershipPauseDate`, `membershipResumeDate`, and `membershipCancellationDate` (REST API).

---

## 2026-10

### Added

- [**Update booking payment lock**](https://docs.roller.app/docs/api/rest/operations/update-booking-payment-lock) endpoint (`PUT /bookings/{uniqueId}/payment-lock`) to lock or unlock a booking so no further payments can be taken in POS. Refunds are not blocked (REST API).
- `productFees` property on [**Get venue detail**](https://docs.roller.app/docs/api/rest/operations/get-venue-detail), listing the product fee rules configured on the venue (`id`, `name`, `description`, `amount`, `percent`, `calculationMethod`, `productIds`). Returned when the venue charges fees (REST API).

### Changed

- Clarified that `transactionFees` on [**Get booking costs**](https://docs.roller.app/docs/api/rest/operations/get-booking-costs) should not include product fees — ROLLER calculates and records product fees itself (REST API).
- `packageBookingItemId` property on each item returned by [**Get booking detail**](https://docs.roller.app/docs/api/rest/operations/get-booking-detail) and in the [**booking webhook**](booking-webhook.md) payload, identifying the related package booking item when the item belongs to a package (REST API).
- [**Bulk revenue export request**](https://docs.roller.app/docs/api/reporting/operations/bulk-revenue-export-request) endpoint (`GET /reporting/bulk/revenue-activity`) to request a bulk export of revenue activity; once processed, the data is delivered via a `bulkExport` webhook (Reporting API).

### Changed

- [**Create payment link**](https://docs.roller.app/docs/api/rest/operations/create-payment-link) (`POST /bookings/{uniqueId}/payments/links`) and [**Cancel payment link**](https://docs.roller.app/docs/api/rest/operations/cancel-payment-link) (`DELETE /bookings/{uniqueId}/payments/links/{paymentLinkId}`) are now listed in the REST API reference. The reference now matches the API: only one of `email` or `phone` is required, the returned `id` and the `paymentLinkId` path parameter are integers, and cancelling a link that is already cancelled returns `200`. Access is still restricted; contact ROLLER support to request it (REST API).

---

## 2026-09

### Added

- **Modifier groups** — endpoints to manage the modifier groups guests can add to stock products: [**List modifier groups**](https://docs.roller.app/docs/api/rest/operations/list-modifier-groups) (`GET /modifiers`), [**Get modifier group**](https://docs.roller.app/docs/api/rest/operations/get-modifier-group) (`GET /modifiers/{groupId}`), [**Create modifier group**](https://docs.roller.app/docs/api/rest/operations/create-modifier-group) (`POST /modifiers`), and [**Update modifier group**](https://docs.roller.app/docs/api/rest/operations/update-modifier-group) (`PUT /modifiers/{groupId}`) (REST API).
- `items` property on [**Get booking costs**](https://docs.roller.app/docs/api/rest/operations/get-booking-costs), giving a per-item cost breakdown for the booking (`uniqueId`, `productId`, `quantity`, `unitCost`, `totalCost`) (REST API).
- **Applied discounts on bookings** — new `includeDiscounts` query parameter on [**Get booking detail**](https://docs.roller.app/docs/api/rest/operations/get-booking-detail). When `true`, the response includes a `discounts` array listing each discount code applied to the booking (`discountId`, `code`, `amount`). Only discounts redeemed with a code are listed (REST API).
- **Add or remove discounts on existing bookings** — new `discounts` object on [**Update a booking**](https://docs.roller.app/docs/api/rest/operations/update-a-booking), with `add` (apply discount codes or custom discounts to the booking) and `removeByDiscountId` (remove applied discounts by their `discountId`). Codes to add are validated before any change is applied, and the booking cost is recalculated (REST API).
- **Discounts on the booking webhook** — a new `discounts` flag in the [**booking webhook**](booking-webhook.md) `include` object. When enabled, webhook payloads include the discount codes applied to the booking, in the same shape as [**Get booking detail**](https://docs.roller.app/docs/api/rest/operations/get-booking-detail) (REST API).
- **Membership discounts identified** — each entry in the `discounts` array on [**Get booking detail**](https://docs.roller.app/docs/api/rest/operations/get-booking-detail) now includes `isMembershipDiscount`, which is `true` when the discount was applied because the booking holder was identified as a member (REST API).
- `productFee` and `productFees` properties on booking costs, returning the total product fees and the individual product fee rules charged on a booking, on [**Get booking costs**](https://docs.roller.app/docs/api/rest/operations/get-booking-costs), [**Create draft booking**](https://docs.roller.app/docs/api/rest/operations/create-draft-booking), and [**Validate discount codes**](https://docs.roller.app/docs/api/rest/operations/validate-discount-codes) (REST API).
- `productFee` property on product variations returned by [**Get product detail**](https://docs.roller.app/docs/api/rest/operations/get-product-detail), describing the product fee rule that applies so a checkout can preview the fee (REST API).
- **Price rules** — [**Get price rules**](https://docs.roller.app/docs/api/rest/operations/get-price-rules) endpoint (`GET /price-rules`) to retrieve the venue's time-based price rules: the tiers a product can be priced at, and the days, times and override dates each tier applies to. Designed so third-party checkouts can display the correct price before a booking is costed (REST API).
- `priceRuleId` on [**Get product detail**](https://docs.roller.app/docs/api/rest/operations/get-product-detail) products, and a `priceRule` object on each ticket type with the prices it charges for each tier (`time`) or bracket (`quantity`, `earlyBird`, `capacity`) of its price rule. See [**Price rules**](price-rules.md) for how to combine this with **Get price rules** and how each rule type is applied (REST API).
- [**Get company detail**](https://docs.roller.app/docs/api/rest/operations/get-company-detail) endpoint (`GET /companies/{companyId}`) to retrieve a venue company profile, including its postal address and the guest ID of its primary contact — resolve that contact's details via [**Get guest detail**](https://docs.roller.app/docs/api/rest/operations/get-guest-detail) (REST API).
- [**Update company detail**](https://docs.roller.app/docs/api/rest/operations/update-company-detail) endpoint (`PUT /companies/{companyId}`) to update a company's profile fields, such as name, contact numbers, registration details, and address (REST API).

### Deprecated

- `fee` property on product variations returned by [**Get product detail**](https://docs.roller.app/docs/api/rest/operations/get-product-detail) is now always `null`. Product fees are configured as rules; use `productFee` instead (REST API).
- `pricingRuleId` on [**Get product detail**](https://docs.roller.app/docs/api/rest/operations/get-product-detail) products, replaced by `priceRuleId`. Both are returned with the same value (REST API).

---

## 2026-08

### Added

- [**Get segments**](https://docs.roller.app/docs/api/rest/operations/get-segments) endpoint (`GET /segments`) to retrieve the guest segments configured for the venue, each with its ID and name (REST API).
- [**Get guest segments**](https://docs.roller.app/docs/api/reporting/operations/get-guest-segments) endpoint (`GET /reporting/guest-segments`) to retrieve the memberships of a segment that changed within a requested date range (Reporting API).
- `minPurchase` and `capacityRemainingPercent` properties on [**Get product availability**](https://docs.roller.app/docs/api/rest/operations/get-product-availability) (REST API).

---

## 2026-07

### Added

- **Gift card payments and refunds** — [**Add transaction record**](https://docs.roller.app/docs/api/rest/operations/add-transaction-record) now supports gift cards: set `paymentType` to `Giftcard` with a `giftcardNumber` to record a payment, or use a negative `amount` to refund to the same card. Only ROLLER-issued gift cards are supported (REST API).
- [**Add a tip**](https://docs.roller.app/docs/api/rest/operations/add-a-tip) endpoint (`POST /bookings/{uniqueId}/payments/tips`) to record a tip-only payment against a booking. Gift card tips are not supported (REST API).
- `stockProductType` property to classify stock products (`untagged`, `foodAndBeverage`, `retail`, `miscellaneous`), on [**Create stock products**](https://docs.roller.app/docs/api/rest/operations/create-stock-products), [**Update stock products**](https://docs.roller.app/docs/api/rest/operations/update-stock-products), and [**Get product detail**](https://docs.roller.app/docs/api/rest/operations/get-product-detail) (REST API).
- **Membership pause and cancellation dates** — `membershipPauseDate`, `membershipResumeDate`, and `membershipCancellationDate` properties on booking tickets, returned by [**Get booking detail**](https://docs.roller.app/docs/api/rest/operations/get-booking-detail) and in the [**booking webhook**](booking-webhook.md) payload (with `include.membershipDetail` enabled). Returned when a membership is paused, pending pause, or scheduled for cancellation. `membershipStatus` can now also return `Paused` and `Pending Pause` (REST API).
- **Package option sets** — `optionSetSelections` property on booking items, to select a guest's choices on packages and party packages configured with option sets. Supported on [**Create a booking**](https://docs.roller.app/docs/api/rest/operations/create-a-booking), [**Create draft booking**](https://docs.roller.app/docs/api/rest/operations/create-draft-booking), [**Get booking costs**](https://docs.roller.app/docs/api/rest/operations/get-booking-costs), [**Validate and reserve capacity**](https://docs.roller.app/docs/api/rest/operations/validate-and-reserve-capacity), and on `newItems` for [**Update a booking**](https://docs.roller.app/docs/api/rest/operations/update-a-booking). The available option sets are returned as `packageOptionSets` by [**Get product detail**](https://docs.roller.app/docs/api/rest/operations/get-product-detail). Use `partyPackageInclusions` where a product is configured with legacy inclusions instead. This requires ROLLER first enables a meta setting for your platform to use (REST API).
- `productIds` property on [**Create a booking**](https://docs.roller.app/docs/api/rest/operations/create-a-booking) `discounts`, restricting a custom discount to specific products rather than the whole booking. This requires ROLLER first enables a meta setting for your platform to use (REST API).

---

## 2026-06

### Added

- New [**Get NetSuite settings**](https://docs.roller.app/docs/api/rest/operations/get-netsuite-settings) and [**Update NetSuite settings**](https://docs.roller.app/docs/api/rest/operations/update-netsuite-settings) endpoints to manage NetSuite integration settings for a venue: `locationId` (maps the ROLLER venue to a NetSuite location for consolidated reporting) and `exportId` (prefix for NetSuite export row IDs) (REST API).
- [**Get product availability calendar**](https://docs.roller.app/docs/api/rest/operations/get-product-availability-calendar) endpoint (`GET /product-availability/calendar`) to retrieve the availability status for each day in a given month for a single product. Designed for date picker and calendar UIs in third-party checkouts (REST API).
- **Booking metadata** — User-defined key-value pairs can now be stored against bookings. The `metadata` property is supported on [**Create booking**](https://docs.roller.app/docs/api/rest/operations/create-a-booking), [**Create draft booking**](https://docs.roller.app/docs/api/rest/operations/create-draft-booking), and [**Update booking**](https://docs.roller.app/docs/api/rest/operations/update-a-booking) (with merge semantics). The field is returned in [**Get booking**](https://docs.roller.app/docs/api/rest/operations/get-booking-detail) responses and can be opted into via the [**booking webhook**](booking-webhook.md) `include.metadata` flag (REST API).
- **Booking webhook event channel filter** — A new `eventChannels` filter can be added to [**booking webhook**](booking-webhook.md) subscriptions to filter events by the application that triggered them (e.g. only fire when a booking is updated from POS). Unlike the existing `channels` filter — which filters on where the booking was *created* — `eventChannels` filters on what application performed the specific action. Backwards compatible: existing subscriptions without this filter continue to receive events from all channels (REST API).
- [**Create gift cards**](https://docs.roller.app/docs/api/rest/operations/create-gift-cards) endpoint (`POST /giftcards`) to create one or more gift cards for a gift card product, with optional custom gift card numbers and recipient delivery emails (REST API).
- [**Get gift card balance**](https://docs.roller.app/docs/api/rest/operations/get-gift-card-balance) endpoint (`POST /giftcards/balance`) to retrieve a gift card's balance, initial value, and expiry (REST API).
- [**Get booking form responses**](https://docs.roller.app/docs/api/rest/operations/get-booking-form-responses) endpoint (`GET /bookings/{uniqueId}/form-responses`) to retrieve all form responses captured against a booking, structured as questions and answers (REST API).
- [**Get signed waiver form responses**](https://docs.roller.app/docs/api/rest/operations/get-signed-waiver-form-responses) endpoint (`GET /signed-waivers/{signedWaiverId}/form-responses`) to retrieve the form responses captured on a signed waiver, structured as questions and answers (REST API).

---

## 2026-05

### Added

- `multiPass` property to the [**redemption detail**](redemption-webhook.md) payload sent with redemption webhooks (REST API).

### Changed

- Added the ability to filter by `productType` and `productSubType` to [**Get products**](https://docs.roller.app/docs/api/reporting/operations/get-products) (Reporting API) and [**Get product detail**](https://docs.roller.app/docs/api/rest/operations/get-product-detail) (REST API).

---

## 2026-04

### Added

- Itemised `discounts` to [**Get bookings**](https://docs.roller.app/docs/api/reporting/operations/get-bookings) (Reporting API).

---

## 2026-03

### Added

- Ability to **get**, **create**, **update**, and **delete** venue staff accounts (REST API). [**Available upon request**](https://helpcenter.roller.software/).
- Ability to generate and cancel payment links for bookings via API (REST API) (This feature is currently being reviewed, please reach out to ROLLER support to request access):
  - [**Create payment link**](https://docs.roller.app/docs/api/rest/operations/create-payment-link) (REST API).
  - [**Cancel payment link**](https://docs.roller.app/docs/api/rest/operations/cancel-payment-link) (REST API).
  - [**Payment link webhook**](payment-link-webhook.md) to be notified when a payment is submitted against a new payment link.
- `taxComponents` property to [**Get venue detail**](https://docs.roller.app/docs/api/rest/operations/get-venue-detail) (REST API).
- `ianaTimeZone` property to [**Get venue detail**](https://docs.roller.app/docs/api/rest/operations/get-venue-detail) (REST API).

---

## 2026-02

### Added

- `automaticCancelHours` property to [**Create booking**](https://docs.roller.app/docs/api/rest/operations/create-a-booking) (REST API).

---

## 2026-01

### Added

- `operatorName` property to [**Get POS till reconciliations**](https://docs.roller.app/docs/api/reporting/operations/get-pos-till-reconciliations) (Reporting API).
- A list of booking `payments` to [**Get booking detail**](https://docs.roller.app/docs/api/rest/operations/get-booking-detail), and as an available inclusion for [**booking webhooks**](booking-webhook.md) (REST API).

---

## 2025-11

### Added

- `acceptMarketingSms` property to [**Get customers**](https://docs.roller.app/docs/api/reporting/operations/get-customers) (Reporting API), and to [**Create a booking**](https://docs.roller.app/docs/api/rest/operations/create-a-booking), [**Create draft booking**](https://docs.roller.app/docs/api/rest/operations/create-draft-booking), [**Get guest detail**](https://docs.roller.app/docs/api/rest/operations/get-guest-detail), and [**Update guest detail**](https://docs.roller.app/docs/api/rest/operations/update-guest-detail) (REST API).

---

## 2025-10

### Added

- [**Signed waivers webhook**](signed-waiver-webhook.md) to be notified when a new waiver is signed.
- [**Get signed waivers**](https://docs.roller.app/docs/api/rest/operations/get-signed-waiver) endpoint (REST API).
- `multiVenueGiftCardReceivable` and `multiVenueGiftCardPayable` properties to [**Get revenue entries**](https://docs.roller.app/docs/api/reporting/operations/get-revenue-entries) (Reporting API).

### Changed

- Added _"Modifying assigned resources for booking items"_ as a new [**booking webhook**](booking-webhook.md) `Updated` trigger.

---

## 2025-09

### Added

- `taxIdentificationNumber` property to [**Get guest detail**](https://docs.roller.app/docs/api/rest/operations/get-guest-detail), [**Update guest detail**](https://docs.roller.app/docs/api/rest/operations/update-guest-detail), [**Create draft booking**](https://docs.roller.app/docs/api/rest/operations/create-draft-booking), and [**Create booking**](https://docs.roller.app/docs/api/rest/operations/create-a-booking) (REST API), and to [**Get customers**](https://docs.roller.app/docs/api/reporting/operations/get-customers) (Reporting API).

---

## 2025-08

### Added

- Ability to manage stock products (REST API):
  - [**Create stock products**](https://docs.roller.app/docs/api/rest/operations/create-stock-products) (REST API).
  - [**Update stock products**](https://docs.roller.app/docs/api/rest/operations/update-stock-products) (REST API).
  - [**Update stock quantity**](https://docs.roller.app/docs/api/rest/operations/update-stock-quantity) (REST API).
- `fees`, `feeTax`, `subTotal`, and `subTotalTax` properties to [**Get booking costs**](https://docs.roller.app/docs/api/rest/operations/get-booking-costs) (REST API).
- Booking modifiers `quantity` to [**Get bookings**](https://docs.roller.app/docs/api/reporting/operations/get-bookings) (Reporting API).

### Fixed

- Issue where booking modifiers would sometimes be missing or have an incorrect `amount` value (Reporting API).

---

## 2025-07

### Added

- `quantity` property to [**Get booking detail**](https://docs.roller.app/docs/api/rest/operations/get-booking-detail) (REST API).
- `manualGiftCardAdjustment` property to [**Get revenue entries**](https://docs.roller.app/docs/api/reporting/operations/get-revenue-entries) to surface manual gift card adjustments (Reporting API).
- `taxes` property to [**Get venue detail**](https://docs.roller.app/docs/api/rest/operations/get-venue-detail) to return a list of tax rates defined for the venue (REST API).
- `price`, `taxId`, `barcodeId`, `costOfGoods`, and `parLevel` properties to [**Get product detail**](https://docs.roller.app/docs/api/rest/operations/get-product-detail) (REST API).
- `price`, `taxId`, `barcodeId`, `costOfGoods`, and `parLevel` properties to [**Get products**](https://docs.roller.app/docs/api/reporting/operations/get-products) (Reporting API).

---

## 2025-06

### Fixed

- Issue where [**Get booking detail**](https://docs.roller.app/docs/api/rest/operations/get-booking-detail) did not return discounts at the booking item level (REST API).
- Issue where [**Get reporting categories**](https://docs.roller.app/docs/api/reporting/operations/get-reporting-categories) did not return all product IDs when using HQ reporting category syncs (Reporting API).

---

## 2025-05

### Added

- Ability to update ticket `name` via the [**Update a booking**](https://docs.roller.app/docs/api/rest/operations/update-a-booking) endpoint (REST API).
- [**Update guest detail**](https://docs.roller.app/docs/api/rest/operations/update-guest-detail) endpoint (REST API).
- Ability to backfill historical data over multiple days via the [**Bulk Export API**](bulk-exports-overview.md):
  - [**Bulk export request**](https://docs.roller.app/docs/api/reporting/operations/bulk-data-export-request) for requesting asynchronous data downloads via the bulk export webhook.
  - [**Bulk export webhook**](bulk-export-webhook.md) to be notified when bulk export requests are complete.
- `ticketCapacityRemaining` and `resourceCapacityRemaining` properties to the [**Get product availability**](https://docs.roller.app/docs/api/rest/operations/get-product-availability) endpoint (REST API).
- Ability to [**manage discounts**](discounts.md) and discount codes (REST API):
  - [**Get discount**](https://docs.roller.app/docs/api/rest/operations/get-discount) (REST API).
  - [**Create discount**](https://docs.roller.app/docs/api/rest/operations/create-discount) (REST API).
  - [**Update discount**](https://docs.roller.app/docs/api/rest/operations/update-discount) (REST API).
  - [**Create discount codes**](https://docs.roller.app/docs/api/rest/operations/create-discount-codes) for adding to existing discounts (REST API).
  - [**Delete discount codes**](https://docs.roller.app/docs/api/rest/operations/delete-discount-codes) from existing discounts (REST API).
- [**Get guest detail**](https://docs.roller.app/docs/api/rest/operations/get-guest-detail) endpoint to replace "get customer detail" (REST API).

### Changed

- Added "delete guest" as a trigger for `Updated` events on the [**guest webhook**](guest-webhook.md).

### Deprecated

- Marked [**Get customer detail**](https://docs.roller.app/docs/api/rest/operations/get-customer-detail) as deprecated as part of renaming "customer" to "guest" (REST API).

---

## 2025-04

### Added

- Ability to use [**ROLLER Payments via API**](roller-payments-workflow.md) to process transactions when creating bookings (REST API).

### Changed

- Added the ability to filter by **product category** when registering triggers for the [**redemption webhook**](redemption-webhook.md).

---

## 2025-03

### Fixed

- Issue where the `cost` field returned by [**Get booking detail**](https://docs.roller.app/docs/api/rest/operations/get-booking-detail) sometimes returned an empty value (REST API).

---

## 2025-02

### Added

- Ability to validate ticket redemptions by the time they were redeemed, using existing redemption devices configured in Venue Manager (REST API):
  - `redemptionDevice` property to [**Redeem tickets**](https://docs.roller.app/docs/api/rest/operations/redeem-tickets) (REST API).
- Ability to manage blocked capacity (REST API):
  - [**Search blocked capacity**](https://docs.roller.app/docs/api/rest/operations/search-resource-capacity-blocks) (REST API).
  - [**Get blocked capacity**](https://docs.roller.app/docs/api/rest/operations/get-resource-capacity-block) (REST API).
  - [**Block capacity**](https://docs.roller.app/docs/api/rest/operations/block-resource-capacity) (REST API).
  - [**Delete blocked capacity**](https://docs.roller.app/docs/api/rest/operations/delete-resource-capacity-block) (REST API).
- Guest `flags` to [**Get customers**](https://docs.roller.app/docs/api/reporting/operations/get-customers) (Reporting API).
- Guest `flags` to [**Get customer detail**](https://docs.roller.app/docs/api/rest/operations/get-customer-detail) (REST API).
- `BookingUniqueId`, `meta`: { `ExternalBookingId` }, `bookingName`, `bookingPosNotes`, `bookingTotal`, `bookingFeeAmount`, and `bookingEndDate` properties to [**Get bookings**](https://docs.roller.app/docs/api/reporting/operations/get-bookings) (Reporting API).
- `bookingEndDate` and `customTicketId` properties to [**Update a booking**](https://docs.roller.app/docs/api/rest/operations/update-a-booking) (REST API).
- `posNotes` property to [**Get booking detail**](https://docs.roller.app/docs/api/rest/operations/get-booking-detail) (REST API).
- `deviceId` property to the [**redemption webhook**](redemption-webhook.md) payload (REST API).

---

## 2025-01

### Changed

- Established a dedicated API Integration Team to take ownership of ROLLER's public APIs and documentation.
