---
description: >-
  Tells the customer that they are on the wait list, and that the trip isn't
  confirmed yet.
---

# Wait list booking

| Key facts        |                                                                    |
| ---------------- | ------------------------------------------------------------------ |
| Sent to          | The customer, with CC to the booking's CC addresses                |
| How often        | Once for each booking                                              |
| Wait             | Delay Minutes after the last change. Web Booking: about one minute |
| Attached         | Nothing                                                            |
| If sending fails | Tried again at every check, until the trip has started             |
| Template used    | The brand of the booking                                           |

## When it's sent

Tourpaq sends the email when all of these are true:

* The booking has the status **WL**.
* The departure date is today or later.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**All wait list bookings are waiting**

Every booking with the status WL and a future departure gets the email at the next check, however old the booking is.
{% endhint %}

## Good to know

When the booking gets the status **OK**, the customer gets [Thank you for booking](thank-you-for-booking.md), if the booking is no more than 7 days old. For an older booking, send the confirmation yourself with **Send Mail**.

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[PriceListTrAllDate]` `[HotelName]` `[ResortName]`                                                    |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` to show the request.

## Example

| You write                                                                                                                                                                                                                                                                                                                                                                          | The customer gets                                                                                                                                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>You are on the wait list for</strong> <code>[ResortName]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>You are on the wait list for <code>[HotelName]</code> on <code>[PriceListTrAllDate]</code>. The trip isn't confirmed yet. We contact you when a place is free.<br><br><strong>See my request</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>You are on the wait list for Alanya</strong><br><br>Dear Anna,<br><br>You are on the wait list for Hotel Sunrise on 14-06-2027. The trip isn't confirmed yet. We contact you when a place is free.<br><br><strong>See my request</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
