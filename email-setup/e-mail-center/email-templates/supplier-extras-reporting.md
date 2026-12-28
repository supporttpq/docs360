---
description: >-
  Sends a supplier one list for all their extras, by a schedule that you set on
  the supplier.
---

# Supplier Extras Reporting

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

* The supplier has a schedule for extras with an email address.
* The list has data, or **Empty List** is selected in the schedule.
* The template of the first brand is active.

## When you activate the template

{% hint style="info" %}
**No emails are waiting**

The first email goes out at the next scheduled time. Lists that were missed while the template was inactive aren't sent afterwards.
{% endhint %}

## Set it up on the first brand

A list can cover several brands. Tourpaq uses only the template of the company's first brand, and ignores templates on other brands.

## Variables

| Group | Variables       |
| ----- | --------------- |
| Email | `[CurrentDate]` |

The email isn't about a booking. Variables such as `[BookingNumber]` and `[Hash-key-link]` aren't filled in. For what each one becomes, see [Variables](../variables.md).

## Example

| You write                                                                                                                                 | The supplier gets                                                                                                               |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>List of</strong> <code>[CurrentDate]</code><br><br>Dear partner,<br><br>Attached is the latest list for all your services.</p> | <p><strong>List of 28-12-2026 09:15</strong><br><br>Dear partner,<br><br>Attached is the latest list for all your services.</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
