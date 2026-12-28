---
description: >-
  Write the emails that Tourpaq sends for your brand, and decide which of them
  are active.
---

# Email Center

**Email Setup › Email Center**

Tourpaq sends emails by itself when something happens to a booking: it's made, changed, paid, or canceled. Each of these emails has a template in the Email Center. You write the text once, and Tourpaq fills in the details of each booking.

For a message with your own rules, such as a departure reminder, use the [Dynamic Email/SMS Center](../dynamic-e-mail-sms-center/).

Each brand has its own templates, one for each email type. Emails for the whole company, such as hotel lists, use only the [templates of the first brand](how-automatic-emails-work.md).

## Which page to use

| To do this                                                      | Open                                                                        |
| --------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Understand when an email is sent, how often, and by which brand | [How automatic emails work](how-automatic-emails-work.md)                   |
| Create, test, and activate a template                           | [Set up a template](set-up-a-template.md)                                   |
| Put a link in an email, for example to the booking              | [Links in emails](links-in-emails.md)                                       |
| Put the booking number, dates, and names in the text            | [Variables](variables.md)                                                   |
| Add a logo or a photo                                           | [Images in emails](images-in-emails.md)                                     |
| Look up one email type: conditions, variables, and limits       | [All templates](email-templates/)                                           |
| Find out why an email wasn't sent                               | [How automatic emails work](how-automatic-emails-work.md), the last section |

## The template list

The list shows the templates of the brand you selected in the header, or of all brands if none is selected. Click an email type to open its template.

<figure><img src="../../.gitbook/assets/email-center-list.png" alt="Email Center list with the columns Email Type, Brand, From Email, Last Update, Updated By, and Active."><figcaption><p>The Email Center list, with Show Hidden and Create at the top right.</p></figcaption></figure>

| Column                  | What it shows                                                                                |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| Email Type              | The email that the template is for                                                           |
| Brand                   | The brand that the template belongs to                                                       |
| From Email              | The sender address                                                                           |
| Last Update, Updated By | When the template was last saved, and by whom                                                |
| Active                  | Selected: Tourpaq sends the email. A click here applies at once, without **Save**.           |
| Trash icon              | Deletes the template after you confirm. Without a template, Tourpaq doesn't send that email. |

### Which templates are in the list

* **Hidden templates are left out.** Select **Show Hidden** to include them. A hidden template can still be active and send emails.
* Templates of the **Dynamic Email/SMS Center** aren't in this list. They have [their own list](../dynamic-e-mail-sms-center/).
* Some types appear only when your company has the matching feature, such as **Individual Payment Email**.

### Sort the list

Click a column header to sort, and click it again to reverse the order. Tourpaq sorts all templates in the list, on every page, not only the ones on your screen. Hidden templates aren't sorted in: they're part of the list only while **Show Hidden** is selected.

Until you sort, the template that was created last is at the top.

## Before you start

* You need the **Email Center** user right.
* The brand needs [SMTP settings](../../brands/how-to-set-smtp-settings.md). Without them, Tourpaq sends no email for the brand.

## Related pages

* [How automatic emails work](how-automatic-emails-work.md)
* [Dynamic Email/SMS Center](../dynamic-e-mail-sms-center/)
* [Ticket Attachments](../tickets-attachments/)
* [How to set SMTP Settings](../../brands/how-to-set-smtp-settings.md)
