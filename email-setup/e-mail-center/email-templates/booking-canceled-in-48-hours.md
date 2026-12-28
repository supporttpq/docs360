---
description: Warns the customer that the booking will be canceled if they don't pay.
---

# Booking canceled in 48 hours

| Key facts        |                                                                     |
| ---------------- | ------------------------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses                 |
| How often        | Once for each booking                                               |
| Wait             | Delay Minutes after the last change                                 |
| Attached         | Nothing                                                             |
| If sending fails | Tried again at every check, until it's paid or the trip has started |
| Template used    | The brand of the booking                                            |

## When it's sent

Tourpaq sends the email when all of these are true:

* A payment is 7 or more days overdue. The days are fixed.
* The booking has the status **OK**.
* The departure date is today or later.
* It isn't a last-minute (LMS) booking.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**All payments that are 7 or more days overdue are waiting**

Every customer with such a payment and a future departure gets the warning at the next check, however long ago the payment was due.
{% endhint %}

**Example:** You activate the template on 10 June. A customer with a trip in August and a deposit that was due in January gets the warning.

{% hint style="warning" %}
**The email doesn't cancel the booking**

Tourpaq only sends the warning. If the customer doesn't pay, cancel the booking yourself.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[PriceListTrAllDate]` `[HotelName]` `[ResortName]`                                                    |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` with a text such as "Pay now".

## Example

| You write                                                                                                                                                                                                                                                                                                                                                                   | The customer gets                                                                                                                                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>We cancel your booking</strong> <code>[BookingNumber]</code> <strong>in 48 hours</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>We haven't received your payment for the trip to <code>[ResortName]</code>. If you don't pay within 48 hours, we cancel the booking.<br><br><strong>Pay now</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>We cancel your booking 48213 in 48 hours</strong><br><br>Dear Anna,<br><br>We haven't received your payment for the trip to Alanya. If you don't pay within 48 hours, we cancel the booking.<br><br><strong>Pay now</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
