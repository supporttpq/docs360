---
description: Sends the Seats vs Beds report by a schedule.
---

# Seats vs Beds Reporting

| Key facts        |                                                                                           |
| ---------------- | ----------------------------------------------------------------------------------------- |
| Sent to          | The email address in the schedule                                                         |
| How often        | Once for each schedule and scheduled day                                                  |
| Wait             | None. Delay Minutes has no effect                                                         |
| Attached         | The report                                                                                |
| If sending fails | Tried again for about 45 minutes after the scheduled time, then on the next scheduled day |
| Template used    | The brand you select in the schedule                                                      |

## When it's sent

Tourpaq sends the email when all of these are true:

* The **Communication** tab of the Seats vs. Beds overview has a schedule with an email address.
* The schedule isn't paused.
* The template of the brand in the schedule is active.

## When you activate the template

{% hint style="info" %}
**No emails are waiting**

The first email goes out at the next scheduled time. Lists that were missed while the template was inactive aren't sent afterwards.
{% endhint %}

## Variables

| Group | Variables       |
| ----- | --------------- |
| Email | `[CurrentDate]` |

The email isn't about a booking. Variables such as `[BookingNumber]` and `[Hash-key-link]` aren't filled in. For what each one becomes, see [Variables](../variables.md).

## Example

| You write                                                                                                                           | The recipient gets                                                                                                        |
| ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Seats vs Beds,</strong> <code>[CurrentDate]</code><br><br>Hello,<br><br>Attached is the latest Seats vs Beds report.</p> | <p><strong>Seats vs Beds, 28-12-2026 09:15</strong><br><br>Hello,<br><br>Attached is the latest Seats vs Beds report.</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
