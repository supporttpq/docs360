---
description: Asks the customer to answer a questionnaire right after the deposit is paid.
---

# Questionnaire After Deposit Paid

| Key facts        |                                                             |
| ---------------- | ----------------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses         |
| How often        | Once for each booking                                       |
| Wait             | None. Delay Minutes has no effect                           |
| Attached         | Nothing                                                     |
| If sending fails | Tried again at every check, until the day after the payment |
| Template used    | The brand of the booking                                    |

## When it's sent

Tourpaq sends the email when all of these are true:

* The deposit was paid today or yesterday, and it's above 0.
* The customer already got [Thank you for booking](thank-you-for-booking.md).
* The booking has the status **OK**.
* The departure date is after today.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**Deposits from today and yesterday are waiting**

Customers who paid the deposit earlier never get the email.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[HotelName]` `[RoomCode]` `[ResortName]`                                                              |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` with a text such as "Answer the questions". The customer doesn't need a login.

## Example

| You write                                                                                                                                                                                                                                                                                           | The customer gets                                                                                                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Help us plan your trip to</strong> <code>[ResortName]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Thank you for your payment. Will you answer a few questions about your trip?<br><br><strong>Answer the questions</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>Help us plan your trip to Alanya</strong><br><br>Dear Anna,<br><br>Thank you for your payment. Will you answer a few questions about your trip?<br><br><strong>Answer the questions</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
