---
description: >-
  Tells the customer to wait, because the payment provider hasn't confirmed the
  payment yet.
---

# Pending payment notification

| Key facts        |                                                                     |
| ---------------- | ------------------------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses                 |
| How often        | Once for each booking                                               |
| Wait             | Delay Minutes. Web Booking: about one minute                        |
| Attached         | Nothing                                                             |
| If sending fails | Tried again at every check, until the payment gets its final status |
| Template used    | The brand of the booking                                            |

## When it's sent

Tourpaq sends the email when all of these are true:

* The payment is waiting for a final status from the payment provider.
* The departure date is today or later.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**All payments without a final status are waiting**

Every booking with a future departure and such a payment gets the email at the next check.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[PriceListTrAllDate]` `[HotelName]` `[ResortName]`                                                    |
| Links   | `[Hash-key-link]` `[ConfirmationLink]`                                                                 |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` to show the booking. Don't write "Pay now", or the customer may pay twice.

## Example

| You write                                                                                                                                                                                                                                                                                                                                                    | The customer gets                                                                                                                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>We are waiting for your payment</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Your bank needs a little more time to confirm the payment for booking <code>[BookingNumber]</code>. You don't need to do anything, and you shouldn't pay again.<br><br><strong>See my booking</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>We are waiting for your payment</strong><br><br>Dear Anna,<br><br>Your bank needs a little more time to confirm the payment for booking 48213. You don't need to do anything, and you shouldn't pay again.<br><br><strong>See my booking</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
