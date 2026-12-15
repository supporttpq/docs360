---
description: >-
  Fast Check-in prints a registration form for each booking and hotel, so guests
  can check in faster.
---

# Fast Check-in

**Export › Lists › Fast Check-in**

## Purpose

Send Fast Check-in to a hotel so that the registration forms are ready when the guests arrive. It replaces the Fast Checkin PDF of the older [Lists](../lists.md) page.

## How to use

### Create the list

1. Open **Export › Lists**, and in **List** choose **Fast Check-in**.
2. Choose **Outbound arrival**, or enter a **Booking No.**
3. Optional: choose a **Supplier**, or narrow the list with the pickers.
4. Click **Display**, and then click **Download** to get the PDF.

## Examples

A hotel wants the forms for tomorrow's arrivals.

1. Choose **Fast Check-in**, and set **Outbound arrival** to tomorrow.
2. Next to **Hotels**, click **Edit**, choose the hotel, and click **OK**.
3. Click **Display**.

The PDF has one page for each booking and hotel. Each page lists the rooms with their guests, then boxes for the first passenger's details, the signatures, and the terms.

<figure><img src="../../.gitbook/assets/fast-checkin-pdf.png" alt="A Fast Check-in page with the rooms and guests of one booking, boxes for the details of the first passenger, and space for signatures."><figcaption><p>One Fast Check-in page for a booking.</p></figcaption></figure>

## Reference

### Before you start

* Without the right to see personal data, the guest details and the address are left empty.

### Configuration

* **PDF** in English, one page for each booking and hotel. It prints no ages.
* Rooms: guests share a room when they have the same unit index on room lines with the same dates and room type, so a room booked as two lines is one room. A room change shows as two rooms, each with its dates. The rooms are numbered 1, 2, and 3.
* Address: the first passenger's own street, post code, city, and country when the passenger has a street and a post code. Otherwise the customer's whole address.
* The terms are a fixed English text.
* Filters: **Booking No.**, **Supplier**, **Outbound arrival**, and the pickers.

## Related pages

* [Lists](./)
* [How the lists work](how-the-lists-work.md)
* [Manifest](manifest.md)
* [Lists (old page)](../lists.md)
