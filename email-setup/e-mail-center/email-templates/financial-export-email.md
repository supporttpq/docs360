---
description: Sends the financial export to your own finance team by a schedule.
---

# Financial Export Email

| Key facts        |                                                                                                           |
| ---------------- | --------------------------------------------------------------------------------------------------------- |
| Sent to          | The addresses in **Financial Export e-mail address(es)** in System Setup. Each address gets its own email |
| How often        | By the schedule                                                                                           |
| Wait             | None. Delay Minutes has no effect                                                                         |
| Attached         | A zip file with the export, as Excel or CSV                                                               |
| If sending fails | Sent at the next scheduled time                                                                           |
| Template used    | The first brand of the company                                                                            |
| Needs            | Tourpaq Support turns the export on the first time                                                        |

## When it's sent

Tourpaq sends the email when all of these are true:

* The addresses and the start dates are set in System Setup.
* The template of the first brand is active.

## When you activate the template

{% hint style="info" %}
**No emails are waiting**

The first email goes out at the next scheduled time, with all bookings since the start date.
{% endhint %}

## Set it up on the first brand

The export covers all brands. Tourpaq uses only the template of the company's first brand, and ignores templates on other brands.

## What the email contains

* The export has all bookings made from the start date until today. Canceled and moved bookings aren't included.
* Tourpaq adds the turnover, the cost, and the number of passengers after your text.

## Variables

| Group | Variables       |
| ----- | --------------- |
| Email | `[CurrentDate]` |

The email isn't about a booking. Variables such as `[BookingNumber]` and `[Hash-key-link]` aren't filled in. For what each one becomes, see [Variables](../variables.md).

## Example

| You write                                                                                                                          | The finance team gets                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| <p><strong>Financial export,</strong> <code>[CurrentDate]</code><br><br>Hello,<br><br>Attached is the latest financial export.</p> | <p><strong>Financial export, 28-12-2026 09:15</strong><br><br>Hello,<br><br>Attached is the latest financial export.</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
