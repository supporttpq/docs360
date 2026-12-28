---
description: An email that you write and send to the bookings you select in All Bookings.
---

# Email sent from view all bookings

| Key facts        |                                                                                |
| ---------------- | ------------------------------------------------------------------------------ |
| Sent to          | The customer, with CC to the booking's CC addresses                            |
| How often        | Each time you send it                                                          |
| Wait             | None. Delay Minutes has no effect                                              |
| Attached         | Ticket, plus your own document. Leave them out with **Don't send attachments** |
| If sending fails | Tried again at every check, for 7 days                                         |
| Template used    | None. You write the text when you send                                         |

## When it's sent

You send the email yourself:

1. Open **All Bookings**, and select the bookings.
2. Open the email dialog, and write the subject and the text. Insert variables from the list.
3. Click **Test** to send the text to the contact email of your brands. Variables aren't filled in in the test.
4. Send the email.

## When you activate the template

{% hint style="info" %}
**No template is needed**

You write the subject and the text in the dialog in All Bookings. A template of this type in the Email Center isn't used.
{% endhint %}

{% hint style="info" %}
**Many bookings**

Select **Don't send attachments** when you write to many bookings. Tourpaq then doesn't have to make a ticket for each one, and the emails go out faster.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Trip    | `[PriceListTrAllDate]` `[HotelName]` `[ResortName]` `[StayStartDate]` `[StayEndDate]`                  |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]` to open the booking, or `[Hash-key-link-options]` to sell extras.

## Example

| You write                                                                                                                                                                                                                                                                                       | The customer gets                                                                                                                                                                            |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>News about your trip to</strong> <code>[ResortName]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>The pool at <code>[HotelName]</code> is closed until noon on the day you arrive.<br><br><strong>See my booking</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>News about your trip to Alanya</strong><br><br>Dear Anna,<br><br>The pool at Hotel Sunrise is closed until noon on the day you arrive.<br><br><strong>See my booking</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
