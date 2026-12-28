---
description: >-
  Two emails about a service fee that isn't paid: first the preminder, then the
  reminder.
---

# Time share fee preminder and reminder

| Key facts        |                                                 |
| ---------------- | ----------------------------------------------- |
| Sent to          | The time share owner                            |
| How often        | Each email once for each service fee            |
| Wait             | Until the date of the fee plus the release days |
| Attached         | Nothing                                         |
| If sending fails | Tried again at every check that day             |
| Template used    | The brand of the time share owner               |
| Needs            | Time Share Owner                                |

## When it's sent

Tourpaq sends the email when all of these are true:

* The service fee isn't paid.
* Today is the date of the service fee plus the release days in the time share configuration.
* For the preminder: [Time share fee created notification](time-share-fee-created.md) was sent.
* For the reminder: the preminder was sent.

## When you activate the template

{% hint style="warning" %}
**Only fees that reach their day are waiting**

Owners whose day has passed don't get the email afterwards.
{% endhint %}

## Good to know

Create both templates: **Time share fee preminder** and **Time share fee reminder**. Without an active preminder, the reminder isn't sent.

## Variables

| Group | Variables                                                            |
| ----- | -------------------------------------------------------------------- |
| Owner | `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[CurrentDate]` |
| Fee   | `[PaymentDate]`                                                      |
| Links | `[ConfirmationLink]`                                                 |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[ConfirmationLink]`. In the time share emails, it opens the page of the owner.

## Example

| You write                                                                                                                                                                                                                                                           | The owner gets                                                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Your service fee isn't paid</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>We haven't received your service fee of <code>[PaymentDate]</code>.<br><br><strong>Pay my service fee</strong><br>links to <code>[ConfirmationLink]</code></p> | <p><strong>Your service fee isn't paid</strong><br><br>Dear Anna,<br><br>We haven't received your service fee of 01-03-2027.<br><br><strong>Pay my service fee</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
