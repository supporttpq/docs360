---
description: Reminds the customer to reserve seats on the flight.
---

# Seat Email Reminder

| Key facts        |                                                                 |
| ---------------- | --------------------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses             |
| How often        | Once for each booking                                           |
| Wait             | 12 hours after the booking is made. Delay Minutes has no effect |
| Attached         | Nothing                                                         |
| If sending fails | Tried again at every check, until 7 days before departure       |
| Template used    | The brand of the booking                                        |

## When it's sent

Tourpaq sends the email when all of these are true:

* The departure is 7 to 60 days away.
* The booking is at least 12 hours old.
* No passenger has a seat product.
* The booking has the status **OK**.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**Bookings that depart in 7 to 60 days are waiting**

Every booking in this period without a reserved seat gets the email at the next check.
{% endhint %}

**Example:** You activate the template on 1 June. A customer who departs on 15 July gets the email that day. A customer who departs on 15 August gets it in the middle of June.

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[PriceListTrAllDate]` `[HotelName]` `[ResortName]`                                                    |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link-options]` with a text such as "Choose your seats". It opens the page where the customer adds extras.

## Example

| You write                                                                                                                                                                                                                                                                                                                                                         | The customer gets                                                                                                                                                                                                                          |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <p><strong>Choose your seats for</strong> <code>[ResortName]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>You leave on <code>[PriceListTrAllDate]</code>, and you haven't chosen your seats yet. Do it online while there are seats to choose from.<br><br><strong>Choose your seats</strong><br>links to <code>[Hash-key-link-options]</code></p> | <p><strong>Choose your seats for Alanya</strong><br><br>Dear Anna,<br><br>You leave on 14-06-2027, and you haven't chosen your seats yet. Do it online while there are seats to choose from.<br><br><strong>Choose your seats</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
