---
description: Repeats the request for insurance details, 10 days after the first email.
---

# Insurance information still missing

| Key facts        |                                                                |
| ---------------- | -------------------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses            |
| How often        | Once for each booking                                          |
| Wait             | 10 days after the first email. Delay Minutes has no effect     |
| Attached         | Ticket                                                         |
| If sending fails | Tried again at every check that day. After that, it isn't sent |
| Template used    | The brand of the booking                                       |

## When it's sent

Tourpaq sends the email when all of these are true:

* [Insurance information missing](insurance-information-missing.md) was sent exactly 10 days ago.
* The details are still missing.
* It isn't a last-minute (LMS) booking.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**Only first emails from exactly 10 days ago are waiting**

Customers who got **Insurance information missing** earlier than that never get this email.
{% endhint %}

**Example:** You activate the template on 20 June. Customers who got the first email on 10 June get this one.

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[HotelName]` `[RoomCode]` `[ResortName]`                                                              |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` with a text such as "Fill in my insurance".

## Example

| You write                                                                                                                                                                                                                                                                               | The customer gets                                                                                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>We still miss your insurance details</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>We still miss the insurance details for your trip to <code>[ResortName]</code>.<br><br><strong>Fill in my insurance</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>We still miss your insurance details</strong><br><br>Dear Anna,<br><br>We still miss the insurance details for your trip to Alanya.<br><br><strong>Fill in my insurance</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
