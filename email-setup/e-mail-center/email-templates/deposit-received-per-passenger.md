---
description: Thanks one passenger for the deposit, when the passengers pay their own share.
---

# Deposit received per passenger

| Key facts        |                                                                           |
| ---------------- | ------------------------------------------------------------------------- |
| Sent to          | The passenger, at the email address in the passenger details. No CC       |
| How often        | Once for each passenger                                                   |
| Wait             | None. Delay Minutes has no effect                                         |
| Attached         | Nothing                                                                   |
| If sending fails | Tried again at every check, until the passenger has paid their full share |
| Template used    | The brand of the booking                                                  |

## When it's sent

Tourpaq sends the email when all of these are true:

* The passenger pays their own share and has an email address.
* The passenger's deposit is paid, but not the full share.
* The booking has the status **OK**.
* It isn't a last-minute (LMS) booking.
* The passenger didn't get the email before.

## When you activate the template

{% hint style="warning" %}
**All passengers with a paid deposit are waiting**

Every passenger who has paid the deposit, but not the full share, gets the email at the next check, however long ago it was paid.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[ResortName]`                                                                                         |
| Payment | `[RestPaymentDueDate]`                                                                                 |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

`[CustomerFirstName]` and `[CustomerLastName]` are the passenger who gets the email, not the customer on the booking. For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]`. The link is personal: it opens the booking for that passenger.

## Example

| You write                                                                                                                                                                                                                                                                                                                             | The passenger gets                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>We have received your deposit</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Thank you. We have received your deposit for the trip to <code>[ResortName]</code>. The rest is due on <code>[RestPaymentDueDate]</code>.<br><br><strong>See my payments</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>We have received your deposit</strong><br><br>Dear Anna,<br><br>Thank you. We have received your deposit for the trip to Alanya. The rest is due on 30-04-2027.<br><br><strong>See my payments</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
