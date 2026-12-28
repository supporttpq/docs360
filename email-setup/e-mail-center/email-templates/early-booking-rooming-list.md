---
description: >-
  Sends the hotel's supplier the bookings that are part of an early booking
  offer.
---

# Early booking rooming list

| Key facts        |                                                                      |
| ---------------- | -------------------------------------------------------------------- |
| Sent to          | The email address of the hotel's supplier. More addresses get a CC   |
| How often        | By the early booking rule: once on a fixed date, or for each arrival |
| Wait             | None. Delay Minutes has no effect                                    |
| Attached         | The list, as XML                                                     |
| If sending fails | With a fixed date, it isn't sent again                               |
| Template used    | The first brand of the company                                       |

## When it's sent

Tourpaq sends the email when all of these are true:

* The hotel has an early booking rule with a deposit percentage and a deposit date.
* The send list date is reached: a fixed date in **Send List Date**, or a number of days before arrival in **sldnba**.
* There are bookings that match the rule.
* The hotel has a supplier with an email address.
* The template of the first brand is active.

## When you activate the template

{% hint style="info" %}
**No emails are waiting**

Lists with a fixed date that passed while the template was inactive aren't sent afterwards.
{% endhint %}

## Two emails, two templates

| Email                       | Goes to      | Template                                |
| --------------------------- | ------------ | --------------------------------------- |
| The rooming list            | The supplier | Early booking rooming list              |
| The invoice for the deposit | The creditor | [Creditor Invoice](creditor-invoice.md) |

You set up the rule on the hotel, with the other room costs.

## Set it up on the first brand

A list can cover several brands. Tourpaq uses only the template of the company's first brand, and ignores templates on other brands.

## Variables

| Group | Variables       |
| ----- | --------------- |
| Email | `[CurrentDate]` |

The email isn't about a booking. Variables such as `[BookingNumber]` and `[Hash-key-link]` aren't filled in. For what each one becomes, see [Variables](../variables.md).

## Example

| You write                                                                                                                                                            | The supplier gets                                                                                                                                          |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Early booking list,</strong> <code>[CurrentDate]</code><br><br>Dear partner,<br><br>Attached is the list of early bookings that we pay a deposit for.</p> | <p><strong>Early booking list, 28-12-2026 09:15</strong><br><br>Dear partner,<br><br>Attached is the list of early bookings that we pay a deposit for.</p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
