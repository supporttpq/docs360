---
description: Tells the customer that the booking was changed, with an updated ticket.
---

# Booking updated

| Key facts        |                                                                  |
| ---------------- | ---------------------------------------------------------------- |
| Sent to          | The customer, with CC to the booking's CC addresses              |
| How often        | After every change. Changes made within the delay give one email |
| Wait             | Delay Minutes after the last change                              |
| Attached         | Ticket                                                           |
| If sending fails | Tried again at every check, up to 7 days after the last change   |
| Template used    | The brand of the booking                                         |

## When it's sent

Tourpaq sends the email when all of these are true:

* The customer already got [Thank you for booking](thank-you-for-booking.md).
* The booking was changed in the last 7 days. Passenger and customer details count too.
* The booking has the status **OK**.
* The departure date is today or later.

## When you activate the template

{% hint style="warning" %}
**Changes from the last 7 days are waiting**

Every booking that was changed in the last 7 days, and not emailed about it, gets one email at the next check. Earlier changes are never sent.
{% endhint %}

**Example:** A booking was changed on 2 June and on 8 June. You activate the template on 10 June. The customer gets one email.

## Good to know

* **Don't send it:** select **Don't Send Ticket** each time you save. The checkbox is cleared after every save.
* **Send it yourself:** click **Send Mail** on the booking. The customer gets this email even if nothing changed, so write a text that fits both cases.
* A change of flight has its own email: [Flight Changes Email](flight-changes-email.md).

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[PriceListTrAllDate]` `[HotelName]` `[ResortName]` `[StayStartDate]` `[StayEndDate]`                  |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]`, so the customer can check the change.

## Example

| You write                                                                                                                                                                                                                                                                                                                                                  | The customer gets                                                                                                                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Your booking</strong> <code>[BookingNumber]</code> <strong>is updated</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Here is the latest version of your booking to <code>[ResortName]</code>. The attached ticket replaces the one you have.<br><br><strong>See my booking</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>Your booking 48213 is updated</strong><br><br>Dear Anna,<br><br>Here is the latest version of your booking to Alanya. The attached ticket replaces the one you have.<br><br><strong>See my booking</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
