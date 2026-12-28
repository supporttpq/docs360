---
description: Tells the customer about changed flight times, and asks them to confirm.
---

# Flight Changes Email

| Key facts        |                                                                                |
| ---------------- | ------------------------------------------------------------------------------ |
| Sent to          | The customer, with CC to the booking's CC addresses                            |
| How often        | Once for each flight change, plus the reminders in your flight change schedule |
| Wait             | None. Delay Minutes has no effect                                              |
| Attached         | Ticket                                                                         |
| If sending fails | Tried again at every check, until the trip is over                             |
| Template used    | The brand of the booking                                                       |
| Needs            | Scheduled Flight Change, for reminders and templates by size of the change     |

## When it's sent

Tourpaq sends the email when all of these are true:

* A flight of the booking was changed after the booking was made.
* The booking has the status **OK**.
* The departure or the return is still to come.
* The email wasn't sent for this change.

## When you activate the template

{% hint style="warning" %}
**All flight changes that weren't sent are waiting**

Every booking with a flight change that the customer wasn't told about gets the email at the next check, until the trip is over. There's no limit on how old the change is.
{% endhint %}

**Example:** A flight in August was changed in March, while the template was off. You activate the template on 10 June. The passengers get the email that day.

## Which template Tourpaq uses

With **Scheduled Flight Change**, you can write a separate text for each kind of change:

| Template                                  | Used when                                               |
| ----------------------------------------- | ------------------------------------------------------- |
| Flight Changes Tiny Earlier, Tiny Later   | The change is within the **Tiny** limit                 |
| Flight Changes Small Earlier, Small Later | The change is above Tiny and within the **Small** limit |
| Flight Changes Large Earlier, Large Later | The change is above the Small limit                     |
| Flight Changes Flight Number              | The flight number changes                               |
| Flight Changes SMS                        | For the SMS reminder, if the booking has a phone number |

If the matching template is missing or inactive, Tourpaq uses **Flight Changes Email**. Keep that one active. You set the limits in **System Setup › Flight Change Queue › Flight Change Configuration**.

## Variables

| Group       | Variables                                                                                                                                                  |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Booking     | `[BookingNumber]` `[CustomerFirstName]` `[CustomerLastName]` `[Email]` `[SalesPerson]` `[CurrentDate]`                                                     |
| Trip        | `[PriceListTrAllDate]`                                                                                                                                     |
| Flight out  | `[OutboundAirline]` `[OutboundFlightNumber]` `[OutboundDateOfDeparture]` `[OutboundDepartureTime]` `[OutboundDateOfArrival]` `[OutboundArrivalTime]`       |
| Flight home | `[HomeboundAirline]` `[HomeboundFlightNumber]` `[HomeboundDateOfDeparture]` `[HomeboundDepartureTime]` `[HomeboundDateOfArrival]` `[HomeboundArrivalTime]` |
| Links       | `[Hash-key-link]` `[Hash-key-link-options]` `[Hash-key-link-vouchers]` `[ConfirmationLink]`                                                                |

For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[ConfirmationLink]` with a text such as "Confirm the change". A click confirms the email and the flight change, and the reminders stop. `[Hash-key-link]` does the same and opens the booking.

## Example

| You write                                                                                                                                                                                                                                                                                                                                                                                                                          | The customer gets                                                                                                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Changed flight times for booking</strong> <code>[BookingNumber]</code><br><br>Dear <code>[CustomerFirstName]</code>,<br><br>Your flight out leaves on <code>[OutboundDateOfDeparture]</code> at <code>[OutboundDepartureTime]</code>, with flight number <code>[OutboundFlightNumber]</code>. An updated ticket is attached.<br><br><strong>Confirm the change</strong><br>links to <code>[ConfirmationLink]</code></p> | <p><strong>Changed flight times for booking 48213</strong><br><br>Dear Anna,<br><br>Your flight out leaves on 14-06-2027 at 07:25, with flight number TQ 1234. An updated ticket is attached.<br><br><strong>Confirm the change</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
