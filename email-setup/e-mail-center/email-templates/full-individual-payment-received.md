---
description: Confirms to one passenger that their share is fully paid.
---

# Full Individual Payment Received

| Key facts        |                                                                     |
| ---------------- | ------------------------------------------------------------------- |
| Sent to          | The passenger, at the email address in the passenger details. No CC |
| How often        | Once for each passenger                                             |
| Wait             | None. Delay Minutes has no effect                                   |
| Attached         | Nothing                                                             |
| If sending fails | Tried again at every check, until the passengers are home           |
| Template used    | The brand of the booking                                            |

## When it's sent

Tourpaq sends the email when all of these are true:

* The passenger has paid their full share and has an email address.
* The trip home is after today.
* The booking has the status **OK**.
* The passenger didn't get the email before.

## When you activate the template

{% hint style="warning" %}
**All passengers who have paid are waiting**

Every passenger with a fully paid share gets the email at the next check, if the trip home is still to come.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

`[CustomerFirstName]` and `[CustomerLastName]` are the passenger who gets the email, not the customer on the booking. For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]`. The link is personal: it opens the booking for that passenger.

## Example

| You write                                                                                                                                                                                                                                                     | The passenger gets                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Your share is paid</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Thank you. Your share of booking <code>[BookingNumber]</code> is fully paid.<br><br><strong>See the booking</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>Your share is paid</strong><br><br>Dear Anna,<br><br>Thank you. Your share of booking 48213 is fully paid.<br><br><strong>See the booking</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
