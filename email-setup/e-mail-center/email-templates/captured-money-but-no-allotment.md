---
description: Tells a customer who has paid that the trip was sold out in the meantime.
---

# Captured money but no allotment

| Key facts        |                                                        |
| ---------------- | ------------------------------------------------------ |
| Sent to          | The customer, with CC to the booking's CC addresses    |
| How often        | Once for each booking                                  |
| Wait             | None. Delay Minutes has no effect                      |
| Attached         | Nothing                                                |
| If sending fails | Tried again at every check, until the trip has started |
| Template used    | The brand of the booking                               |

## When it's sent

Tourpaq sends the email when all of these are true:

* The customer's payment is captured.
* The booking still waits for payment, because the last seat or room was sold to someone else.
* The departure date is today or later.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**All paid bookings without a place are waiting**

Every such booking with a future departure gets the email at the next check. Check first that you haven't already solved them.
{% endhint %}

{% hint style="warning" %}
**Contact the customer**

The email doesn't refund the money or offer another trip. Find a new trip, or refund the payment.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[HotelName]` `[ResortName]`                                                                           |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

You can leave out the link, and give your phone number instead.

## Example

| You write                                                                                                                                                                                                                                                                              | The customer gets                                                                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <p><strong>About your booking</strong> <code>[BookingNumber]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>We have received your payment, but the last place at <code>[HotelName]</code> was sold at the same moment. We contact you with another offer or a refund.</p> | <p><strong>About your booking 48213</strong><br><br>Dear Anna,<br><br>We have received your payment, but the last place at Hotel Sunrise was sold at the same moment. We contact you with another offer or a refund.</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
