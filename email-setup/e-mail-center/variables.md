---
description: >-
  A variable is a code in square brackets. Tourpaq replaces it with the details
  of the booking when it sends the email.
---

# Variables

**Email Setup › Email Center**

| You write                                                                                 | The customer reads                                   |
| ----------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Dear `[CustomerFirstName]`, your trip to `[ResortName]` starts on `[PriceListTrAllDate]`. | Dear Anna, your trip to Alanya starts on 14-06-2027. |

## Add a variable

* In the subject: click **Insert Variable**. The variable is added at the end; move it to where you need it.
* In the body: place the cursor, open the **Variable** list in the editor, and select the variable.
* For a link, don't use the list. Follow the steps in [Links in emails](links-in-emails.md).

## Rules

* Keep the spelling, the capitals, and the square brackets exactly as in the list. `[bookingnumber]` doesn't work.
* Use only the variables on the [page of the template](email-templates/). A variable from another email type isn't filled in, and the customer sees the code.
* You can't change the format of dates.

## All variables

The last column shows the emails that fill in the variable. All emails about a booking includes the messages of the [Dynamic Email/SMS Center](../dynamic-e-mail-sms-center/).

### Customer and booking

| Variable              | Becomes                                       | Filled in for                                                                                        |
| --------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `[BookingNumber]`     | 48213                                         | All emails about a booking                                                                           |
| `[CustomerFirstName]` | Anna                                          | All emails about a booking                                                                           |
| `[CustomerLastName]`  | Lind                                          | All emails about a booking                                                                           |
| `[Email]`             | anna.lind@example.com, the customer's address | All emails about a booking                                                                           |
| `[SalesPerson]`       | Peter Holm, the user on the booking           | All emails about a booking                                                                           |
| `[CurrentDate]`       | 28-12-2026 09:15, the moment of sending       | All emails except Giftcard Email, Hotel release, Stop sales introduction, and Special offer Rejected |

### Trip

| Variable               | Becomes                        | Filled in for                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ---------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `[PriceListTrAllDate]` | 14-06-2027, the departure date | Thank you for booking, Booking updated, the payment reminders, Booking canceled in 48 hours, Seat Email Reminder, Wait list booking, Individual Payment Email, Pending payment notification, Email sent from view all bookings, flight change emails, Product Reservation Email, Request more rooms, dynamic messages                                                                                                                                                                                                                                   |
| `[HotelName]`          | Hotel Sunrise                  | Thank you for booking, Booking updated, Reservation canceled, the payment reminders, Booking canceled in 48 hours, Individual Payment Email, Pending payment notification, Captured money but no allotment, Email sent from view all bookings, Seat Email Reminder, Wait list booking, Vouchers Generated, Attributes are missing, the insurance emails, Questionnaire After Deposit Paid, Welcome home, Welcome Home Reminder, Hotel Reporting, Stop sales introduction, Hotel Contract, Request more rooms, dynamic messages                          |
| `[ResortName]`         | Alanya                         | Thank you for booking, Booking updated, Reservation canceled, the payment reminders, Booking canceled in 48 hours, Individual Payment Email, Pending payment notification, Captured money but no allotment, Email sent from view all bookings, Seat Email Reminder, Wait list booking, Vouchers Generated, Attributes are missing, the insurance emails, Questionnaire After Deposit Paid, Welcome home, Welcome Home Reminder, Hotel Reporting, Hotel Contract, Request more rooms, dynamic messages, Deposit received, Deposit received per passenger |
| `[RoomCode]`           | A2, the code of the room       | Reservation canceled, the insurance emails, Questionnaire After Deposit Paid, Welcome home, Welcome Home Reminder, Stop sales introduction, Hotel Contract, Request more rooms                                                                                                                                                                                                                                                                                                                                                                          |
| `[StayStartDate]`      | 14/06/2027, the check-in date  | Thank you for booking, Booking updated, Individual Payment Email, Email sent from view all bookings                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `[StayEndDate]`        | 21/06/2027, the check-out date | The same emails as StayStartDate                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

### Dynamic messages

| Variable                  | Becomes                                                   | Filled in for                                                              |
| ------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------- |
| `[TransportSupplierName]` | Sunrise Airways, the supplier of the flight out           | Dynamic messages                                                           |
| `[AUTOBOOK - Transfer]`   | A link that adds a product. Its name follows the category | [Dynamic emails](../dynamic-e-mail-sms-center/links-that-add-a-product.md) |

### Payments

| Variable                 | Becomes                                         | Filled in for                                                           |
| ------------------------ | ----------------------------------------------- | ----------------------------------------------------------------------- |
| `[DepositDueDate]`       | 05-01-2027                                      | The payment reminders                                                   |
| `[SecondPaymentDueDate]` | 01-03-2027, if the booking has a second payment | The payment reminders                                                   |
| `[RestPaymentDueDate]`   | 30-04-2027                                      | The payment reminders, Deposit received, Deposit received per passenger |
| `[PaymentDate]`          | 01-03-2027, the date of the service fee         | The time share emails                                                   |
| `[InvoiceNumber]`        | 10482                                           | Creditor Invoice                                                        |
| `[CustomerName]`         | The person who receives the gift card           | Giftcard Email                                                          |

### Flight changes

| Variable                    | Becomes                                                              | Filled in for        |
| --------------------------- | -------------------------------------------------------------------- | -------------------- |
| `[OutboundAirline]`         | The airline of the flight out                                        | Flight change emails |
| `[OutboundFlightNumber]`    | TQ 1234                                                              | Flight change emails |
| `[OutboundDateOfDeparture]` | 14-06-2027                                                           | Flight change emails |
| `[OutboundDepartureTime]`   | 07:25                                                                | Flight change emails |
| `[OutboundDateOfArrival]`   | 14-06-2027                                                           | Flight change emails |
| `[OutboundArrivalTime]`     | 12:10                                                                | Flight change emails |
| `[Homebound…]`              | The same six for the flight home, such as `[HomeboundDepartureTime]` | Flight change emails |

### Parking and car

| Variable             | Becomes                             | Filled in for                              |
| -------------------- | ----------------------------------- | ------------------------------------------ |
| `[CarRegistration]`  | AB 12 345                           | CarRegistration, Product Reservation Email |
| `[Product]`          | The name of the parking extra       | Product Reservation Email                  |
| `[EntryDateTime]`    | The start of the parking            | Product Reservation Email                  |
| `[ExitDateTime]`     | The end of the parking              | Product Reservation Email                  |
| `[ConfirmationCode]` | The code of the parking reservation | Product Reservation Email                  |

### Links and tracking

See [Links in emails](links-in-emails.md).

## Related pages

* [Links in emails](links-in-emails.md)
* [All templates](email-templates/)
