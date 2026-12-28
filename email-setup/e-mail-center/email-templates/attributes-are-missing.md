---
description: >-
  Asks the customer for details that an extra needs, such as a shoe size for ski
  rental.
---

# Attributes are missing

| Key facts        |                                                        |
| ---------------- | ------------------------------------------------------ |
| Sent to          | The customer, with CC to the booking's CC addresses    |
| How often        | Once for each booking                                  |
| Wait             | Delay Minutes after the last change                    |
| Attached         | Nothing                                                |
| If sending fails | Tried again at every check, until the trip has started |
| Template used    | The brand of the booking                               |

## When it's sent

Tourpaq sends the email when all of these are true:

* A passenger has an extra with a required attribute that isn't filled in.
* The payment is far enough. Departure within 30 days: the deposit is paid. Later departure: the booking is fully paid.
* The booking has the status **OK**.
* The departure date is today or later.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**All bookings with missing details are waiting**

Every booking with a future departure that meets the conditions gets the email at the next check, however old the booking is.
{% endhint %}

## Good to know

The customer gets the email only once. If the details are still missing close to departure, contact the customer yourself.

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[HotelName]` `[ResortName]`                                                                           |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` with a text such as "Fill in the details".

## Example

| You write                                                                                                                                                                                                                                                                                                                              | The customer gets                                                                                                                                                                                                       |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>We need a few details for booking</strong> <code>[BookingNumber]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>We need some more information about the extras you booked for your trip to <code>[ResortName]</code>.<br><br><strong>Fill in the details</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>We need a few details for booking 48213</strong><br><br>Dear Anna,<br><br>We need some more information about the extras you booked for your trip to Alanya.<br><br><strong>Fill in the details</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
