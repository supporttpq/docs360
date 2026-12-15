---
description: >-
  Transfer lists the guests who ride between the airport, station, or bus and
  their hotel, as Excel, PDF, or a phone page.
---

# Transfer

**Export › Lists › Transfer** and **Transfer Phone**

## Purpose

Use Transfer to plan the rides between the destination's airport, train station, or bus stop and the hotels: who arrives, who leaves, on which day and transport. Transfer comes as an Excel workbook and an A4 PDF. Transfer Phone is a PDF page 105 mm wide, made for a phone. They replace the transfer lists of the older [Lists](../lists.md) page, such as Departure Homebound, Transfer List, Buslist, Airlist, TrainList, and Airport List. The older Flight Transfer pages stay as they are.

## How to use

### Create Transfer

1. Open **Export › Lists**, and in **List** choose **Transfer**.
2. Choose a **Language**.
3. Choose **Outbound arrival**, **Homebound departure**, **Booking period**, or enter a **Booking No.**
4. In **Guests**, keep **With transfer**, or choose **All**.
5. Optional: choose a **Supplier**, **Transportation**, or a **Guide team**, or narrow the list with the pickers.
6. Click **Display**, and then click **Download** to get the Excel file or the PDF.

### Create Transfer Phone

1. In **List**, choose **Transfer Phone**.
2. Choose the periods and filters in the same way. It lists only guests with a transfer.
3. Click **Display**, and then click **Download** to get the PDF.

**Where it shows up**

* A supplier gets Transfer and Transfer Phone together, for its own hotels. See [How the lists work](how-the-lists-work.md#who-sees-what).

## Examples

A transfer company wants all the guests arriving on 13 November.

1. Choose **Transfer**, set **Outbound arrival** to 13-11-2026, and in **Guests** choose **All**.
2. Click **Display**.

The PDF opens with a summary that has a row for each flight, train, or bus, with the date, direction, flight, time, bookings, guests, and the guests with a transfer. In the **Excel** tab, the **Outbound arrivals** and **Homebound departures** buttons switch between the two directions.

<figure><img src="../../.gitbook/assets/transfer-pdf.jpg" alt="The Transfer PDF with a summary row for the outbound arrival and a row for the homebound departure."><figcaption><p>The summary of the Transfer PDF.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/transfer-excel.jpg" alt="The Outbound arrivals sheet of the Transfer Excel with a row for each guest, showing airport, hotel, booking number, name, age, and phone."><figcaption><p>The Outbound arrivals sheet of the Transfer Excel.</p></figcaption></figure>

## Reference

### Before you start

* A guest is listed once for each direction: the arrival at the guest's first stay, on the day the outbound transport lands, and the departure from the last stay, on the day the home transport leaves. A list for one hotel shows no arrival for a guest who comes from another hotel, and no departure for a guest who goes on to another.
* The arrival period finds arrivals and the homebound departure period finds departures. A booking that matches either is found.
* An infant has no transfer product. It is listed, and counted as with a transfer, on a ride where another guest of its booking has one.
* The age is the age on the day of the ride. Infant is under 2, child is 2 to 11, and adult is 12 and older. See [Ages and guest types](how-the-lists-work.md#ages-and-guest-types).
* Without the right to see personal data, names, titles, ages, phone numbers, SSR codes, and the guest's transport comments are left empty. The PDF and the phone page print **Name hidden**.

### Configuration

* **Excel**: the sheets **Outbound arrivals** and **Homebound departures**, with a row for each guest and ride. A period on one direction only gives that sheet only. Each row starts with the airport or station at the other end, then the hotel, booking number, name, title, age, SSR, phone, and transfers, then the date, time, and transport of the ride. The sheets end with the guest's transport comments.
* **PDF** (English and German): a part for each type of transport, a summary, a table for each flight, train, or bus with its bookings and guests, totals for each table, and the guests for each hotel. After a hotel, **(1st stay)** or **(last stay)** shows for a guest with more than one stay. At a one-way hotel, **One way out** or **One way home** shows.
* **Transfer Phone**: a PDF in English, 105 mm wide. For each day, the departures come before the arrivals.
* Transfers print with their days and flagged attributes, baggage for each category, and the seat on the way home. They print no discounts and no supplements.
* A bus or train prints the times of its timetable, or **(no times in the timetable)** when it has none. The pickup point is not printed.
* **Guests**: **With transfer** lists the guests that have a transfer product (the default). **All** lists every guest.
* **Transportation**: flight, train, bus, or own transport. Empty means all. Own transport is a hotel-only booking, or a booking on a car transport.
* Filters of **Transfer**: **Language**, **Booking No.**, **Supplier**, **Outbound arrival**, **Homebound departure**, **Booking period**, **Transportation**, **Guests**, **Guide team**, and the pickers. **Transfer Phone** has the same filters, except **Language**, **Supplier**, and **Guests**.
* The list does not print an XML. The older Transfer List XML has no replacement.

## Related pages

* [Lists](./)
* [How the lists work](how-the-lists-work.md)
* [Flight Transfer List](../../flight-transfer/flight-transfer-list.md)
* [Lists (old page)](../lists.md)
