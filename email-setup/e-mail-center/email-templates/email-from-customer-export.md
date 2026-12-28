---
description: An email that you write and send to the customers you select.
---

# Email sent from Customer Export

| Key facts        |                                        |
| ---------------- | -------------------------------------- |
| Sent to          | The customers you select               |
| How often        | Each time you send it                  |
| Wait             | None. Delay Minutes has no effect      |
| Attached         | Your own document                      |
| If sending fails | Tried again at every check, for 7 days |
| Template used    | None. You write the text when you send |

## When it's sent

You send the email yourself:

1. Open the list of customers, and select the customers.
2. Open the email dialog, and write the subject and the text.
3. Click **Test** to send the text to the contact email of your brands.
4. Send the email.

## When you activate the template

{% hint style="info" %}
**No template is needed**

You write the subject and the text when you send. A template of this type in the Email Center isn't used.
{% endhint %}

## Variables

| Group    | Variables                                                            |
| -------- | -------------------------------------------------------------------- |
| Customer | `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[CurrentDate]` |

The email is about a customer, not a booking. Variables about a trip or a booking aren't filled in. For what each one becomes, see [Variables](../variables.md).

## The link to use

Link to a page on your website. The links to a booking don't work here.

## Example

| You write                                                                                                                             | The customer gets                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| <p><strong>Our summer trips are ready</strong><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>You can book next summer now.</p> | <p><strong>Our summer trips are ready</strong><br><br>Dear Anna,<br><br>You can book next summer now.</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
