---
description: >-
  See how your dynamic messages perform: how many were sent, opened, and
  confirmed, and what the customers bought.
---

# Email/SMS Center Statistics

**Email Setup › Email/SMS Center Statistics**

The page covers only messages from the [Dynamic Email/SMS Center](dynamic-e-mail-sms-center/). For the emails of the Email Center, open **Tickets › E-tickets Overview**.

## Show the statistics

{% stepper %}
{% step %}
### Select the period

In **Date period**, select a preset, such as last month, or your own dates. It's required.
{% endstep %}

{% step %}
### Limit the result, if you need to

Select templates in **Select Templates**.
{% endstep %}

{% step %}
### Select categories to see revenue

Select them in **Select Categories** or **Select Disc Supp Categories**. Without a category, the page shows no revenue. See **Revenue totals**, later on this page.
{% endstep %}

{% step %}
### Click Display

The page shows the totals, the chart, a table for each kind of message, and the revenue.
{% endstep %}
{% endstepper %}

<figure><img src="../.gitbook/assets/statistics-overview.png" alt="Email/SMS Center Statistics with filters, six totals, and the Overall Statistics chart."><figcaption><p>The totals and the chart for the selected period.</p></figcaption></figure>

## What the numbers mean

| Number                  | Meaning                                                                                                                           |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Emails Total, SMS Total | All messages in the period                                                                                                        |
| Emails Opened           | The customer opened the email. The template needs `[ConfirmationImage]`: see [Links in emails](e-mail-center/links-in-emails.md). |
| Emails Confirmed        | The customer clicked a link in the email. The template needs one of the link variables that confirm the email.                    |
| SMS Sent                | The SMS provider accepted the message                                                                                             |
| SMS Queued              | The message is waiting to be sent                                                                                                 |
| Failed                  | The message wasn't sent. Shown for each SMS template.                                                                             |

The percentage of opened and confirmed emails is of all emails. The percentage of sent and queued SMS messages is of all SMS messages.

## Revenue totals

See what the customers who got a message bought in the categories you select. The box is at the bottom of the page. Two buttons at its top right switch between **Turnover** and **Sold Products**.

**Turnover** shows the total price of what the bookings have in each category:

<figure><img src="../.gitbook/assets/statistics-turnover.png" alt="Turnover box with a bar for each selected category: Transfer, Seat reservation, and Meals on board. The Turnover button is selected."><figcaption><p>Turnover, with one bar for each selected category.</p></figcaption></figure>

**Sold Products** shows the number of products in each category, counted for each passenger:

<figure><img src="../.gitbook/assets/statistics-sold-products.png" alt="Sold Products box with the number of products for the same three categories. The Sold Products button is selected."><figcaption><p>Sold Products, for the same categories.</p></figcaption></figure>

Without a category, the box shows **There is no turnover data to show**.

### Which messages are counted

When you select a category, the whole page shows only templates that use the category in one of their filters:

* **Select Categories**: the filters **Customers who have bought extras** and **Customers who have not bought extras**.
* **Select Disc Supp Categories**: the same two filters for disc/suppl.

If the page is empty, check that the category is selected in the template. See [Choose who gets the message](dynamic-e-mail-sms-center/choose-who-gets-the-message.md).

### See if a message leads to sales

{% hint style="info" %}
**Example**

You send an offer for airport transfer to customers who don't have one: the category Transfer is selected in **Customers who have not bought extras**. In the statistics, select Transfer in **Select Categories**. None of these bookings had a transfer when the message was sent, so **Turnover** shows what was sold afterwards.
{% endhint %}

For a template that goes to customers who **have** bought from the category, the totals also include what they bought before the message.

## See the messages of a template

In the tables, click **View** next to a template. The list shows each message with its booking and customer. Click the booking number to open the booking.

## Export

Click **Export** to save the statistics as a PDF file or to send them by email.

## Related pages

* [Dynamic Email/SMS Center](dynamic-e-mail-sms-center/)
* [Links in emails](e-mail-center/links-in-emails.md)
* [E-tickets Overview](../e-tickets-overview.md)
* [SMS Overview](../sms-overview.md)
