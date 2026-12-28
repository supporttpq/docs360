---
description: Write the message, choose the bookings, test it, and activate it.
---

# Set up a dynamic message

**Email Setup › Dynamic Email/SMS Center › Create**

## Create and test

{% stepper %}
{% step %}
### Select the brand

Select it in the header. The message goes only to bookings of this brand.
{% endstep %}

{% step %}
### Create the template

Click **Create** and enter a **Template Name**. In **Email Type**, select **Dynamic Email / SMS**. In **Template Type**, select **Email** or **SMS**.
{% endstep %}

{% step %}
### Set when it's sent and who gets it

Under **When to send**, add at least one rule. Then set the filters. See [Choose who gets the message](choose-who-gets-the-message.md).
{% endstep %}

{% step %}
### Write the message

Email: fill in the sender, the subject, and the body. You can add [links](../e-mail-center/links-in-emails.md), [images](../e-mail-center/images-in-emails.md), and [variables](../e-mail-center/variables.md). SMS: write the text in **Body**. Keep it within 160 characters, or the end can be cut off.
{% endstep %}

{% step %}
### Save with Active cleared

Leave **Active** cleared while you test, and click **Save**.
{% endstep %}

{% step %}
### Send a test

Click **Test**. Enter your own email address or phone number and a booking number of the brand. The test uses the saved template.
{% endstep %}

{% step %}
### Activate

Check the filters once more, and read what happens when you activate the template. Then select **Active** and click **Save**.
{% endstep %}
{% endstepper %}

## When you activate the template

What is sent at once depends on the rule in **When to send**:

| Rule                                           | Who gets the message at the next check                                                     |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Booking date, Departure date, Return home date | Only bookings that match the rule today. Days that have passed aren't sent afterwards.     |
| Moved bookings, Canceled bookings              | **All** bookings that were moved or canceled between the dates on the **Date Filters** tab |
| Last minute                                    | **All** last-minute bookings with a future departure                                       |

{% hint style="info" %}
**Example**

The rule is 10 days **Before** the **Departure date**. You activate the template on 1 June. Customers who depart on 11 June get the message that day. Customers who depart on 10 June never get it.
{% endhint %}

## Fields

| Field                 | Description                                                                                                                                                                                                                                                                                                                     | Required          |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| Template Name         | Your own name for the template. You also see it in the statistics.                                                                                                                                                                                                                                                              | Yes               |
| Email Type            | **Dynamic Email / SMS** for a message to customers. **Confirmation Hotel** and **Confirmation Transfer** are for suppliers. They have no rules or filters, and you can create one of each for a brand: see [Hotel and transfer confirmation emails to suppliers](../../hotel-and-transfer-confirmation-e-mail-to-suppliers.md). | Yes               |
| Template Type         | Email or SMS.                                                                                                                                                                                                                                                                                                                   | Yes               |
| Hour to send          | The earliest time of day. The message goes out within about two hours after it. Blank: at the first check of the day that finds the booking.                                                                                                                                                                                    | No                |
| From Name, From Email | The sender of an email.                                                                                                                                                                                                                                                                                                         | Yes, for an email |
| Reply To              | The address for replies, if it differs from **From Email**.                                                                                                                                                                                                                                                                     | No                |
| BCC                   | Addresses that get a blind copy of every email. Put a semicolon (;) between them.                                                                                                                                                                                                                                               | No                |
| Attach ticket         | Attaches the ticket of the booking to the email.                                                                                                                                                                                                                                                                                | No                |
| Active                | Selected: Tourpaq sends the message.                                                                                                                                                                                                                                                                                            | No                |
| Hidden                | Leaves the template out of the list, unless **Show Hidden** is selected. It doesn't stop the message.                                                                                                                                                                                                                           | No                |
| When to send          | The rules for the day of sending.                                                                                                                                                                                                                                                                                               | Yes               |
| Subject, Body         | The text. An SMS has only **Body**.                                                                                                                                                                                                                                                                                             | Yes               |

## Related pages

* [Choose who gets the message](choose-who-gets-the-message.md)
* [Links in emails](../e-mail-center/links-in-emails.md)
* [Images in emails](../e-mail-center/images-in-emails.md)
* [Variables](../e-mail-center/variables.md)
