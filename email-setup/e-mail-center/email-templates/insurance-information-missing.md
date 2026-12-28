---
description: >-
  Asks the customer for the insurance details of passengers who use their own
  insurance.
---

# Insurance information missing

| Key facts        |                                                         |
| ---------------- | ------------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses     |
| How often        | Once for each booking                                   |
| Wait             | 14 days after booking. Delay Minutes has no effect      |
| Attached         | Nothing                                                 |
| If sending fails | Tried again at every check, up to 60 days after booking |
| Template used    | The brand of the booking                                |

## When it's sent

Tourpaq sends the email when all of these are true:

* A passenger uses their own insurance, and both the company and the policy number are blank. Infants and canceled passengers don't count.
* The booking was made 14 to 60 days ago.
* The booking has the status **OK**.
* The departure date is today or later.
* It isn't a last-minute (LMS) booking.
* The email wasn't sent before.

## When you activate the template

{% hint style="warning" %}
**Bookings made 14 to 60 days ago are waiting**

Every booking from this period with missing insurance details gets the email at the next check. Older bookings don't.
{% endhint %}

## Good to know

If the details are still missing 10 days later, the customer can get [Insurance information still missing](insurance-information-still-missing.md).

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[HotelName]` `[RoomCode]` `[ResortName]`                                                              |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` with a text such as "Fill in my insurance".

## Example

| You write                                                                                                                                                                                                                                                                                                                                                                                                      | The customer gets                                                                                                                                                                                                                                                                               |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Insurance details for booking</strong> <code>[BookingNumber]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>You told us that you use your own travel insurance. Fill in the name of the company and the policy number, so we can help you if something happens in <code>[ResortName]</code>.<br><br><strong>Fill in my insurance</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>Insurance details for booking 48213</strong><br><br>Dear Anna,<br><br>You told us that you use your own travel insurance. Fill in the name of the company and the policy number, so we can help you if something happens in Alanya.<br><br><strong>Fill in my insurance</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
