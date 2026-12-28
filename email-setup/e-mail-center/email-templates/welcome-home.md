---
description: >-
  Thanks the customer after the trip, and can ask them to answer your
  questionnaire.
---

# Welcome home

| Key facts        |                                                       |
| ---------------- | ----------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses   |
| How often        | Once for each booking                                 |
| Wait             | The days in When to Send. Delay Minutes has no effect |
| Attached         | Nothing                                               |
| If sending fails | Tried again at every check, for 7 days                |
| Template used    | The brand of the booking                              |

## When it's sent

Tourpaq sends the email when all of these are true:

* The number of days in **When to Send** has passed since the return day. With 2 days **After**, a customer who returns on 21 June gets the email on 23 June.
* The booking has the status **OK**.
* The booking has a return day and a stay.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**Customers from 7 return days are waiting**

Customers get the email if they returned on the day set in **When to Send**, or in the 6 days before it. Customers who came home earlier never get it.
{% endhint %}

**Example:** When to Send is 2 days **After**. You activate the template on 10 June. Customers who returned from 2 June to 8 June get the email.

## Good to know

To remind customers who don't answer the questionnaire, also set up **Welcome Home Reminder**, with more days in **When to Send**.

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[HotelName]` `[RoomCode]` `[ResortName]`                                                              |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` with a text such as "Tell us about your trip". The customer doesn't need a login.

## Example

| You write                                                                                                                                                                                                                                                                                                                               | The customer gets                                                                                                                                                                                                                    |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <p><strong>Welcome home from</strong> <code>[ResortName]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Welcome home. We hope you had a good stay at <code>[HotelName]</code>. Will you help us by answering a few questions?<br><br><strong>Tell us about your trip</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>Welcome home from Alanya</strong><br><br>Dear Anna,<br><br>Welcome home. We hope you had a good stay at Hotel Sunrise. Will you help us by answering a few questions?<br><br><strong>Tell us about your trip</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
