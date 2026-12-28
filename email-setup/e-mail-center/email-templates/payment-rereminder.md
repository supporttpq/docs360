---
description: 'The last reminder: the customer got Payment reminder, but hasn''t paid.'
---

# Payment ReReminder

| Key facts        |                                                                     |
| ---------------- | ------------------------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses                 |
| How often        | Once for each payment: deposit, second payment, and final payment   |
| Wait             | Twice the Delay Minutes after the last change                       |
| Attached         | Nothing                                                             |
| If sending fails | Tried again at every check, until it's paid or the trip has started |
| Template used    | The brand of the booking                                            |

## When it's sent

Tourpaq sends the email when all of these are true:

* **Payment reminder** was sent for the same payment.
* The due date plus the days in **When to Send** has passed.
* The unpaid amount is above the **Payment reminder tolerance** in System Setup.
* The booking has the status **OK**.
* The departure date is today or later.
* It isn't a last-minute (LMS) booking.
* **Full payment received** wasn't sent.

## When you activate the template

{% hint style="warning" %}
**Overdue payments that were reminded are waiting**

Every customer who got **Payment reminder** and still hasn't paid gets the email at the next check, if the departure is in the future.
{% endhint %}

{% hint style="info" %}
**Use more days than in Payment reminder**

Both emails count from the due date. With the same number of days, the customer gets them right after each other. Example: 3 days **After** for Payment reminder and 7 days **After** for Payment ReReminder.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[PriceListTrAllDate]` `[HotelName]` `[ResortName]`                                                    |
| Payment | `[DepositDueDate]` `[SecondPaymentDueDate]` `[RestPaymentDueDate]`                                     |
| Links   | `[Hash-key-link]` `[ConfirmationLink]`                                                                 |

The email doesn't know which of the payments is overdue. Write a text that fits all three. For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` with a text such as "Pay now".

## Example

| You write                                                                                                                                                                                                                                                                                                                                                         | The customer gets                                                                                                                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>We still miss your payment for booking</strong> <code>[BookingNumber]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>We wrote to you about your payment for the trip to <code>[ResortName]</code>, but we haven't received it. Pay now to keep your booking.<br><br><strong>Pay now</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>We still miss your payment for booking 48213</strong><br><br>Dear Anna,<br><br>We wrote to you about your payment for the trip to Alanya, but we haven't received it. Pay now to keep your booking.<br><br><strong>Pay now</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
