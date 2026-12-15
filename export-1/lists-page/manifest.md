---
description: >-
  The Manifest lists every guest of a hotel with rooms, flights, and extras, as
  PDF, Excel, or XML.
---

# Manifest

**Export › Lists › Manifest**

## Purpose

Send the Manifest to a hotel for the full picture of who arrives: the rooms, the guests, the flights, and the extras the hotel may see. It replaces the rooming list variants of the older [Lists](../lists.md) page. Hotel systems can read the XML.

## How to use

### Create the list

1. Open **Export › Lists**, and in **List** choose **Manifest**.
2. Choose a **Language**.
3. Choose **Outbound arrival**, **Stay period**, **Booking period**, or enter a **Booking No.**
4. Optional: choose a **Supplier**, or narrow the list with the pickers.
5. Click **Display**, and then click **Download** to get PDF, Excel, or XML.

**Where it shows up**

* The XML is for systems that read the older rooming list XML. See [Configuration](manifest.md#configuration).

## Examples

A hotel wants the guests in the house for a week.

1. Choose **Manifest**, and set **Stay period** to the week.
2. Next to **Hotels**, click **Edit**, choose the hotel, and click **OK**.
3. Click **Display**.

A stay period lists the guests with check-in on or before the last day and check-out on or after the first day. The PDF is titled **Full Manifest**. It shows each stay with its flights, then the bookings with their rooms, the guests with title, age, name, nationality, and unit, and the extras under each guest.

<figure><img src="../../.gitbook/assets/manifest-pdf.png" alt="The Manifest PDF titled Full Manifest, with a hotel page, a stay, a booking, and its guests."><figcaption><p>The Manifest PDF for one hotel.</p></figcaption></figure>

## Reference

### Before you start

* Rooms and room numbers follow the rules in [How the lists work](how-the-lists-work.md#which-guests-and-stays-appear).
* Without the right to see personal data, names, titles, ages, nationality, and the hotel comment are left empty.

### Configuration

* **PDF** (English and German), titled **Full Manifest** (German **Vollständiges Manifest**): a summary of the hotels, then a page for each hotel. Each stay shows its dates, nights, and flights, bus, or train. Each booking shows its number, the guests as adults, children, and infants, the booking date, the brand, and a repeat-guest flag. Each room shows its units, name, dates when they differ from the stay, board, and unit numbers. Each guest shows the extras, transfers, baggage, discounts, and supplements the hotel may see, with the days of an extra that has days.
* **Excel**: one row for each guest and room line, with the same facts in fixed columns.
* **XML**: downloaded only. It keeps the elements, attributes, order, and values of the older rooming list XML. One difference: each order carries the room numbers of its own room lines. A room booked as two lines counts once in `Quantity`. An attribute without a value is left out.
* There is no CSV format. The older Hotel Manifest CSV stays on the older Lists page.
* The Manifest does not print the committed (guaranteed) units of a hotel, booked or free.
* It prints no confirmation request and no standing notices.
* Filters: **Language**, **Booking No.**, **Supplier**, **Outbound arrival**, **Stay period**, **Booking period**, and the pickers.

## Related pages

* [Lists](./)
* [How the lists work](how-the-lists-work.md)
* [Arrivals](arrivals.md)
* [Fast Check-in](fast-check-in.md)
* [Lists (old page)](../lists.md)
