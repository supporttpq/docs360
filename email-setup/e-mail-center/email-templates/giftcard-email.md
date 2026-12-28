---
description: Sends the gift card to the person who paid for it.
---

# Giftcard Email

| Key facts        |                                                                |
| ---------------- | -------------------------------------------------------------- |
| Sent to          | The address in **Payer Email** on the gift card                |
| How often        | Once when the card is paid, and each time you send it yourself |
| Wait             | Up to 10 minutes after the payment                             |
| Attached         | The gift card                                                  |
| If sending fails | Tried again at every check, for 7 days                         |
| Template used    | The brand of the gift card                                     |

## When it's sent

Tourpaq sends the email when all of these are true:

* The gift card is paid.
* The card has an address in **Payer Email**.
* The template was active when the card was paid.

## When you activate the template

{% hint style="info" %}
**No emails are waiting**

Cards that were paid while the template was inactive aren't sent afterwards. Open the card and click **Send Mail to Payer**.
{% endhint %}

## Send it again

Open the gift card and click **Send Mail to Payer**. The card must be paid.

## Variables

| Group     | Variables        |
| --------- | ---------------- |
| Gift card | `[CustomerName]` |

`[CustomerName]` is the person who receives the gift, not the person who paid. No other variables are filled in. For what each one becomes, see [Variables](../variables.md).

## Example

| You write                                                                                                                                                                      | The payer gets                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Your gift card</strong><br><br>Hello,<br><br>Thank you for buying a gift card for <code>[CustomerName]</code>. The card is attached, ready to print or forward.</p> | <p><strong>Your gift card</strong><br><br>Hello,<br><br>Thank you for buying a gift card for Maria Lind. The card is attached, ready to print or forward.</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
