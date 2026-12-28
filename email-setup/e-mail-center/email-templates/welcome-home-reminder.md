---
description: Reminds customers who haven't answered the questionnaire after the trip.
---

# Welcome Home Reminder

| Key facts        |                                                                |
| ---------------- | -------------------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses            |
| How often        | Once for each booking                                          |
| Wait             | The days in When to Send. Delay Minutes has no effect          |
| Attached         | Nothing                                                        |
| If sending fails | Tried again at every check that day. After that, it isn't sent |
| Template used    | The brand of the booking                                       |

## When it's sent

Tourpaq sends the email when all of these are true:

* The return day was exactly the number of days in **When to Send** ago.
* Not every passenger has answered the questionnaire. Infants don't count.
* The booking has the status **OK**.
* The booking has a stay.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**Customers from one return day are waiting**

Only customers who returned exactly the number of days in **When to Send** ago get the email. Customers who came home earlier never get it.
{% endhint %}

**Example:** When to Send is 10 days **After**. You activate the template on 20 June. Customers who returned on 10 June get the email.

## Good to know

Use more days than in [Welcome home](welcome-home.md), so customers have time to answer the first email.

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

| You write                                                                                                                                                                                                                                                                                                                           | The customer gets                                                                                                                                                                                                                |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>How was your trip to</strong> <code>[ResortName]</code>?<br><br>Dear <code>[CustomerFirstName]</code>,<br><br>We hope you had a good stay at <code>[HotelName]</code>. It takes only a few minutes to answer our questions.<br><br><strong>Tell us about your trip</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>How was your trip to Alanya?</strong><br><br>Dear Anna,<br><br>We hope you had a good stay at Hotel Sunrise. It takes only a few minutes to answer our questions.<br><br><strong>Tell us about your trip</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
