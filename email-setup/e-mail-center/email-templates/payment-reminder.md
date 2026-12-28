---
description: Reminds the customer of a payment that is overdue.
---

# Payment reminder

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

* The due date plus the days in **When to Send** has passed.
* The unpaid amount is above the **Payment reminder tolerance** in System Setup.
* The booking has the status **OK**.
* The departure date is today or later.
* It isn't a last-minute (LMS) booking.
* **Full payment received** wasn't sent.

## When you activate the template

{% hint style="warning" %}
**All overdue payments are waiting, without a limit**

Every customer with an overdue payment and a future departure gets the reminder at the next check, however long ago the payment was due. Each customer gets one email, also with several overdue payments. The days in **When to Send** don't limit the queue.
{% endhint %}

**Example:** You activate the template on 10 June. A customer with a trip in August and a deposit that was due in January gets the reminder.

## The three payment reminders

| Email              | Sent                                                                       | For                                |
| ------------------ | -------------------------------------------------------------------------- | ---------------------------------- |
| Payment preminder  | Before the due date                                                        | Second and final payment           |
| Payment reminder   | After the due date                                                         | Deposit, second, and final payment |
| Payment ReReminder | After the due date, only if Payment reminder was sent for the same payment | Deposit, second, and final payment |

{% hint style="info" %}
**Example**

When to Send is 3 days **After**. The final payment was due on 1 April. The customer gets the reminder on 4 April. If two payments are overdue at that time, the customer gets one email.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[PriceListTrAllDate]` `[HotelName]` `[ResortName]`                                                    |
| Payment | `[DepositDueDate]` `[SecondPaymentDueDate]` `[RestPaymentDueDate]`                                     |
| Links   | `[Hash-key-link]` `[ConfirmationLink]`                                                                 |

The email doesn't know which of the payments is overdue. Write a text that fits all three, and let the customer see the amount in the Customer Center. For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` with a text such as "Pay now". The customer pays in the Customer Center, without a login.

## Example

| You write                                                                                                                                                                                                                                                                                                                                                      | The customer gets                                                                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <p><strong>Payment for booking</strong> <code>[BookingNumber]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>We haven't received your payment for the trip to <code>[ResortName]</code> on <code>[PriceListTrAllDate]</code>. You can see the amount and pay online.<br><br><strong>Pay now</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>Payment for booking 48213</strong><br><br>Dear Anna,<br><br>We haven't received your payment for the trip to Alanya on 14-06-2027. You can see the amount and pay online.<br><br><strong>Pay now</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
