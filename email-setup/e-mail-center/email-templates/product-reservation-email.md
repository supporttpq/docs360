---
description: Confirms a parking reservation, with the code and the times.
---

# Product Reservation Email

| Key facts        |                                                                           |
| ---------------- | ------------------------------------------------------------------------- |
| Sent to          | The email address on the reservation, or the customer if it has none      |
| How often        | Once for each reservation                                                 |
| Wait             | 20 minutes after the reservation is reported. Delay Minutes has no effect |
| Attached         | Nothing                                                                   |
| If sending fails | Tried again at every check, until the parking starts                      |
| Template used    | The brand of the booking                                                  |

## When it's sent

Tourpaq sends the email when all of these are true:

* The parking provider has accepted the reservation, and it has a reference number.
* The reservation isn't canceled.
* The registration number of the car is filled in.
* The check-in is today or later.
* The booking has the status **OK**.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**All reservations that haven't started are waiting**

Every successful reservation with a check-in today or later gets the email at the next check.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[PriceListTrAllDate]`                                                                                 |
| Parking | `[Product]` `[ConfirmationCode]` `[EntryDateTime]` `[ExitDateTime]` `[CarRegistration]`                |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

In this email, `[PriceListTrAllDate]` is the day the parking starts. For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]`, so the customer can correct the registration number.

## Example

| You write                                                                                                                                                                                                                                                                                                                                                         | The customer gets                                                                                                                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Your parking is reserved</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Your parking for <code>[CarRegistration]</code> is reserved from <code>[EntryDateTime]</code> to <code>[ExitDateTime]</code>. Your code is <code>[ConfirmationCode]</code>.<br><br><strong>See my booking</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>Your parking is reserved</strong><br><br>Dear Anna,<br><br>Your parking for AB 12 345 is reserved from 14-06-27 05:00 to 21-06-27 16:00. Your code is PK-7741.<br><br><strong>See my booking</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
