---
description: >-
  Sends a hotel its rooming list or another hotel list, by a schedule that you
  set on the hotel.
---

# Hotel Reporting

| Key facts        |                                                                                           |
| ---------------- | ----------------------------------------------------------------------------------------- |
| Sent to          | The email address in the schedule                                                         |
| How often        | Once for each schedule and scheduled day                                                  |
| Wait             | None. Delay Minutes has no effect                                                         |
| Attached         | The list you chose in the schedule                                                        |
| If sending fails | Tried again for about 15 minutes after the scheduled time, then on the next scheduled day |
| Template used    | The first brand of the company                                                            |

## When it's sent

Tourpaq sends the email when all of these are true:

* The hotel has a schedule with an email address in its **Communication** tab.
* The hotel has an allotment that ends today or later.
* The list has data, or the schedule is set to send empty lists too.
* The template of the first brand is active.

## When you activate the template

{% hint style="info" %}
**No emails are waiting**

The first email goes out at the next scheduled time. Lists that were missed while the template was inactive aren't sent afterwards.
{% endhint %}

## Set it up on the first brand

Hotel lists cover all brands, so Tourpaq uses only the template of the company's first brand. A Hotel Reporting template on another brand is ignored, also when it's active. If the first brand has no active template, no lists are sent.

## Good to know

One template serves all hotels. Write a text that fits every kind of list, and let the variables name the hotel.

## Variables

| Group | Variables                    |
| ----- | ---------------------------- |
| Hotel | `[HotelName]` `[ResortName]` |
| Email | `[CurrentDate]`              |

The email is about a hotel, not a booking. Variables such as `[BookingNumber]` and `[Hash-key-link]` aren't filled in. For what each one becomes, see [Variables](../variables.md).

## Example

| You write                                                                                                                                                                                                           | The hotel gets                                                                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>List for</strong> <code>[HotelName]</code><br><br>Dear partner,<br><br>Attached is the latest list for <code>[HotelName]</code> in <code>[ResortName]</code>, created on <code>[CurrentDate]</code>.</p> | <p><strong>List for Hotel Sunrise</strong><br><br>Dear partner,<br><br>Attached is the latest list for Hotel Sunrise in Alanya, created on 28-12-2026 09:15.</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
