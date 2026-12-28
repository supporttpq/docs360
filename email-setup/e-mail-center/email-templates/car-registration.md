---
description: Confirms the registration number that a passenger has given for an extra.
---

# CarRegistration

| Key facts        |                                                                            |
| ---------------- | -------------------------------------------------------------------------- |
| Sent to          | The passenger, or the customer if the passenger has no valid email address |
| How often        | Once for each passenger and extra                                          |
| Wait             | None. Delay Minutes has no effect                                          |
| Attached         | Nothing                                                                    |
| If sending fails | Tried again at every check, until the check-in                             |
| Template used    | The brand of the booking                                                   |

## When it's sent

Tourpaq sends the email when all of these are true:

* The extra has the attribute **Car registration**, and **Send Car Registration Email** is on in the **Attributes** tab of the extra.
* The registration number is filled in.
* The check-in is after today.
* The passenger isn't canceled.
* The passenger didn't get the email for this extra before.

## When you activate the template

{% hint style="warning" %}
**All registration numbers for future check-ins are waiting**

Every passenger with a filled-in registration number and a check-in after today gets the email at the next check.
{% endhint %}

## Variables

| Group   | Variables                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------ |
| Booking | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]` |
| Car     | `[CarRegistration]`                                                                                    |
| Links   | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`            |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[Hash-key-link]`, so the passenger can correct the number.

## Example

| You write                                                                                                                                                                                                                                                                                                  | The passenger gets                                                                                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>We have registered your car</strong><br><br>Hello,<br><br>We have registered <code>[CarRegistration]</code> on booking <code>[BookingNumber]</code>. Is the number wrong? Correct it before you travel.<br><br><strong>Correct the number</strong><br>links to <code>[Hash-key-link]</code></p> | <p><strong>We have registered your car</strong><br><br>Hello,<br><br>We have registered AB 12 345 on booking 48213. Is the number wrong? Correct it before you travel.<br><br><strong>Correct the number</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
