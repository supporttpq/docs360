---
description: >-
  Every email type in the Email Center, sorted by purpose. Open a template for
  its conditions, variables, and limits.
---

# All templates

**Email Setup › Email Center**

{% hint style="info" %}
**The same for all booking emails**

The customer needs an email address, the template must be active, and most types need the booking status OK. Thank you for booking, the payment emails, and the insurance emails leave out last-minute (LMS) bookings. Each template page lists the exact conditions.

**Queue at activation** shows who can get the email at once when you activate the template.
{% endhint %}

## Booking

| Template                                            | Sent                                                            | How often          | Attached | Queue at activation                   |
| --------------------------------------------------- | --------------------------------------------------------------- | ------------------ | -------- | ------------------------------------- |
| [Thank you for booking](thank-you-for-booking.md)   | After a booking is made                                         | Once               | Ticket   | Bookings made in the last 7 days      |
| [Booking updated](booking-updated.md)               | After a booking is changed                                      | After every change | Ticket   | Bookings changed in the last 7 days   |
| [Reservation canceled](reservation-canceled.md)     | After a booking is canceled, on or before departure. Status CXL | Once               | Ticket   | Bookings canceled in the last 14 days |
| [Wait list booking](wait-list-booking.md)           | After a booking with the status WL is made                      | Once               |          | **All** with a future departure       |
| [Seat Email Reminder](seat-email-reminder.md)       | 7 to 60 days before departure, if no seat is reserved           | Once               |          | **All** that depart in 7 to 60 days   |
| [Attributes are missing](attributes-are-missing.md) | When an extra needs details that aren't filled in               | Once               |          | **All** with a future departure       |
| [Vouchers Generated](vouchers-generated.md)         | Shortly before departure, when the vouchers are ready           | Once               | Vouchers | Bookings that depart soon             |

## Payments

| Template                                                                | Sent                                                                    | How often             | Attached | Queue at activation                          |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | --------------------- | -------- | -------------------------------------------- |
| [Payment preminder](payment-preminder.md)                               | Before the second or the final payment is due                           | Once per payment      |          | Payments due within the days in When to Send |
| [Payment reminder](payment-reminder.md)                                 | After a payment is overdue                                              | Once per payment      |          | **All** with a future departure              |
| [Payment ReReminder](payment-rereminder.md)                             | After Payment reminder, if the payment is still missing                 | Once per payment      |          | **All** with a future departure              |
| [Booking canceled in 48 hours](booking-canceled-in-48-hours.md)         | When a payment is 7 or more days overdue. It doesn't cancel the booking | Once                  |          | **All** with a future departure              |
| [Deposit received](deposit-received.md)                                 | When the deposit is paid, but not the full price                        | Once                  |          | **All** with a future departure              |
| [Second payment received](second-payment-received.md)                   | When the second payment is paid                                         | Once                  |          | **All** with a future departure              |
| [Full payment received](full-payment-received.md)                       | When the booking is fully paid                                          | Once                  | Ticket   | **All** with a future departure              |
| [Individual Payment Email](individual-payment-email.md)                 | When you click **Individual Payments** on the booking                   | Each time you send it | Ticket   | No queue                                     |
| [Deposit received per passenger](deposit-received-per-passenger.md)     | When a passenger has paid their deposit                                 | Once per passenger    |          | **All** with a future departure              |
| [Full Individual Payment Received](full-individual-payment-received.md) | When a passenger has paid their full share                              | Once per passenger    |          | **All** that aren't home yet                 |
| [Pending payment notification](pending-payment-notification.md)         | When the payment provider needs more time                               | Once                  |          | **All** with a future departure              |
| [Captured money but no allotment](captured-money-but-no-allotment.md)   | When a customer has paid, but the last seat or room was just sold       | Once                  |          | **All** with a future departure              |

## Flight changes

| Template                                                                                            | Sent                                                             | How often                | Attached | Queue at activation                                  |
| --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------ | -------- | ---------------------------------------------------- |
| [Flight Changes Email](flight-changes-email.md)                                                     | When a flight is changed                                         | Once per flight change   | Ticket   | **All** changes not sent yet, until the trip is over |
| [Flight Changes Tiny, Small, and Large (Earlier and Later), Flight Number](flight-changes-email.md) | Used in place of Flight Changes Email, by the size of the change | See Flight Changes Email | Ticket   |                                                      |
| [Flight Changes SMS](flight-changes-email.md)                                                       | As the SMS reminder                                              | See Flight Changes Email |          |                                                      |

## Insurance and questionnaires

| Template                                                                      | Sent                                                                        | How often | Attached | Queue at activation                        |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------- | -------- | ------------------------------------------ |
| [Insurance information missing](insurance-information-missing.md)             | 14 to 60 days after booking, if a passenger's own insurance isn't filled in | Once      |          | Bookings made 14 to 60 days ago            |
| [Insurance information still missing](insurance-information-still-missing.md) | 10 days after the first email, if it's still missing                        | Once      | Ticket   | Only first emails sent exactly 10 days ago |
| [Questionnaire After Deposit Paid](questionnaire-after-deposit-paid.md)       | When the deposit was paid today or yesterday                                | Once      |          | Deposits paid today or yesterday           |
| [Welcome home](welcome-home.md)                                               | After the return day                                                        | Once      |          | 7 return days                              |
| [Welcome Home Reminder](welcome-home-reminder.md)                             | After the return day, if the questionnaire isn't answered                   | Once      |          | One return day                             |

## Extras, gift cards, and time share

| Template                                                         | Sent                                                           | How often                    | Attached      | Queue at activation                       |
| ---------------------------------------------------------------- | -------------------------------------------------------------- | ---------------------------- | ------------- | ----------------------------------------- |
| [Product Reservation Email](product-reservation-email.md)        | When a parking extra is reserved                               | Once per reservation         |               | **All** reservations that haven't started |
| [CarRegistration](car-registration.md)                           | When the registration number for an extra is filled in         | Once per passenger and extra |               | **All** with a future check-in            |
| [Giftcard Email](giftcard-email.md)                              | When a gift card is paid                                       | Once per gift card           | The gift card | No queue                                  |
| [Time share fee created notification](time-share-fee-created.md) | When a service fee is created                                  | Once per fee                 |               | **All** unpaid fees without this email    |
| [Time share fee preminder and reminder](time-share-reminders.md) | On the date of the fee plus the release days, if it isn't paid | Once each per fee            |               | Only fees that reach their day            |

## Sent by you

| Template                                                         | Sent                                       | How often                 | Attached                 | Queue at activation |
| ---------------------------------------------------------------- | ------------------------------------------ | ------------------------- | ------------------------ | ------------------- |
| [Email sent from view all bookings](email-from-all-bookings.md)  | To the bookings you select in All Bookings | Each time you send it     | Ticket and your document | No queue            |
| [Email sent from Customer Export](email-from-customer-export.md) | To the customers you select                | Each time you send it     | Your document            | No queue            |
| [Destination Email](../../destination-sms-mappings.md)           | By the Guide App and after an extra order  | For each message or order |                          |                     |

## Hotels, suppliers, and finance

These emails go to your partners or your own team. Many of them belong to the company: [only the template of the first brand is used](../how-automatic-emails-work.md).

| Template                                                                | Sent                                                         | Template used                                           | Attached           |
| ----------------------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------- | ------------------ |
| [Hotel Reporting](hotel-reporting.md)                                   | By the schedule on the hotel                                 | First brand                                             | The list           |
| [Extras Reporting](extras-reporting.md)                                 | By the schedule on the extra                                 | First brand                                             | The list           |
| [Extras Category Reporting](extras-category-reporting.md)               | By the schedule on the extra category                        | First brand                                             | The list           |
| [Supplier Extras Reporting](supplier-extras-reporting.md)               | By the schedule on the supplier                              | First brand                                             | The list           |
| [Seats vs Beds Reporting](seats-vs-beds-reporting.md)                   | By its schedule                                              | The brand in the schedule                               | The report         |
| [Financial Export Email](financial-export-email.md)                     | By the financial export settings                             | First brand                                             | The export         |
| [Creditor Invoice](creditor-invoice.md)                                 | When Tourpaq makes an invoice for the creditor               | First brand                                             | The invoice        |
| [Early booking rooming list](early-booking-rooming-list.md)             | By the early booking rule on the hotel                       | First brand                                             | The list           |
| [Stop sales introduction](stop-sales-introduction.md)                   | When a stop sale is created                                  | First brand                                             |                    |
| [Hotel release](hotel-release.md)                                       | When a release gives back rooms                              | The brand of the hotel. If it has none, the first brand |                    |
| [Reporting Schedule Communication](reporting-schedule-communication.md) | By the schedule on the transport or its supplier             | First brand                                             | The passenger list |
| [Hotel Contract](hotel-contract.md)                                     | When you send a hotel contract                               | The brand in the header                                 | The contract       |
| [Request more rooms](request-more-rooms.md)                             | When you ask a hotel for rooms from the Dashboard            | The brand of the price list                             |                    |
| [Special offer Rejected](special-offer-rejected.md)                     | When you reject a special offer from a hotel or for an extra | The brand in the header                                 |                    |

## Not used

You can select these types in **Email Type**, but Tourpaq doesn't send them: **Thank you for your LMS booking**, **Quotation list**, **Documents Uploaded**, and **Mail Platform For Sms**.

## In other menus

* [Dynamic Email/SMS Center](../../dynamic-e-mail-sms-center/): Dynamic Email, Confirmation Hotel, and Confirmation Transfer.
* [Destination SMS Mappings](../../destination-sms-mappings.md): messages of the Guide App and of extra orders.
* **Brands › Select Offer**: Select Offer SMS.

## Related pages

* [How automatic emails work](../how-automatic-emails-work.md)
* [Dynamic Email/SMS Center](../../dynamic-e-mail-sms-center/)
* [Ticket Attachments](../../tickets-attachments/)
