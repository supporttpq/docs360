---
description: >-
  Set up the emails and SMS messages that Tourpaq sends to your customers, your
  partners, and your own team.
---

# Email Setup overview

## Which page to use

| To do this                                                                         | Open                                                                                                                                                |
| ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Send a PDF with every ticket, such as your terms and conditions                    | [Ticket Attachments](tickets-attachments/)                                                                                                          |
| Write the standard emails, such as the order confirmation and the payment reminder | [Email Center](e-mail-center/)                                                                                                                      |
| Send your own email or SMS to bookings that you choose with filters                | [Dynamic Email/SMS Center](dynamic-e-mail-sms-center/)                                                                                              |
| See how many customers opened or confirmed your own messages                       | [Email/SMS Center Statistics](e-mail-sms-center-statistics.md)                                                                                      |
| Get a warning when something fails in Tourpaq                                      | [Warning Notification Rules](warning-notification-rules.md)                                                                                         |
| Write the messages of the Guide App and of extra orders                            | [Destination SMS Mappings](destination-sms-mappings.md)                                                                                             |
| Add links, images, or booking details to an email                                  | [Links in emails](e-mail-center/links-in-emails.md), [Images in emails](e-mail-center/images-in-emails.md), [Variables](e-mail-center/variables.md) |

## Email Center or Dynamic Email/SMS Center?

Both send messages to customers by themselves. The difference is who decides when:

|                    | Email Center                                             | Dynamic Email/SMS Center                                      |
| ------------------ | -------------------------------------------------------- | ------------------------------------------------------------- |
| **What starts it** | An event in Tourpaq: a booking is made, changed, or paid | Your own rule, such as 10 days before departure               |
| **Who gets it**    | Every booking with that event                            | The bookings that match your filters                          |
| **Templates**      | One for each email type and brand                        | As many as you need                                           |
| **How often**      | Depends on the email type                                | Once for each booking and template                            |
| **Messages**       | Email                                                    | Email or SMS                                                  |
| **Example**        | Payment reminder                                         | Parking information for everyone who departs from one airport |

## See what was sent

| To see                                          | Open                                                           |
| ----------------------------------------------- | -------------------------------------------------------------- |
| All emails and SMS messages of one booking      | The booking, tabs **E-mails** and **SMS**                      |
| Emails across bookings, with their status       | **Tickets › E-tickets Overview**                               |
| SMS messages across bookings, with their status | **Tickets › SMS Overview**                                     |
| Totals for your dynamic messages                | [Email/SMS Center Statistics](e-mail-sms-center-statistics.md) |

## Before you start

* The brand needs [SMTP settings](../brands/how-to-set-smtp-settings.md). Without them, Tourpaq sends no email for the brand.
* SMS messages need an SMS provider, set up in **Setup › System Setup › SMS Config**.
* You need the Administrator, Brand Manager, or Support role, and the user right of the page. **Email/SMS Center Statistics** isn't open to the Support role.
* **Dynamic Email/SMS Center** and **Destination SMS Mappings** also need a feature on your company. Ask Tourpaq Support to turn it on.

## Related pages

* [How to set SMTP Settings](../brands/how-to-set-smtp-settings.md)
* [E-tickets Overview](../e-tickets-overview.md)
* [SMS Overview](../sms-overview.md)
