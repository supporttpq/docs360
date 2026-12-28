---
description: Reminds the customer of a payment before it's due.
---

# Payment preminder

| Key facts        |                                                                              |
| ---------------- | ---------------------------------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses                          |
| How often        | Once for each payment: second payment and final payment. Not for the deposit |
| Wait             | Twice the Delay Minutes after the last change                                |
| Attached         | Nothing                                                                      |
| If sending fails | Tried again at every check, until the due date                               |
| Template used    | The brand of the booking                                                     |

## When it's sent

Tourpaq sends the email when all of these are true:

* The second or the final payment is due within the days in **When to Send**.
* That payment isn't paid.
* The booking has a price above 0.
* The booking has the status **OK**.
* The departure date is today or later.
* It isn't a last-minute (LMS) booking.
* The email wasn't sent for this payment.

## When you activate the template

{% hint style="warning" %}
**Payments that are due soon are waiting**

Every customer with an unpaid second or final payment that is due within the days in **When to Send** gets the email at the next check.
{% endhint %}

**Example:** When to Send is 5 days **Before**. You activate the template on 10 June. Customers with a payment due from 10 June to 15 June get the email.

## Good to know

After the due date, [Payment reminder](payment-reminder.md) takes over. See the three reminders side by side on that page.

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[PriceListTrAllDate]` `[HotelName]` `[ResortName]`                                                    |
| Payment | `[DepositDueDate]` `[SecondPaymentDueDate]` `[RestPaymentDueDate]`                                     |
| Links   | `[Hash-key-link]` `[ConfirmationLink]`                                                                 |

The email doesn't know which of the two payments is due. Write a text that fits both. For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` with a text such as "Pay now". The customer pays in the Customer Center, without a login.

## Example

| You write                                                                                                                                                                                                                                                                                                                                                | The customer gets                                                                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <p><strong>Your payment for booking</strong> <code>[BookingNumber]</code> <strong>is due soon</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>The next payment for your trip to <code>[ResortName]</code> is due soon. You can see the amount and pay online.<br><br><strong>Pay now</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>Your payment for booking 48213 is due soon</strong><br><br>Dear Anna,<br><br>The next payment for your trip to Alanya is due soon. You can see the amount and pay online.<br><br><strong>Pay now</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
