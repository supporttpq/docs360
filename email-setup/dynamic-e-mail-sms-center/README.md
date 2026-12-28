---
description: >-
  Send your own emails and SMS messages to the bookings you choose, on the day
  you choose.
---

# Dynamic Email/SMS Center

**Email Setup › Dynamic Email/SMS Center**

You write a template, and set a rule for when it's sent and filters for who gets it. Tourpaq finds the bookings and sends the message. Use it for messages that the [Email Center](../e-mail-center/) doesn't have, such as a departure reminder or an offer for an extra.

## Which page to use

| To do this                                              | Open                                                                                                                |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Create, test, and activate a message                    | [Set up a dynamic message](set-up-a-dynamic-message.md)                                                             |
| Decide when it's sent and which bookings get it         | [Choose who gets the message](choose-who-gets-the-message.md)                                                       |
| Let the customer add an extra with one click            | [Links that add a product](links-that-add-a-product.md)                                                             |
| Ask a hotel or a transfer supplier to confirm a booking | [Hotel and transfer confirmation emails to suppliers](../../hotel-and-transfer-confirmation-e-mail-to-suppliers.md) |
| See the results                                         | [Email/SMS Center Statistics](../e-mail-sms-center-statistics.md)                                                   |

## How it works

1. **Check the time.** About every two hours, Tourpaq goes through the active templates. A template waits until its **Hour to send**.
2. **Find the bookings.** A booking must match the rules in **When to send** and all filters.
3. **Leave out the rest.** Bookings that already got this template are skipped, and so are customers without an email address or phone number.
4. **Send and mark.** The booking is marked. It never gets this template again.

**If an email fails,** Tourpaq tries again at the next check, for as long as the booking matches the rule.

{% hint style="warning" %}
**A booking gets a template only once**

You can't send it again, also not after you change the text. If you find a mistake after sending, create a new template with the correct text.
{% endhint %}

## What you can use it for

| Message                             | When to send                              | Filter                                              |
| ----------------------------------- | ----------------------------------------- | --------------------------------------------------- |
| Departure reminder by SMS           | 1 day **Before** the **Departure date**   | None                                                |
| Offer for airport transfer          | 30 days **Before** the **Departure date** | Customers who have not bought the category Transfer |
| Parking information for one airport | 7 days **Before** the **Departure date**  | The airport, in **Departures**                      |
| Follow-up after the trip            | 3 days **After** the **Return home date** | None                                                |

## The template list

The list shows the templates of the brand you selected in the header. Click a template name to open it.

<figure><img src="../../.gitbook/assets/dynamic-center-list.png" alt="Dynamic Email/SMS Center list with the columns Template Name, Brand, Type, Last Update, Updated By, and Active."><figcaption><p>The template list, with Show Hidden and Create at the top right.</p></figcaption></figure>

| Column                  | What it shows                                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Template Name           | Your own name for the template. Customers don't see it.                                                                   |
| Brand                   | The brand that the template belongs to                                                                                    |
| Type                    | Email or SMS                                                                                                              |
| Last Update, Updated By | When the template was last saved, and by whom                                                                             |
| Active                  | Selected: Tourpaq sends the message                                                                                       |
| Trash icon              | Deletes the template after you confirm. You can't delete a template that was sent to a booking: clear **Active** instead. |

Hidden templates are left out. Select **Show Hidden** to include them. A hidden template can still be active and send messages.

## Before you start

* Your company needs the **Dynamic Email/SMS Center** feature, and you need the **Dynamic Email Sms Center** user right.
* For emails, the brand needs [SMTP settings](../../brands/how-to-set-smtp-settings.md). For SMS messages, your company needs an SMS provider.

## Related pages

* [Email Center](../e-mail-center/)
* [Email/SMS Center Statistics](../e-mail-sms-center-statistics.md)
* [How to set SMTP Settings](../../brands/how-to-set-smtp-settings.md)
* [SMS Overview](../../sms-overview.md)
