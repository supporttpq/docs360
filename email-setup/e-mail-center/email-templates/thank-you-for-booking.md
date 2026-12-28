---
description: >-
  The order confirmation. The customer gets it with the ticket, shortly after
  the booking is made.
---

# Thank you for booking

| Key facts        |                                                                    |
| ---------------- | ------------------------------------------------------------------ |
| Sent to          | The customer, with CC to the booking's CC addresses                |
| How often        | Once for each booking                                              |
| Wait             | Delay Minutes after the last change. Web Booking: about one minute |
| Attached         | Ticket                                                             |
| If sending fails | Tried again at every check, up to 7 days after the booking date    |
| Template used    | The brand of the booking                                           |

## When it's sent

Tourpaq sends the email when all of these are true:

* The booking has the status **OK**.
* It was made in the last 7 days.
* The departure date is today or later.
* It isn't a last-minute (LMS) booking.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**Bookings from the last 7 days are waiting**

Every booking made in the last 7 days that meets the conditions gets the email at the next check. Older bookings don't.
{% endhint %}

**Example:** You activate the template on 10 June. Customers who booked from 3 June get the email, also if you already confirmed the booking in another way.

## Good to know

* **Don't send it:** select **Don't Send Ticket** before you save the booking for the first time.
* **Send it again:** click **Send Order Confirmation** on the booking, up to 7 days after the booking date. After that, use **Send Mail**, which sends [Booking updated](booking-updated.md).
* Changes you make before the email goes out are included. The customer doesn't get a Booking updated email for them.

## Variables

| Group   | Variables                                                                                                          |
| ------- | ------------------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]`             |
| Trip    | `[PriceListTrAllDate]` `[HotelName]` `[ResortName]` `[StayStartDate]` `[StayEndDate]`                              |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]` `[HotelAgencySiteURL]` |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` with a text such as "Open my booking". Add `[Hash-key-link-options]` if you want to sell extras in the same email.

## Example

| You write                                                                                                                                                                                                                                                                                                                                                                                            | The customer gets                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Your booking</strong> <code>[BookingNumber]</code> <strong>to</strong> <code>[ResortName]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Thank you for your booking. You leave on <code>[PriceListTrAllDate]</code>, and you stay at <code>[HotelName]</code>. Your ticket is attached.<br><br><strong>Open my booking</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>Your booking 48213 to Alanya</strong><br><br>Dear Anna,<br><br>Thank you for your booking. You leave on 14-06-2027, and you stay at Hotel Sunrise. Your ticket is attached.<br><br><strong>Open my booking</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
