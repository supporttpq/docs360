# Email Templates

### Overview

Use **Email Templates** to create and manage automated emails sent by the system.

Templates keep your messages consistent. They can also insert booking details automatically.

### Where to manage templates

You manage most templates in the [Email Center](e-mail-center.md).

### Purpose

Use email templates to:

* Standardize communication with customers.
* Insert booking details using placeholders.
* Decide which templates are active.
* Test templates before using them.

Most templates are sent automatically when the right conditions are met.

Automated emails can be sent to customers, hotel suppliers, or transport providers.

The system does two things:

* Picks the emails that should be sent.
* Sends them.

{% hint style="warning" %}
If a recipient does not have an email address, the email cannot be sent.
{% endhint %}

### Template fields

Each template has these fields:

* **From Email**: The “from” email address.
* **From Name**: The name shown in the inbox.
* **Activate**: Selected sends. Cleared blocks sending.
* **Subject**: The subject line.
* **Body**: The message text.

{% hint style="info" %}
**Placeholders** are short codes in the text.

The system replaces them with real data when sending.
{% endhint %}

### Common automatic emails

These are some of the most used templates:

* Booking confirmation (thank you for booking)
* Reservation canceled
* Payment preminder and payment reminder
* Deposit received and payment received
* Insurance information missing
* Welcome home and welcome home reminder
* Flight Changes Email
* Hotel and supplier reporting emails

### Full list of automatic emails

The list below is long by design. Many emails follow similar rules.

<details>

<summary>General rules used by many templates</summary>

Many templates share these rules:

* The same email is usually sent only once per booking.
* Booking status must match the email type.
* Departure date must not be in the past.
* Some emails are not sent for last-minute bookings.

Exact behavior can vary by setup and brand.

</details>

<details>

<summary>1–12: Booking, cancellation, payment, insurance, and questionnaires</summary>

**1. Thank you for booking**

Sent after a booking is created. An e-ticket is attached.

Typical conditions:

* The email has not been sent before.
* The booking was made in the last 7 days.
* Booking status is **OK**.
* Not a last-minute booking.
* Departure date is not in the past.

The email waits until the booking hasn't changed for the **Delay Minutes** of the template (about one minute for a booking made in Web Booking).

**2. Reservation canceled**

Sent after a booking is canceled. An e-ticket is attached.

Typical conditions:

* The email has not been sent before.
* Booking status is **CXL**.
* The booking was canceled on or before the departure date, in the last 14 days.

**3. Payment preminder**

Sent the number of days before the payment due date that you set in **When to Send**. It can be sent on the day of booking.

It can include a secure card payment link. Login is not required.

Typical conditions:

* The email has not been sent before.
* Booking status is **OK**.
* Not a last-minute booking.
* Departure date is not in the past.
* The second payment or the final payment is still unpaid.

**4. Payment reminder**

Sent the number of days after the payment due date that you set in **When to Send**.

Typical conditions:

* The email has not been sent before.
* Booking status is **OK**.
* Not a last-minute booking.
* Departure date is not in the past.
* Outstanding balance is above the **Payment reminder tolerance** in System Setup.

**5. Booking canceled in 48 hours**

Sent to bookings with missing payments and outstanding balances, seven or more days after the payment due date. The email is a notice. Sending it does not cancel the booking.

Typical conditions:

* The email has not been sent before.
* Booking status is **OK**.
* Not a last-minute booking.
* Departure date is not in the past.
* One or more payment rates are unpaid.

**6. Deposit received**

Sent when a deposit payment is received.

Typical conditions:

* The deposit is fully paid.
* The email has not been sent before.
* Booking status is **OK**.
* Not a last-minute booking.
* Departure date is not in the past.

**7. Insurance information missing**

Sent between **14 and 60 days after booking** when a passenger who travels on their own insurance has no insurance company and policy number filled in.

It can include a secure passenger details link. Login is not required.

Typical conditions:

* The email has not been sent before.
* Booking status is **OK**.
* Not a last-minute booking.
* Departure date is not in the past.

**8. Insurance information still missing**

Sent **10 days after** “Insurance information missing”.

Typical conditions:

* The email has not been sent before.
* Booking status is **OK**.
* Not a last-minute booking.
* Departure date is not in the past.
* “Insurance information missing” has already been sent.
* The insurance details are still missing.

**9. Second payment received**

Sent when the second payment is received.

Typical conditions:

* The second payment is fully paid.
* The email has not been sent before.
* Booking status is **OK**.
* Not a last-minute booking.
* Departure date is not in the past.

**10. Full payment received**

Sent when the booking is fully paid.

Typical conditions:

* The **Thank you for booking** email has been sent.
* The email has not been sent before.
* Booking status is **OK**.
* Not a last-minute booking.
* Departure date is not in the past.

**11. Welcome home**

Sent the number of days after return day that you set in **When to Send**.

It can include a secure questionnaire link. Login is not required.

Typical conditions:

* The email has not been sent before.
* Booking status is **OK**.

**12. Reporting Schedule Communication**

Sent by automated transport passenger reporting.

</details>

<details>

<summary>13–24: Last-minute bookings, booking changes, reminders, exports, wait list, vouchers</summary>

**13. Thank you for your LMS booking**

Not used. Tourpaq doesn't create this email for new bookings. The type still appears in **Email Type**.

**14. Booking updated**

Sent when a booking that already got its confirmation email is changed, also when only passenger or customer details change.

Examples include adding a product or changing room distribution.

Typical conditions:

* The change was made in the last 7 days.
* Booking status is **OK**.
* Departure date is not in the past.

**15. Hotel release**

Sent when hotel rooms are released.

**16. Flight Changes Email**

Sent when a flight change is made.

Typical conditions:

* The email has not been sent before.
* Booking status is **OK**.
* The departure date or the return date is not in the past.

**17. Welcome Home Reminder**

Sent the number of days after return day that you set in **When to Send**, if a questionnaire is still missing.

It can include a secure questionnaire link. Login is not required.

Typical conditions:

* The email has not been sent before.
* Booking status is **OK**.

**18. Seat Email Reminder**

Sent to let the customer know seats can be reserved.

Typical conditions:

* Booking status is **OK**.
* Departure is between 7 and 60 days away.
* The booking is at least 12 hours old.
* The booking has no seat product.

**19. Financial Export Email**

Sent based on settings per agency. It covers bookings in a specific interval.

**20. Questionnaire After Deposit Paid**

Sent after the deposit is paid.

Typical conditions:

* Booking departs in the future.
* Booking status is **OK**.
* Email has not been sent yet.
* “Thank you for booking” email has been sent.
* The deposit was fully paid today or yesterday.

**21. Wait list booking**

Sent when allotment is full, but wait list bookings are allowed.

Typical conditions:

* Booking departs in the future.
* Booking status is **WL**.
* Email has not been sent before.
* The booking hasn't changed for the **Delay Minutes** of the template (about one minute for a booking made in Web Booking).

**22. Vouchers Generated**

Sent after vouchers are generated.

Typical conditions:

* Booking departs in the future.
* Booking status is **OK**.
* Email has not been sent before.
* Departure is close (configured in system setup).
* All vouchers of the booking are generated.

**23. Attributes are missing**

Sent when required product attributes are missing.

Typical conditions:

* Booking departs in the future.
* Email has not been sent before.
* Booking status is **OK**.
* Departure within 30 days: the deposit is paid. Later departure: the booking is fully paid.

**24. Creditor Invoice**

Sent to creditors with financial information for hotels and products.

</details>

<details>

<summary>25–35: Reporting, documents, manual sends, payments waiting, and edge cases</summary>

**25. Hotel Reporting**

Sent based on intervals set in the hotel’s **Communication** tab.

**26. Extras Reporting**

Sent based on intervals set in the extra’s **Communication** tab.

**27. Supplier Extras Reporting**

Sent based on intervals set on the supplier.

**28. Documents Uploaded**

Sent to all eligible bookings when a document is uploaded for a transport, hotel, or product.

**29. Email sent from view all bookings**

Sent manually by an admin or seller to filtered bookings.

It is often used for changes or promotions.

**30. Email sent from Customer Export**

Sent manually by an admin or seller to filtered bookings.

It is often used for promotions.

**31. Request more rooms**

Sent to hotels from the **Dashboard** when more rooms are needed.

**32. Early booking rooming list**

Can include two emails, depending on settings:

* A rooming list email to the supplier.
* A financial invoice email to the creditor.

**33. Extras Category Reporting**

Sent based on intervals set in the extra category’s **Communication** tab.

**34. Pending payment notification**

Sometimes the payment provider (DIBS) needs more time.

This email tells the customer to wait for a final status.

**35. Captured money but no allotment**

This can happen when two customers pay at the same time.

One gets the last allotment. The other pays successfully too.

This email explains the situation. A refund may follow.

</details>

<details>

<summary>36–46: Individual payments, guest app templates, and confirmations</summary>

**36. Individual Payment Email**

Sent from the booking page to passengers with an email address.

It includes a link to the Customer Center for individual payment.

**37. Destination Email**

Used by the Destination or Guest App.

It can be used for:

* Order confirmation
* Excursion messages
* Arrival messages
* Hotel stay messages

**38. Hotel Contract**

Sent from the hotel contract, with the contract attached and a link to approve or reject. It needs an active template of this type.

**39. Product Reservation Email**

Sent to a passenger who bought a parking extra.

Typical conditions:

* Booking is fully paid.
* Reporting to APCOA succeeded.
* Latest APCOA report is older than 20 minutes.
* VRN (vehicle registration) is completed.
* Sent 30 days before departure.

**40. Special offer Rejected**

Sent when a hotel or extra special offer is rejected.

**41. Quotation list**

Sent to a potential customer with a quotation list.

**42. Stop sales introduction**

Sent when a new stop sale is created.

**43. Mail Platform For Sms**

Sent to notify the guest of different information.

**44. Dynamic Email / SMS**

Used for messages like reminders, welcomes, and product tips.

**45. Confirmation Hotel**

Sent to the hotel when a user clicks **Send hotel Confirm.** on a booking, not automatically, and only once per booking. The email has a link for the hotel to approve or reject, the booking number, hotel, customer name, number of guests (with the children's ages), room types with guest names, and the check-in and check-out dates for a la carte bookings or the flight details for other bookings.

To work correctly, you need:

* Contract type set to **Allotment** or **Request** on the hotel.
* **Reservation Dept Email** filled in on the hotel.
* An active **Confirmation Hotel** template in the [Dynamic Email/SMS Center](dynamic-e-mail-sms-center/).
* The **Hotel and Transfer Confirmation** setting selected for the company.

**46. Confirmation Transfer**

Sent to the transfer supplier when a user clicks **Send hotel Confirm.** on a booking, not automatically, and only once per booking. The email has a link for the supplier to approve or reject, the booking number, hotel, customer name, number of adults and children, and the outbound and homebound flight date, time, airport, and flight number.

To work correctly, you need:

* An extra in a category of type **Transfer**, with contract type **Allotment** or **Request**.
* A supplier for the extra, with **Reservation Depth Email** filled in on the supplier.
* An active **Confirmation Transfer** template in the [Dynamic Email/SMS Center](dynamic-e-mail-sms-center/).
* The **Hotel and Transfer Confirmation** setting selected for the company.

</details>

<details>

<summary>47–65: Reporting, gift cards, deprecated templates, and flight change variants</summary>

**47. Seats vs Beds Reporting**

Sent based on a communication scheduler. A report is attached.

**48. Giftcard Email**

Sent automatically after the gift card is paid.

**49. Time share fee created notification**

Sent to a time share owner when an unpaid service fee is created.

**50. Select Offer SMS**

Sent manually to inform the customer about a requested offer.

The text can be configured under **Brands → Select Offer**.

**51–52. Time share fee reminder / preminder**

Sent to a time share owner whose service fee is still unpaid, on the service fee date plus the release days: the pre-reminder first, then the reminder.

**53. CarRegistration**

Sent to passengers with a product requiring car registration.

**54. Full Individual Payment Received**

Sent when a passenger completes a full individual payment.

**55. Deposit received per passenger**

Sent when a deposit is paid through individual payment.

**56. Payment ReReminder**

Sent as a second reminder when a payment is still unpaid after the **Payment reminder** was sent. It is sent the number of days before or after the payment due date that you set in **When to Send**.

Typical conditions:

* The **Payment reminder** has been sent for that payment: deposit, second payment, or final payment.
* The email has not been sent before for that payment.
* Outstanding balance is above the **Payment reminder tolerance** in System Setup.
* Booking status is **OK**.
* Not a last-minute booking.
* Departure date is not in the past.
* The customer has an email address.
* The **Full payment received** email has not been sent.

**57–64. Flight change templates**

Different flight change templates can be used based on the type of change:

* Default
* Flight number
* Large earlier / large later
* Small earlier / small later
* Tiny earlier / tiny later

These are sent when a flight changes. An e-ticket can be attached.

**65. Flight Changes SMS**

Sent as the last reminder of a flight change, as an SMS to the phone number of the booking. If the booking has no phone number or the brand has no template of this type, Tourpaq sends no SMS. For the flight change steps, see [Flight Change - Email Template](../flight-change/flight-change-email-template.md).

</details>

### Email templates with ticket attachment

Common examples:

* Thank you for booking
* Reservation canceled
* Insurance information still missing
* Full payment received
* Booking updated
* Flight Changes Email

### Related pages

* [Email Center](e-mail-center.md)
* [Dynamic Email/SMS Center](dynamic-e-mail-sms-center/)
* [Ticket Attachments](tickets-attachments/)
