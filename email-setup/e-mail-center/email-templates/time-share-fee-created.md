---
description: Tells a time share owner that there is a new service fee to pay.
---

# Time share fee created notification

| Key facts        |                                                   |
| ---------------- | ------------------------------------------------- |
| Sent to          | The time share owner                              |
| How often        | Once for each service fee                         |
| Wait             | Up to two hours. Delay Minutes has no effect      |
| Attached         | Nothing                                           |
| If sending fails | Tried again at every check, until the fee is paid |
| Template used    | The brand of the time share owner                 |
| Needs            | Time Share Owner                                  |

## When it's sent

Tourpaq sends the email when all of these are true:

* The service fee isn't paid.
* The owner didn't get an email about this fee before.

## When you activate the template

{% hint style="warning" %}
**All unpaid fees are waiting**

Every unpaid service fee that the owner wasn't told about gives an email at the next check, however old the fee is.
{% endhint %}

## Variables

| Group | Variables                                                            |
| ----- | -------------------------------------------------------------------- |
| Owner | `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[CurrentDate]` |
| Fee   | `[PaymentDate]`                                                      |
| Links | `[ConfirmationLink]`                                                 |

`[PaymentDate]` is the date of the service fee. For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[ConfirmationLink]`. In the time share emails, it opens the page of the owner, where they can see and pay the fee.

## Example

| You write                                                                                                                                                                                                                                                          | The owner gets                                                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Your service fee</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Your service fee is ready. The date of the fee is <code>[PaymentDate]</code>.<br><br><strong>See my service fee</strong><br>links to <code>[ConfirmationLink]</code></p> | <p><strong>Your service fee</strong><br><br>Dear Anna,<br><br>Your service fee is ready. The date of the fee is 01-03-2027.<br><br><strong>See my service fee</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
