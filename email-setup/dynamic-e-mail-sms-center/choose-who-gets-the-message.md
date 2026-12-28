---
description: >-
  The rules in When to send set the day. The filters set which bookings get the
  message on that day.
---

# Choose who gets the message

**Email Setup › Dynamic Email/SMS Center**

{% hint style="info" %}
**A booking must match everything**

The rules and all filters must fit. A filter that you leave empty doesn't limit the message: without filters, every booking that matches the rule gets it.
{% endhint %}

## When to send

Under **When to send** on the **General** tab, click **Add** for each rule:

| Rule              | The message is sent                                                                                                                                                            |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Booking date      | The number of days after the booking was made                                                                                                                                  |
| Departure date    | The number of days **Before** or **After** the departure                                                                                                                       |
| Return home date  | The number of days **Before** or **After** the return                                                                                                                          |
| Moved bookings    | When a booking was moved between the two dates on the **Date Filters** tab. The dates are required.                                                                            |
| Canceled bookings | When a booking was canceled between the two dates on the **Date Filters** tab. The dates are required.                                                                         |
| Last minute       | When a booking is made at most that number of days before departure, after the customer got [Thank you for booking](../e-mail-center/email-templates/thank-you-for-booking.md) |

Except for moved and canceled bookings, the booking must have the status **OK**.

### Combine rules

You can combine only **Booking date**, **Departure date**, and **Return home date**:

* **Different kinds: all must match.** With 60 days before departure and 2 days after booking, only bookings made exactly 62 days before departure get the message.
* **The same kind twice: one is enough.** The booking gets the message on the first day that matches, and only once.

<figure><img src="../../.gitbook/assets/image (2) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1)  (28).png" alt="When to send with two rules: Departure date, Before, 60 and Booking date, After, 2." width="520"><figcaption><p>Two different kinds of rules. A booking must match both.</p></figcaption></figure>

{% hint style="info" %}
**Reach late bookings too**

Add **Departure date**, **Before** with 20, 18, 16, and 14 days. A customer who booked in good time gets the message 20 days before departure. A customer who books 17 days before departure gets it 16 days before.
{% endhint %}

## Filter by what the customer bought

These filters are on the **General** tab. Click **Edit** on a box to select categories or single products:

<figure><img src="../../.gitbook/assets/image (5) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt="Filters for customers who have or have not bought extras and disc/suppl, each with a box for categories and a box for products." width="300"><figcaption><p>Each filter has a box for categories and a box for products.</p></figcaption></figure>

| Filter                                   | Sends the message to bookings                                                  |
| ---------------------------------------- | ------------------------------------------------------------------------------ |
| Customers who have bought extras         | With the selected categories or extras                                         |
| Customers who have not bought extras     | Without them                                                                   |
| Customers who have bought disc/suppl     | With the selected discounts or supplements                                     |
| Customers who have not bought disc/suppl | Without them                                                                   |
| Customers who have not bought            | Without cancellation insurance or the selected travel insurances. Emails only. |
| Wish List                                | From the wish list                                                             |
| Min satisfaction, Max satisfaction       | Of customers with a satisfaction score in this range, from 0 to 10             |

### One of the products, or all of them

If you select several products, **Product Resourser With And** decides how they count. This example has the products Pension and Baggage selected:

| The booking has | Have bought | Have bought, With And | Have not bought | Have not bought, With And |
| --------------- | ----------- | --------------------- | --------------- | ------------------------- |
| Pension         | Sent        | –                     | –               | Sent                      |
| Baggage         | Sent        | –                     | –               | Sent                      |
| Both            | Sent        | Sent                  | –               | –                         |
| Neither         | –           | –                     | Sent            | Sent                      |

## Filter by dates

On the **Date Filters** tab, limit the message to bookings with a booking date, departure date, arrival date, or return date in a period. Use it for a message that is only for one season.

## Filter by destination and transport

On the **Destination Filters** tab, click **Edit** on a box and select the values:

<figure><img src="../../.gitbook/assets/dynamic-setup-destination-filters.png" alt="Destination Filters tab with boxes for countries, departures, arrivals, resorts, hotels, rooms, and five kinds of transport filters."><figcaption><p>The Destination Filters tab. An empty box doesn't limit the message.</p></figcaption></figure>

* Several values in one box: one of them is enough.
* Values in several boxes: the booking must match each box.
* **Transport Suppliers** looks only at the flight out, not at the flight home. It also works for real transports.
* **Transport Modes** is how the customer travels: by plane, bus, train, or car.
* **Transport Types** is how the transport is built, for example **Charter Transports** or **System Transports** (GDS flights). Use it to write different texts for charter and GDS flights. The types are explained in [Ticket Attachments](../tickets-attachments/).
* Both look at all transports of the booking. One that matches is enough.

{% hint style="info" %}
**Example**

You want to send parking information to customers who leave from one airport. Select the airport in **Departures**, and add the rule 7 days **Before** the **Departure date**. For a second airport, create a second template with its own text. If the text also depends on the airline, select it in **Transport Suppliers**.
{% endhint %}

## Related pages

* [Set up a dynamic message](set-up-a-dynamic-message.md)
* [Links that add a product](links-that-add-a-product.md)
