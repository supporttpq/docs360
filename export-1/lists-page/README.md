---
description: >-
  Create hotel, guide, and transfer lists in Tourpaq Office, view them on
  screen, and download them as PDF, Excel, or XML.
---

# Lists

**Export › Lists** (the menu item with the **New** badge)

## Purpose

Use the Lists page to create the lists you send to hotels, guides, and transfer companies, or print for your own team. Each list is offered once, in the formats and languages it comes in. The page replaces the hotel, guide, and transfer lists of the older [Lists](../lists.md) page, which stays in the menu next to it until every company has moved to the lists on this page.

## How to use

### Create a list

1. Open **Export › Lists**. The menu has two **Lists** items. The one with the **New** badge is this page.
2. In **List**, choose a list. The lists are grouped under the headings **Stay**, **Move**, **Extras**, and **Destination**, in this order. A heading without a list is not shown, so **Extras** does not appear until it has lists.
3. If **Language** appears, choose a language.
4. Choose a period, or enter a booking number if the list has **Booking No.** The period you choose depends on the list: see [Periods](how-the-lists-work.md).
5. Optional: narrow the list. Next to **Transports**, **Real Transports**, **Destinations**, **Resorts**, **Hotels**, or **Rooms**, click **Edit**, choose what you want, and click **OK**. A filter you leave empty means everything you may see, hidden hotels included.
6. Click **Display**. The list opens in a viewer under the filters.
7. To keep the list, click **Download** and choose a format.

<figure><img src="../../.gitbook/assets/lists-list-picker.jpg" alt="The List drop-down open, with the lists grouped under Stay, Move, and Destination."><figcaption><p>The List drop-down groups the lists under Stay, Move, and Destination.</p></figcaption></figure>

{% hint style="info" %}
**Display** only shows the list on screen. **Download** is the only way to get a file. Both stay unavailable until you have chosen a period or a booking number. Point at **Display** to see what is missing.
{% endhint %}

### Read the viewer

* The formats of a list are tabs above the viewer, for example **PDF** and **Excel**.
* A PDF shows as the pages it prints on. A phone page shows at its own width, and the label sheet shows edge to edge.
* An Excel list shows as a table. A workbook with several sheets has a button for each sheet, for example **Summary** and **Guests**. The table shows the first 1,000 rows, and its footer says how many rows the file has. Download the file for all rows.
* XML has no viewer. Download it.
* A displayed list stays available for a few minutes. After that, **Download** tells you the list has expired. Click **Display** to create it again.

If you leave the page while a list is still being built, Tourpaq stops building it.

### Start over

Click **Clear** to empty the filters. The number next to **Clear** is the count of filters you have set. When you change list, the filters the list does not use are cleared.

**Where it shows up**

* The lists you can choose depend on your role and, for suppliers and guides, on the lists ticked for them. See [How the lists work](how-the-lists-work.md).
* Every list you create is logged under **Setup › Internal Logs**.

## Examples

You want to know who arrives at one hotel during the past month.

1. In **List**, choose **Arrivals**.
2. In **Outbound arrival**, open the calendar, and choose **Last 30 days**.
3. Next to **Hotels**, click **Edit**, choose **Beyond Resort Kata**, and click **OK**.
4. Click **Display**.

The PDF opens with a summary of the hotels, followed by a page for the hotel. Click **Download** and choose **Excel** to get the same bookings as a sheet.

<figure><img src="../../.gitbook/assets/lists-page-arrivals-excel.png" alt="The Lists page with Arrivals chosen, the Hotels filter set, and the Excel tab showing one row for each booking and room."><figcaption><p>Arrivals for one hotel, shown in the Excel tab of the viewer.</p></figcaption></figure>

## Reference

### Before you start

* Roles that see the page: Administrator, Sales, Support, Guide, and Supplier. Guides and suppliers get only their own lists. See [How the lists work](how-the-lists-work.md#who-sees-what).
* Without the right to see personal data in hotel lists, names, ages, and contact details are left empty. The counts stay.

### Configuration

Which filters you see depends on the list.

| Field                                                                                     | What it does                                                              | Used by                                                                                                                              |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **List**                                                                                  | The list to create.                                                       | All                                                                                                                                  |
| **Language**                                                                              | The language of the list.                                                 | Arrivals, Cancellations, Manifest, Passengers, Transfer                                                                              |
| **Booking No.**                                                                           | One booking. With a booking number you need no period.                    | Cancellations, Manifest, Fast Check-in, Guide Info, Guide Info Phone, Passengers, Passengers Phone, Labels, Transfer, Transfer Phone |
| **Supplier**                                                                              | Only the hotels and legs of one supplier.                                 | Arrivals, Cancellations, Manifest, Fast Check-in, Transfer                                                                           |
| **Outbound arrival**                                                                      | The day the outbound transport lands at the destination.                  | All                                                                                                                                  |
| **Homebound departure**                                                                   | The day the homebound transport leaves the destination.                   | Transfer, Transfer Phone                                                                                                             |
| **Stay period**                                                                           | Guests who are at the hotel in the period.                                | Manifest, Guide Info, Guide Info Phone, Passengers, Passengers Phone                                                                 |
| **Booking period**                                                                        | The day the booking was made.                                             | Arrivals, Cancellations, Manifest, Guide Info, Guide Info Phone, Passengers, Passengers Phone, Labels, Transfer, Transfer Phone      |
| **Cancellation period**                                                                   | The day the booking was canceled.                                         | Cancellations                                                                                                                        |
| **Transportation**                                                                        | Limits the list to flight, train, bus, or own transport. Empty means all. | Transfer, Transfer Phone                                                                                                             |
| **Guests**                                                                                | **With transfer** (the default) or **All**.                               | Transfer                                                                                                                             |
| **Guide team**                                                                            | The hotels and resorts of one guide. Shown to office users.               | Guide Info, Guide Info Phone, Passengers, Passengers Phone, Transfer, Transfer Phone                                                 |
| **Count extras**                                                                          | The extras category to count on the labels.                               | Labels                                                                                                                               |
| **One per guest**                                                                         | One label for each guest.                                                 | Labels                                                                                                                               |
| **Transports**, **Real Transports**, **Destinations**, **Resorts**, **Hotels**, **Rooms** | Pick one or more. Empty means all.                                        | All                                                                                                                                  |
| **Clear**                                                                                 | Empties the filters.                                                      | All                                                                                                                                  |
| **Display**                                                                               | Shows the list in the viewer.                                             | All                                                                                                                                  |
| **Download**                                                                              | Gives you the file. You choose the format.                                | All                                                                                                                                  |

A period needs a **From** date, and it can span at most one year.

## Related pages

* [How the lists work](how-the-lists-work.md)
* [Arrivals](arrivals.md), [Cancellations](cancellations.md), [Manifest](manifest.md), [Fast Check-in](fast-check-in.md)
* [Guide Info](guide-info.md), [Passengers](passengers.md), [Labels](labels.md), [Transfer](transfer.md)
* [Lists (old page)](../lists.md)
