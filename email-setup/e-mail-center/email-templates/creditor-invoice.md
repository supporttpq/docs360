---
description: Sends a creditor the invoice that Tourpaq has made for hotels and extras.
---

# Creditor Invoice

| Key facts        |                                                                             |
| ---------------- | --------------------------------------------------------------------------- |
| Sent to          | The email address of the creditor. More addresses get a CC                  |
| How often        | Once for each invoice                                                       |
| Wait             | None. Delay Minutes has no effect                                           |
| Attached         | The invoice, as PDF or XML. You choose the format on the creditor           |
| If sending fails | A final invoice is tried again at the next invoice run for the same period. |
| Template used    | The first brand of the company                                              |

## When it's sent

Tourpaq sends the email when all of these are true:

* Tourpaq has made a final invoice or a deposit invoice for the creditor.
* The creditor has an email address.
* The template of the first brand is active.

## When you activate the template

{% hint style="warning" %}
**Invoices for the running period can be waiting**

A final invoice that was made but couldn't be sent goes out at the next invoice run for the same period. Older invoices aren't sent.
{% endhint %}

## Set it up on the first brand

An invoice can cover several brands. Tourpaq uses only the template of the company's first brand, and ignores templates on other brands.

## Variables

| Group   | Variables         |
| ------- | ----------------- |
| Invoice | `[InvoiceNumber]` |
| Email   | `[CurrentDate]`   |

The email isn't about a booking. Variables such as `[BookingNumber]` and `[Hash-key-link]` aren't filled in. For what each one becomes, see [Variables](../variables.md).

## Example

| You write                                                                                                                                  | The creditor gets                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| <p><strong>Invoice</strong> <code>[InvoiceNumber]</code><br><br>Dear partner,<br><br>Attached is invoice <code>[InvoiceNumber]</code>.</p> | <p><strong>Invoice 10482</strong><br><br>Dear partner,<br><br>Attached is invoice 10482.</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
