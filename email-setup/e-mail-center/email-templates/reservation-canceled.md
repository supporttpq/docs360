---
description: Confirms to the customer that the booking is canceled.
---

# Reservation canceled

| Key facts        |                                                                  |
| ---------------- | ---------------------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses              |
| How often        | Once for each booking                                            |
| Wait             | Delay Minutes after the last change                              |
| Attached         | Ticket                                                           |
| If sending fails | Tried again at every check, up to 14 days after the cancellation |
| Template used    | The brand of the booking                                         |

## When it's sent

Tourpaq sends the email when all of these are true:

* The booking has the status **CXL**.
* It was canceled in the last 14 days.
* It was canceled on or before the departure date.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**Cancellations from the last 14 days are waiting**

Every booking canceled in the last 14 days that meets the conditions gets the email at the next check. Earlier cancellations don't.
{% endhint %}

**Example:** You activate the template on 20 June. A customer whose booking was canceled on 10 June gets the email, also if you already told them.

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[HotelName]` `[RoomCode]` `[ResortName]`                                                              |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` if the customer should be able to see the canceled booking.

## Example

| You write                                                                                                                                                                                                                                                                                                                 | The customer gets                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Your booking</strong> <code>[BookingNumber]</code> <strong>is canceled</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>We have canceled your booking to <code>[ResortName]</code>. The details are attached.<br><br><strong>See my booking</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>Your booking 48213 is canceled</strong><br><br>Dear Anna,<br><br>We have canceled your booking to Alanya. The details are attached.<br><br><strong>See my booking</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
