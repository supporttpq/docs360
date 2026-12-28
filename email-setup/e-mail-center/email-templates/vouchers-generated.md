---
description: >-
  Sends the customer the vouchers for the hotel, extras, and transfers before
  the trip.
---

# Vouchers Generated

| Key facts        |                                                        |
| ---------------- | ------------------------------------------------------ |
| Sent to          | The customer, with CC to the booking's CC addresses    |
| How often        | Once for each booking                                  |
| Wait             | None. Delay Minutes has no effect                      |
| Attached         | All vouchers of the booking                            |
| If sending fails | Tried again at every check, until the trip has started |
| Template used    | The brand of the booking                               |
| Needs            | Vouchers. Without it, you don't see the type           |

## When it's sent

Tourpaq sends the email when all of these are true:

* The departure is within the number of days in **System Setup › Vouchers generation**.
* All vouchers of the booking are made: hotel, extras, and transfers.
* The booking has the status **OK**.
* The departure date is today or later.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**Bookings that depart soon are waiting**

Every booking with finished vouchers and a departure within the days in **Vouchers generation** gets the email at the next check.
{% endhint %}

**Example:** Vouchers generation is 14. You activate the template on 1 June. Customers who depart from 1 June to 15 June get their vouchers that day.

## Send one voucher again

1. Open the booking and click the **Voucher** tab.
2. Check the email address next to the voucher. It can be another address than the customer's.
3. Click **Send** next to the voucher. The email uses this template, with only that voucher attached.

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[HotelName]` `[ResortName]`                                                                           |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link-vouchers]` with a text such as "See my vouchers", so the customer can find them again on the trip.

## Example

| You write                                                                                                                                                                                                                                                                                                                  | The customer gets                                                                                                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Vouchers for your trip to</strong> <code>[ResortName]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Your vouchers are attached. Show them at <code>[HotelName]</code> and when you use your extras.<br><br><strong>See my vouchers</strong><br>links to <code>[Hash-key-link-vouchers]</code></p> | <p><strong>Vouchers for your trip to Alanya</strong><br><br>Dear Anna,<br><br>Your vouchers are attached. Show them at Hotel Sunrise and when you use your extras.<br><br><strong>See my vouchers</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
