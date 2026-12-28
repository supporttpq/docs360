---
description: >-
  Sends an airline or another transport supplier the passenger list, by the
  schedule on the transport.
---

# Reporting Schedule Communication

| Key facts        |                                                                    |
| ---------------- | ------------------------------------------------------------------ |
| Sent to          | The email address in the schedule                                  |
| How often        | Once for each schedule and departure                               |
| Wait             | None. Delay Minutes has no effect                                  |
| Attached         | The passenger list. Some formats put the list in the email instead |
| If sending fails | Tried again for about 15 minutes after the scheduled time          |
| Template used    | The first brand of the company                                     |

## When it's sent

Tourpaq sends the email when all of these are true:

* The transport or the transport supplier has a schedule with an email address in the **Communication** tab.
* A departure matches the schedule.
* The template of the first brand is active.

## When you activate the template

{% hint style="info" %}
**No emails are waiting**

The first email goes out at the next scheduled time. Lists that were missed while the template was inactive aren't sent afterwards.
{% endhint %}

## Good to know

* Some suppliers read the email with a program. If the list is in the email, it replaces your text.
* A list of passenger changes (ADL) also uses the sender of this template. The list replaces your text.

## Set it up on the first brand

A departure can have passengers from several brands. Tourpaq uses only the template of the company's first brand, and ignores templates on other brands.

## Variables

| Group | Variables       |
| ----- | --------------- |
| Email | `[CurrentDate]` |

The email isn't about a booking. Variables such as `[BookingNumber]` and `[Hash-key-link]` aren't filled in. For what each one becomes, see [Variables](../variables.md).

## Example

| You write                                                                                          | The transport supplier gets                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| <p><strong>Passenger list</strong><br><br>Dear partner,<br><br>Attached is the passenger list.</p> | <p><strong>Passenger list</strong><br><br>Dear partner,<br><br>Attached is the passenger list.</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
