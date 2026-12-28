---
description: >-
  Tourpaq looks for bookings that should get an email, sends it once, and
  remembers that it was sent.
---

# How automatic emails work

**Email Setup › Email Center**

1. **Check the bookings.** Every few minutes, Tourpaq goes through the active templates of each brand.
2. **Wait for quiet.** A booking that was changed a moment ago waits until **Delay Minutes** has passed.
3. **Build the email.** Tourpaq fills in the variables and attaches the ticket, if the type has one.
4. **Send and mark.** The booking is marked, so it doesn't get the same email again.

**If sending fails,** the booking isn't marked. Tourpaq tries again at the next check, for as long as the booking meets the conditions.

## Which brand's template is used

Emails about a booking use the template of the brand of that booking. If you have several brands, set up these templates for each of them.

Some emails belong to the company, not to a brand. For these, Tourpaq uses only the template of the company's **first brand**: the brand that was created first.

{% hint style="warning" %}
**Company emails: templates on other brands are ignored**

You can create and activate a company template on any brand, but only the one on the first brand is used. This applies to:

* Hotel Reporting
* Extras Reporting, Extras Category Reporting, and Supplier Extras Reporting
* Reporting Schedule Communication
* Early booking rooming list
* Stop sales introduction
* Creditor Invoice
* Financial Export Email
{% endhint %}

## What starts an email

| Start                          | Examples                                              | If sending fails                                                             |
| ------------------------------ | ----------------------------------------------------- | ---------------------------------------------------------------------------- |
| A booking meets the conditions | Thank you for booking, Payment reminder, Welcome home | Tried again at every check, until the booking no longer meets the conditions |
| A user clicks a button         | Send Mail, Individual Payments                        | Up to five attempts within 7 days                                            |
| A schedule                     | Hotel Reporting                                       | Tried again for about 15 minutes, then on the next scheduled day             |

## How often an email is sent

A customer gets most emails once for each booking. These are the exceptions:

* **Booking updated** is sent after every change to the booking. Changes made shortly after each other give one email.
* **Payment preminder**, **Payment reminder**, and **Payment ReReminder** are sent once for each payment, for example once for the deposit and once for the rest.
* **Flight Changes Email** is sent once for each flight change.
* Emails to one passenger, such as **Deposit received per passenger**, are sent once for each passenger.
* Emails that you send by hand go out each time you click the button.

## Delay Minutes

**Delay Minutes** gives you time to finish your work on a booking. The time starts again with every change, so the customer gets one email about the final result.

| Email type                                                                                  | How long Tourpaq waits                                                    |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Thank you for booking, Wait list booking                                                    | Delay Minutes. A booking made in Web Booking waits only about one minute. |
| Booking updated, Reservation canceled, Booking canceled in 48 hours, Attributes are missing | Delay Minutes                                                             |
| Payment preminder, Payment reminder, Payment ReReminder                                     | Twice the Delay Minutes                                                   |
| Payments received, insurance, flight changes, Welcome home                                  | No wait. The field has no effect.                                         |

{% hint style="info" %}
**Example**

Delay Minutes is 20. You change a booking at 10:00 and again at 10:15. The customer gets one Booking updated email, shortly after 10:35.
{% endhint %}

## What happens when you activate a template

{% hint style="warning" %}
**There can be a queue of emails waiting**

While a template is inactive, Tourpaq doesn't mark bookings as sent. When you activate it, every booking that meets the conditions at that moment gets the email at the next check. Tourpaq doesn't show how many there are, and doesn't ask you to confirm.
{% endhint %}

It's the same if you turn a template off for a while and on again. How long the queue can be depends on the email type:

| Queue                                                            | Email types                                                                                                                                                                                           |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A few days back                                                  | Thank you for booking and Booking updated: 7 days. Reservation canceled: 14 days. Welcome home: 7 days.                                                                                               |
| All bookings with a future departure, however old the booking is | Payment reminder, Payment ReReminder, Booking canceled in 48 hours, Deposit received, Second payment received, Full payment received, Wait list booking, Attributes are missing, Flight Changes Email |
| No queue                                                         | Emails on a schedule, and emails that you send yourself                                                                                                                                               |

Each [template page](email-templates/) tells you exactly who gets the email when you activate it.

{% hint style="info" %}
**Example**

Payment reminder has been off since spring. You activate it in December. Every customer with an overdue payment and a trip ahead gets the reminder within minutes, also if the payment was due in May.
{% endhint %}

## Who gets the email

* **To**: the customer's email address on the booking. Emails to one passenger go to the address of that passenger. Without an address, no email is sent.
* **CC**: the CC addresses on the booking. Emails to one passenger have no CC.
* **BCC**: the addresses in the **BCC** field of the template.

## Send an email again

Open the booking and use one of the buttons at the top:

| Button                  | What the customer gets                                     | Limit                                 |
| ----------------------- | ---------------------------------------------------------- | ------------------------------------- |
| Send Order Confirmation | The Thank you for booking email again                      | Up to 7 days after the booking date   |
| Send Mail               | The Booking updated email, with a fresh ticket             | None                                  |
| Individual Payments     | The Individual Payment Email, to the passengers you select | Only passengers with an email address |

To save a change without an email, select **Don't Send Ticket** before you click **Save**.

## See what was sent

* One booking: open the booking and click the **E-mails** tab.
* All bookings: open **Tickets › E-tickets Overview**. It also shows whether the customer [confirmed the email](links-in-emails.md).

## If an email isn't sent

Check these points in order:

1. The template is **Active**, for the brand of the booking. For a company email: for the first brand.
2. The brand has [SMTP settings](../../brands/how-to-set-smtp-settings.md).
3. The booking has a valid email address.
4. The time in **Delay Minutes** has passed since the last change to the booking.
5. The booking meets every condition on the [page of the template](email-templates/).
6. The email wasn't sent before. Look in the **E-mails** tab.
7. The ticket can be created. If a ticket or an attachment fails, Tourpaq doesn't send the email and shows a warning on the **Dashboard**.

## Related pages

* [All templates](email-templates/)
* [Set up a template](set-up-a-template.md)
* [Links in emails](links-in-emails.md)
* [E-tickets Overview](../../e-tickets-overview.md)
