---
description: Tells your own team that someone has created a stop sale.
---

# Stop sales introduction

| Key facts        |                                                                                 |
| ---------------- | ------------------------------------------------------------------------------- |
| Sent to          | The address in **Stop sale email** in System Setup. You can enter two addresses |
| How often        | Once for each new stop sale                                                     |
| Wait             | None. Delay Minutes has no effect                                               |
| Attached         | Nothing                                                                         |
| If sending fails | Up to five attempts within 7 days                                               |
| Template used    | The first brand of the company                                                  |

## When it's sent

Tourpaq sends the email when all of these are true:

* A user creates a stop sale.
* **Stop sale email** is filled in.

## When you activate the template

{% hint style="info" %}
**No emails are waiting**

Without an active template, Tourpaq sends a standard text. When you activate the template, new stop sales use your text.
{% endhint %}

## Good to know

After your text, Tourpaq adds a table with the dates, the hotel, and the rooms. You don't have to repeat them.

## Set it up on the first brand

A stop sale isn't linked to a brand. Tourpaq uses only the template of the company's first brand, and ignores templates on other brands.

## Variables

| Group | Variables                  |
| ----- | -------------------------- |
| Hotel | `[HotelName]` `[RoomCode]` |

Use the variables in the body, not in the subject. No other variables are filled in. For what each one becomes, see [Variables](../variables.md).

## Example

| You write                                                                                                                                       | Your team gets                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| <p><strong>New stop sale</strong><br><br>Hello,<br><br>There is a new stop sale for <code>[HotelName]</code>, room <code>[RoomCode]</code>.</p> | <p><strong>New stop sale</strong><br><br>Hello,<br><br>There is a new stop sale for Hotel Sunrise, room A2.</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
