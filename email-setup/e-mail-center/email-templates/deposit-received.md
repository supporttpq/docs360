---
description: Thanks the customer for the deposit, and tells them when the rest is due.
---

# Deposit received

| Key facts        |                                                             |
| ---------------- | ----------------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses         |
| How often        | Once for each booking                                       |
| Wait             | None. Delay Minutes has no effect                           |
| Attached         | Nothing                                                     |
| If sending fails | Tried again at every check, until the booking is fully paid |
| Template used    | The brand of the booking                                    |

## When it's sent

Tourpaq sends the email when all of these are true:

* The deposit is paid.
* The booking isn't fully paid.
* The booking has the status **OK**.
* It isn't a last-minute (LMS) booking.
* **Full payment received** wasn't sent.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**All paid deposits are waiting**

Every booking with a paid deposit and a missing final payment gets the email at the next check, however long ago the deposit was paid.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[ResortName]`                                                                                         |
| Payment | `[RestPaymentDueDate]`                                                                                 |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` to show what is paid and what is missing.

## Example

| You write                                                                                                                                                                                                                                                                                                                            | The customer gets                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>We have received your deposit</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Thank you. We have received the deposit for your trip to <code>[ResortName]</code>. The rest is due on <code>[RestPaymentDueDate]</code>.<br><br><strong>See my booking</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>We have received your deposit</strong><br><br>Dear Anna,<br><br>Thank you. We have received the deposit for your trip to Alanya. The rest is due on 30-04-2027.<br><br><strong>See my booking</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
