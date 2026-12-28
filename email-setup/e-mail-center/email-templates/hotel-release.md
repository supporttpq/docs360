---
description: Tells a hotel which rooms you give back when a release runs.
---

# Hotel release

| Key facts        |                                                                                   |
| ---------------- | --------------------------------------------------------------------------------- |
| Sent to          | The email address on the release line                                             |
| How often        | Each time a release runs and gives back rooms                                     |
| Wait             | None. Delay Minutes has no effect                                                 |
| Attached         | Nothing. The list of rooms is in the email                                        |
| If sending fails | Check the rooms in **Releases / Stop Sales Log**, and write to the hotel yourself |
| Template used    | The brand of the hotel. Without an active template there, the first brand         |

## When it's sent

Tourpaq sends the email when all of these are true:

* The hotel has a line in its **Releases** tab with an email address.
* The release runs at the time you set, and there are rooms to give back.
* The template is active.

## When you activate the template

{% hint style="info" %}
**No emails are waiting**

The first email goes out the next time a release gives back rooms.
{% endhint %}

## Good to know

* Tourpaq adds the list of rooms and dates after your text.
* The email is sent also when **Cut Down Allotment** is cleared and the rooms stay for sale.

## Variables

Write the text without variables. The list in the email names the hotel, the rooms, and the dates.

## Example

| You write                                                                                                                        | The hotel gets                                                                                                                   |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Released rooms</strong><br><br>Dear partner,<br><br>We release the rooms in the list. You can sell them yourself.</p> | <p><strong>Released rooms</strong><br><br>Dear partner,<br><br>We release the rooms in the list. You can sell them yourself.</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
