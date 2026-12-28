---
description: Thanks the customer for the second payment, on bookings with three payments.
---

# Second payment received

| Key facts        |                                                     |
| ---------------- | --------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses |
| How often        | Once for each booking                               |
| Wait             | None. Delay Minutes has no effect                   |
| Attached         | Nothing                                             |
| If sending fails | Tried again at every check                          |
| Template used    | The brand of the booking                            |

## When it's sent

Tourpaq sends the email when all of these are true:

* The booking has a second payment.
* The second payment is paid.
* The booking has the status **OK**.
* It isn't a last-minute (LMS) booking.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**All paid second payments are waiting**

Every booking with a paid second payment gets the email at the next check, however long ago it was paid.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` to show what is paid and what is missing.

## Example

| You write                                                                                                                                                                                                                                                                           | The customer gets                                                                                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>We have received your payment</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Thank you. We have received the second payment for booking <code>[BookingNumber]</code>.<br><br><strong>See my booking</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>We have received your payment</strong><br><br>Dear Anna,<br><br>Thank you. We have received the second payment for booking 48213.<br><br><strong>See my booking</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
