---
description: >-
  Guide Info gives guides every guest at their hotels, as an Excel sheet or as a
  page for a phone.
---

# Guide Info

**Export › Lists › Guide Info** and **Guide Info Phone**

## Purpose

Guides use Guide Info to call each booking and to know who arrives, who has a birthday, and which extras and comments to expect. Guide Info is an Excel workbook. Guide Info Phone is a PDF page 105 mm wide, made for a phone, with numbers you tap to call. Together they replace the Guide List, Guide List V2, and Guide List PDF of the older [Lists](../lists.md) page.

## How to use

### Create Guide Info

1. Open **Export › Lists**, and in **List** choose **Guide Info**.
2. Choose **Outbound arrival**, **Stay period**, **Booking period**, or enter a **Booking No.**
3. Optional: choose a **Guide team**, or narrow the list with the pickers.
4. Click **Display**. Use the **Summary** and **Guests** buttons to switch sheets.
5. Click **Download** to get the Excel file.

### Create Guide Info Phone

1. In **List**, choose **Guide Info Phone**.
2. Choose the periods and filters in the same way.
3. Click **Display**, and then click **Download** to get the PDF.

**Where it shows up**

* The Guide App keeps its own lists. See [Guide App lists](../../guest-app/guide-app/lists.md).

## Examples

A guide wants to call every booking that stays at one hotel in the coming week.

1. Choose **Guide Info**, and set **Stay period** to the week.
2. Next to **Hotels**, click **Edit**, choose the hotel, and click **OK**.
3. Click **Display**, and open the **Guests** sheet.

The sheet has a row for each guest and stay, with the hotel first, then the units, the booking number, the main guest, the phone number, the pax type, and the age. The **Summary** sheet shows the guests and bookings, the transport, the units for each hotel, and the transfers.

<figure><img src="../../.gitbook/assets/guide-info-guests.jpg" alt="The Guests sheet of Guide Info with a row for each guest, showing hotel, units, booking number, main guest, phone, pax type, and age."><figcaption><p>The Guests sheet of Guide Info.</p></figcaption></figure>

On the phone page, the first page is the summary. Each hotel starts a new page with its bookings, a **Call** line with the main guest's phone number, the guests, and a **Birthday** line when a guest has a birthday during the stay.

<figure><img src="../../.gitbook/assets/guide-info-phone-bookings.jpg" alt="A Guide Info Phone page for one booking, with a Call line, the guests with their ages and extras, and a birthday line."><figcaption><p>A booking on the Guide Info Phone page.</p></figcaption></figure>

## Reference

### Before you start

* Which guests: every guest of the search, with or without a transfer, including hotel-only stays and guests at one-way hotels.
* The age and guest type follow [Ages and guest types](how-the-lists-work.md#ages-and-guest-types). With **Hide Age On Vouchers and Lists** selected, an adult's age, date of birth, birthday, and the age the adult turns are left empty.
* Without the right to see personal data, names, ages, phone numbers, email addresses, and comments are left empty. The phone page prints **Name hidden**.

### Configuration

* **Guide Info Excel**: the **Summary** sheet shows the guests and bookings, the transport, the units for each hotel, and the transfers. The **Guests** sheet has a row for each guest and stay, in the order hotel, check-in, booking number, unit, and guest. It has a column for each baggage category found on the list.
* **Units**: a room booked as two lines counts as one unit. Fictive rooms do not count. The **Units** column can be summed.
* **Main guest**: the first passenger of the booking. The main guest's phone is the guest's own, otherwise the booking's. Another guest shows only the guest's own phone. A phone number prints as stored, with the customer's own prefix.
* **Birthday in stay**: a birthday from check-in to check-out, both days included, with the age the guest turns.
* **Extras and comments**: the extras of the brand's hotel list categories, the discounts that are on the room list, every supplement, the attributes marked **Appears on hotel list**, and the guide, customer, hotel, and internal comments, with the guest's own transport comments.
* **Guide Info Phone**: a PDF in English, 105 mm wide. The summary comes first, then a page for each hotel. Each comment has an orange bar. Phone numbers can be tapped to call.
* Filters: **Booking No.**, **Outbound arrival**, **Stay period**, **Booking period**, **Guide team** (office users), and the pickers.

## Related pages

* [Lists](./)
* [How the lists work](how-the-lists-work.md)
* [Passengers](passengers.md)
* [Guide App lists](../../guest-app/guide-app/lists.md)
* [Lists (old page)](../lists.md)
