---
description: >-
  The Arrivals list shows the bookings that check in at a hotel in a period, as
  PDF or Excel.
---

# Arrivals

**Export › Lists › Arrivals**

## Purpose

Send Arrivals to a hotel so it knows which bookings arrive, in which rooms, and on which board. It replaces the Hotel List and its PDF variants of the older [Lists](../lists.md) page.

## How to use

### Create the list

1. Open **Export › Lists**, and in **List** choose **Arrivals**.
2. Choose a **Language**.
3. Choose **Outbound arrival**, **Booking period**, or both.
4. Optional: choose a **Supplier**, or narrow the list with **Transports**, **Real Transports**, **Destinations**, **Resorts**, **Hotels**, or **Rooms**.
5. Click **Display**, and then click **Download** to get the file as PDF or Excel.

**Where it shows up**

* A supplier gets only its own hotels. See [How the lists work](how-the-lists-work.md#who-sees-what).

## Examples

You send the arrivals of the coming month to one hotel.

1. Choose **Arrivals**, choose **English**, and set **Outbound arrival** to the month.
2. Next to **Hotels**, click **Edit**, choose the hotel, and click **OK**.
3. Click **Display**.

The PDF starts with a summary of the hotels and gives the hotel its own page. Each stay shows its check-in, check-out, and nights, and under it the bookings with their rooms, board, guests, and ages.

<figure><img src="../../.gitbook/assets/arrivals-pdf.png" alt="The Arrivals PDF for one hotel, with the stay dates and a booking with its rooms, board, and guests."><figcaption><p>The Arrivals PDF for one hotel.</p></figcaption></figure>

## Reference

### Before you start

* Which bookings: bookings with the status OK or locked that have at least one passenger who is not canceled, and whose stay starts in the period. The outbound arrival period goes by the day the flight lands. A hotel-only stay or a later leg of a combination goes by its check-in. See [Periods](how-the-lists-work.md#periods).
* The PDF and the Excel leave out guests' names, ages, and the hotel comment when you do not have the right to see personal data.

### Configuration

* **PDF** (English and German): a page for each hotel with its name, code, resort, email, and the counts of bookings, rooms, and guests. Each stay shows its check-in, check-out, and nights. Each booking shows its number, the first passenger, the rooms with their unit numbers, the board, the guests as adults, children, and infants, the ages, the booking date, **Travel with**, and the hotel comment. The page header shows the company, the date, and the periods searched.
* **Excel**: one row for each booking and room line, in the sheet **Arrivals**. It has the same facts in columns: hotel, resort, check-in, check-out, nights, booking number, name, unit, units, unit numbers, board, adults, children, infants, ages, booked, **Travel with**, and comment.
* The list shows no confirmation request and no standing notices.
* It does not offer the stay period, the **No Real Transport** option, the ZIP option, or the column choice of the older Hotel List.

## Related pages

* [Lists](./)
* [How the lists work](how-the-lists-work.md)
* [Manifest](manifest.md)
* [Lists (old page)](../lists.md)
