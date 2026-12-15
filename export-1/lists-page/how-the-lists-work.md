---
description: >-
  The rules the Lists page applies to every list: periods, which guests and
  stays appear, ages, who sees what, and the export log.
---

# How the lists work

## Purpose

The lists on the [Lists](./) page follow the same rules. This page explains them once, so each list page can stay short. Read it when a list shows a guest you did not expect, leaves one out, or prints an age that differs from another list.

## Periods

Each list searches by the periods it offers. A period needs a **From** date, a period can span at most one year, and a booking number replaces the period on the lists that have **Booking No.**

| Period                  | What it finds                                                                                                                                                                                                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Outbound arrival**    | Guests whose outbound transport lands at the destination in the period. The landing day counts. A flight that takes off at 23:30 on 12 November and lands at 05:00 on 13 November arrives on 13 November. A hotel-only stay, or a later leg of a combination trip, counts by its check-in day. |
| **Homebound departure** | Guests whose homebound transport leaves the destination in the period. The take-off day counts, not the check-out day. A flight that leaves at 00:30 on 26 November departs on 26 November, also when the guest checked out on 25 November.                                                    |
| **Stay period**         | Guests who are at the hotel in the period: check-in on or before its last day, and check-out on or after its first day. A guest who checked out before the period is not listed.                                                                                                               |
| **Booking period**      | Bookings made in the period.                                                                                                                                                                                                                                                                   |
| **Cancellation period** | Bookings canceled in the period. Only on [Cancellations](cancellations.md).                                                                                                                                                                                                                    |

## Which guests and stays appear

* **A room change is one stay.** When a guest changes room within the same hotel, the list shows one stay, under its first check-in, with each room and its own dates. It does not show a second arrival on the day of the change.
* **Combination trips.** Each hotel of a combination trip lists only the part of the booking spent at that hotel. A guest can be a child at one hotel and an adult at the next, because the age is taken on the check-out day of each hotel.
* **Fictive rooms and one-way hotels.** Arrivals, Cancellations, Manifest, and Fast Check-in leave them out. Guide Info, Passengers, and the transfer lists include guests at one-way hotels.
* **Tailor-made trips.** A trip sold on a fictive room, with its hotels as separate lines, starts at the first real hotel and ends at the last one. The outbound flight shows at the first hotel only and the home flight at the last hotel only.
* **Room numbers.** A room number prints on the room it was given for, at the hotel it was given for. When a booking line has several rooms, every guest on the line shows all the line's room numbers, because Tourpaq does not store which guest has which room.
* **Counts.** A guest counts once per hotel, also when the guest is on two room lines there. A booking is named by its first passenger.

## Ages and guest types

* **The day the age is taken.** The hotel lists, Guide Info, and Passengers use the check-out day of the stay. The transfer lists use the day of the ride. A guest can therefore be one year older on a transfer list than on a hotel list.
* **Infant, child, or adult on the hotel lists, Guide Info, and Passengers.** Tourpaq uses the child price ages of the hotel. When the hotel has none, it uses the maximum child age of the brand. When the age is unknown, it uses the title.
* **Infant, child, or adult on the transfer lists.** Infant is under 2, child is 2 to 11, and adult is 12 and older.
* **Infant ages** print in months on the PDF and phone pages.
* **Hide Age On Vouchers and Lists.** In **System setup › General Information**, select **Hide Age On Vouchers and Lists** to leave an adult's age empty on every list. On Guide Info and Passengers it also hides an adult's date of birth, birthday, and the age the adult turns. Children and infants keep their ages.

## Who sees what

* **Personal data.** Without the right to see personal data in hotel lists, a list shows booking numbers only. Names, titles, ages, nationality, passport numbers, phone numbers, email addresses, addresses, SSR codes, and comments are left empty, and the phone pages print **Name hidden**. The counts of adults, children, and infants stay correct.
* **Brands.** A list holds only the brands of the user who creates it. A user who belongs to no brand sees what the filters ask for.
* **Suppliers.** A supplier's login gets the lists ticked for it, and only its own hotels and legs. A supplier can have six lists: Arrivals, Cancellations, Manifest, Fast Check-in, Transfer, and Transfer Phone. The two transfer lists go together. A supplier sees no booking made after today, and nothing outside the supplier available days of the company. An office user who picks a supplier sees that supplier's view.
* **Guides.** A guide's login gets only the guide's own hotels and resorts. A guide login that has no guide linked gets an empty list. A guide can have all eleven lists. An office user can pick a **Guide team** to see one guide's hotels and resorts.
* **Ticks.** Under **Users › Suppliers** and **Users › Guides**, the **Hotel Lists** tab lists which lists a supplier or guide may have. When nothing is ticked, the supplier or guide gets every list the role allows. A tick never gives a list outside the role's own.
* **Roles.** Administrator, Sales, Support, Guide, and Supplier see the page. Support sees it as Administrator does.

{% hint style="info" %}
The supplier available days of the company cut the arrivals of every external role. Internal roles, such as Administrator, Sales, Support, Brand Manager, and Guide Team, are not cut.
{% endhint %}

## Export log

Every list you create from the Lists page is logged under **Setup › Internal Logs**, with the type **Hotel list export**. The entry shows the user, the list with its format and language, and the filters. Displaying the list again, or downloading it, adds no entry. The older lists are not logged.

## The older lists stay

The older [Lists](../lists.md) page stays in the menu until every company has moved to the lists on the new page. Schedules still send the older lists. The table shows which older list each list replaces.

| List                              | Replaces                                                                                                                                                                                |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Arrivals](arrivals.md)           | Hotel List, and its PDF variants                                                                                                                                                        |
| [Cancellations](cancellations.md) | Ccl Bookings List                                                                                                                                                                       |
| [Manifest](manifest.md)           | The rooming lists, in PDF, Excel, and XML. The old Hotel Manifest CSV stays on the older page.                                                                                          |
| [Fast Check-in](fast-check-in.md) | Fast Checkin PDF                                                                                                                                                                        |
| [Guide Info](guide-info.md)       | Guide List, Guide List V2, Guide List PDF                                                                                                                                               |
| [Passengers](passengers.md)       | Passengers List, Passenger List PDF                                                                                                                                                     |
| [Labels](labels.md)               | Label List                                                                                                                                                                              |
| [Transfer](transfer.md)           | Departure Homebound, Departure Homebound PDF, Transfer List (EN), Transfer List (DE), Transfer List Homebound, Transfer List XML, Buslist PDF, Airlist PDF, TrainList PDF, Airport List |

The Guide App keeps its own lists. See [Guide App lists](../../guest-app/guide-app/lists.md).

## Related pages

* [Lists](./)
* [Lists (old page)](../lists.md)
* [Guide App lists](../../guest-app/guide-app/lists.md)
* [Child price in price list](../../booking/new-booking/child-price/child-price-in-price-list.md)
