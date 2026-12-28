---
description: Lets each passenger pay their own share. You send it from the booking.
---

# Individual Payment Email

| Key facts        |                                                                     |
| ---------------- | ------------------------------------------------------------------- |
| Sent to          | The passenger, at the email address in the passenger details. No CC |
| How often        | Each time you send it                                               |
| Wait             | None. Delay Minutes has no effect                                   |
| Attached         | Ticket                                                              |
| If sending fails | Up to five attempts within 7 days                                   |
| Template used    | The brand of the booking                                            |
| Needs            | Individual Payments. Without it, you don't see the type             |

## When it's sent

You send the email yourself:

1. Open the booking and click **Individual Payments**.
2. Select the passengers.
3. Send the email. Passengers without an email address don't get it.

## When you activate the template

{% hint style="info" %}
**No emails are waiting**

Nothing is sent when you activate the template. The next email goes out when you send it.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[PriceListTrAllDate]` `[HotelName]` `[ResortName]` `[StayStartDate]` `[StayEndDate]`                  |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

`[CustomerFirstName]` and `[CustomerLastName]` are the passenger who gets the email, not the customer on the booking. For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` with a text such as "Pay my share". The link is personal: it opens the booking for that passenger.

## Example

| You write                                                                                                                                                                                                                                                                                                                                          | The passenger gets                                                                                                                                                                                               |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Pay your share of the trip to</strong> <code>[ResortName]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Your trip to <code>[ResortName]</code> on <code>[PriceListTrAllDate]</code> is booked. Here you can see and pay your own share.<br><br><strong>Pay my share</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>Pay your share of the trip to Alanya</strong><br><br>Dear Anna,<br><br>Your trip to Alanya on 14-06-2027 is booked. Here you can see and pay your own share.<br><br><strong>Pay my share</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
