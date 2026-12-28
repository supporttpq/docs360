---
description: Asks a hotel for more rooms on a date that is sold out.
---

# Request more rooms

| Key facts        |                                                                                     |
| ---------------- | ----------------------------------------------------------------------------------- |
| Sent to          | The reservation address of the hotel. If it's blank, the email address of the hotel |
| How often        | Each time you send it                                                               |
| Wait             | None. Delay Minutes has no effect                                                   |
| Attached         | Nothing                                                                             |
| If sending fails | Up to five attempts within 7 days                                                   |
| Template used    | The brand of the price list                                                         |
| Replies go to    | The contact email of the brand                                                      |

## When it's sent

You send the email yourself:

1. On the **Dashboard**, open the notification **Hotel Sold Out**.
2. Select the dates and rooms you need.
3. Click **Request rooms**. The hotel gets one email for each line.

## When you activate the template

{% hint style="info" %}
**No emails are waiting**

Nothing is sent when you activate the template. The next email goes out when you send it.
{% endhint %}

## Variables

| Group   | Variables                                                        |
| ------- | ---------------------------------------------------------------- |
| Request | `[HotelName]` `[RoomCode]` `[ResortName]` `[PriceListTrAllDate]` |
| Email   | `[CurrentDate]`                                                  |

Include `[RoomCode]` and `[PriceListTrAllDate]`, so the hotel knows what you ask for. `[PriceListTrAllDate]` is the date of the sold-out price list. For what each one becomes, see [Variables](../variables.md).

## Example

| You write                                                                                                                                                                                                             | The hotel gets                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>More rooms at</strong> <code>[HotelName]</code>?<br><br>Dear partner,<br><br>We are sold out of room type <code>[RoomCode]</code> on <code>[PriceListTrAllDate]</code>. Do you have more rooms for us?</p> | <p><strong>More rooms at Hotel Sunrise?</strong><br><br>Dear partner,<br><br>We are sold out of room type A2 on 14-06-2027. Do you have more rooms for us?</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
