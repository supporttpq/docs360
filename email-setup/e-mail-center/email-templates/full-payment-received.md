---
description: Confirms that the booking is fully paid, with the ticket attached.
---

# Full payment received

| Key facts        |                                                        |
| ---------------- | ------------------------------------------------------ |
| Sent to          | The customer, with CC to the booking's CC addresses    |
| How often        | Once for each booking                                  |
| Wait             | None. Delay Minutes has no effect                      |
| Attached         | Ticket                                                 |
| If sending fails | Tried again at every check, until the trip has started |
| Template used    | The brand of the booking                               |

## When it's sent

Tourpaq sends the email when all of these are true:

* All payments are paid, and the price is above 0.
* The customer already got [Thank you for booking](thank-you-for-booking.md).
* The booking has the status **OK**.
* The departure date is today or later.
* It isn't a last-minute (LMS) booking.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**All fully paid bookings are waiting**

Every fully paid booking with a future departure gets the email at the next check, however long ago it was paid.
{% endhint %}

## Good to know

When this email is sent, [Payment reminder](payment-reminder.md) and [Payment ReReminder](payment-rereminder.md) stop for the booking, also if the price goes up later.

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link-options]` if you want to sell extras in the same email.

## Example

| You write                                                                                                                                                                                                                                                                                                                 | The customer gets                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Your booking</strong> <code>[BookingNumber]</code> <strong>is paid</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Thank you. We have received the full payment, and your ticket is attached.<br><br><strong>Add extras to my trip</strong><br>links to <code>[Hash-key-link-options]</code></p> | <p><strong>Your booking 48213 is paid</strong><br><br>Dear Anna,<br><br>Thank you. We have received the full payment, and your ticket is attached.<br><br><strong>Add extras to my trip</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
