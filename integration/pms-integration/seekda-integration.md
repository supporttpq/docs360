---
description: >-
  How Tourpaq exchanges rooms, availability, prices, and bookings with Seekda,
  and how to set up a hotel managed by Seekda.
---

# Seekda Integration

**Setup › System Setup › Hotel Providers › Seekda** and **Hotel › Hotels**

## Purpose

Seekda is a channel manager. A hotel that uses it keeps its room availability and prices in Seekda. Tourpaq receives them from Seekda, so you don't maintain them by hand, and Tourpaq sends the bookings of the hotel back to Seekda.

| What         | Direction               | Where it shows up in Tourpaq            |
| ------------ | ----------------------- | --------------------------------------- |
| Room list    | Seekda asks Tourpaq     | Rooms of the hotel (**Room Types**)     |
| Availability | Seekda sends to Tourpaq | **Allotment per Day**                   |
| Prices       | Seekda sends to Tourpaq | **Room Costs** and **Extra Beds Costs** |
| Bookings     | Tourpaq sends to Seekda | The reservation in Seekda               |

## How to use

Before you start, make sure the [Seekda connection of the company](seekda-integration.md#before-you-start) is set up.

### Set up a hotel managed by Seekda

1. Go to **Hotel › Hotels** and open the hotel.
2. On the **Overview** tab, in **Basic setup**, check the **Code** of the hotel. Seekda uses it to identify the hotel.
3. Expand **Additional settings**, and in **Managed by**, select **Seekda**.
4. Click **Save**.
5. On the **Room Types** tab, check that the **Room Code** of each room matches the code of the room in Seekda.

<figure><img src="../../.gitbook/assets/managed-by-seekda.png" alt="Additional settings of a hotel with Managed by set to Seekda"><figcaption><p>Managed by set to Seekda.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/room-types.png" alt="The Room Types tab of a hotel with two rooms and their room codes"><figcaption><p>Seekda identifies each room by its room code.</p></figcaption></figure>

A room code that doesn't exist on the hotel changes nothing in Tourpaq. Seekda doesn't get an error for it.

### What Seekda updates in Tourpaq

Tourpaq processes the updates in the background, so they show a short time after Seekda sends them.

**Availability.** Seekda sends the number of rooms for a period.

* **Allotment per Day**: **NO.** is set to the rooms Seekda sends, plus the rooms already booked in Tourpaq.
* Days in the past are ignored.
* When Seekda sends rooms for dates that have no allotment yet, Tourpaq schedules a price list update for the room.

<figure><img src="../../.gitbook/assets/allotment-per-day.png" alt="The Allotment per Day tab of the Seekda test hotel with 20 rooms per day in May"><figcaption><p>Availability from Seekda on Allotment per Day.</p></figcaption></figure>

**Prices.** Seekda sends the price of a room for a period.

* **Room Costs**: one rule for each day. **Price** is the price of the room, and **Single Price** is the price for one guest.
* **Extra Beds Costs**: the prices Seekda sends for extra guests, by age group.
* Tourpaq converts the prices to the currency of the hotel's creditor. If the hotel has no creditor currency, Tourpaq uses the company currency.
* Tourpaq keeps the rate plan code of Seekda on the prices. It sends the code back with every booking of the room.

<figure><img src="../../.gitbook/assets/room-costs.png" alt="The Room Costs tab with one cost rule for each day, with Price and Single Price"><figcaption><p>Prices from Seekda on Room Costs.</p></figcaption></figure>

### Where it shows up

* **Hotel › Hotels**: the **Bed Bank** column shows **Seekda** for hotels managed by Seekda.
* **Bookings**: Tourpaq sends the bookings of Seekda hotels to Seekda (see the next section).

### Bookings sent to Seekda

Tourpaq sends a booking of a Seekda hotel to Seekda automatically, with one entry for each room.

| Booking            | Status in Seekda |
| ------------------ | ---------------- |
| A new booking      | **Reserved**     |
| A changed booking  | **Modify**       |
| A canceled booking | **Cancelled**    |

Each room carries:

* The room code and the rate plan code.
* The check-in and check-out dates.
* The number of guests.
* The amount: the hotel cost for the stay (the room price for each night, plus extra beds), in the currency of the hotel's creditor, or the company currency. The amount doesn't include transport, extras, margin, or insurance.

The guest in the reservation is the customer of the booking: name, email, phone, and address.

{% hint style="info" %}
A room needs at least one price from Seekda before you book it. Without a price, Tourpaq has no rate plan code and no hotel cost to send.
{% endhint %}

### Example

Seekda sends 20 rooms and a price of 200 for the room code `H010200-CONVENIENT` for May. In Tourpaq:

1. **Allotment per Day** shows 20 rooms on each day in May.
2. **Room Costs** shows a rule for each day with **Price** 200 and **Single Price** 240, the price Seekda sends for one guest.
3. You book the room for a week in May. On **Allotment per Day**, **BOOK** is 1 and **FREE** is 19 for each night of the stay.
4. Tourpaq sends the booking to Seekda with the status **Reserved**.

## Reference

### Before you start

* Only administrators, brand managers, and Support users can set up the connection. See [System Setup – Hotel Providers](../hotel-providers/system-setup-hotel-providers.md).
* Agree the credentials with Seekda and keep them private. Send them to Tourpaq Support in a secure way, never in a ticket comment or an email thread with other people.
* Tourpaq Support gives Seekda the Tourpaq addresses for the room list, availability, and prices.
* The room and rate plan mapping is done in Seekda: each room and rate plan is mapped to a room type of the hotel by its room code.

Set up the connection:

1. Go to **Setup → System Setup → Hotel Providers** and open the **Seekda** tab.
2. Enter the values in the table that follows.
3. Click **Save**.

| Field                                                                | Description                                                                               |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Username** and **Secret**                                          | The login that Seekda sends with every request. Tourpaq accepts only requests that match. |
| **Requestor Username**, **Requestor Password**, and **Requestor ID** | The login and ID that identify Tourpaq when it sends a booking to Seekda.                 |
| **Channel ID**                                                       | The channel of Tourpaq in Seekda.                                                         |
| **PMS HotelID**                                                      | The hotel ID that Tourpaq sends to Seekda with every booking.                             |
| **Endpoint**                                                         | Leave it empty. Tourpaq Support sets the address that Tourpaq sends bookings to.          |

<figure><img src="../../.gitbook/assets/seekda-tab.png" alt="The Seekda tab of Hotel Providers with the fields Username, Secret, Requestor Username, Requestor Password, Requestor ID, Channel ID, PMS HotelID, and Endpoint"><figcaption><p>The Seekda tab (values hidden).</p></figcaption></figure>

### Configuration

**Managed by** is in **Hotel › Hotels › Overview › Basic setup › Additional settings**.

| Field          | Description                                         | Values                                                               | Required |
| -------------- | --------------------------------------------------- | -------------------------------------------------------------------- | -------- |
| **Managed by** | The external system that manages the hotel's rooms. | **Seekda**, **D-Edge**, **Oracle Opera**, **Hotelbeds**, **SkiStar** | No       |

Seekda identifies the hotel by the **Code** of the hotel (**Overview › Basic setup**) and each room by the **Room Code** of the room type (**Room Types** tab).

### Troubleshooting

* **Seekda reports "Invalid or missing credentials":** check that **Username** and **Secret** on the **Seekda** tab are the ones Seekda sends.
* **Seekda reports that the hotel doesn't exist or isn't assigned to Seekda:** check that the **Code** of the hotel is the hotel code Seekda sends, and that **Managed by** is **Seekda**.
* **Seekda reports success, but nothing changes in Tourpaq:** check that the **Room Code** of the room type is the room code Seekda sends.
* **The price is missing or in the wrong currency:** Tourpaq needs a currency rate from the currency of Seekda to the currency of the hotel's creditor. Without a rate, Tourpaq keeps the amount as Seekda sends it.

## Related pages

* [Hotel Providers](../hotel-providers/)
* [System Setup – Hotel Providers](../hotel-providers/system-setup-hotel-providers.md)
* [D-Edge integration](../hotel-providers/d-edge-integration.md)
* [Hotel creation](../../hotel/hotel-creation/)
