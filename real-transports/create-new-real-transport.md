# Create New Real Transport

## Overview

The **New Real Transport** feature is used to create and manage transport entities that represent actual transportation services operated by suppliers.

This configuration allows administrators to define transport routes, assign suppliers, configure automatic seat allocation, and control how the transport is displayed and reported throughout the platform.

<figure><img src="../.gitbook/assets/rt new.png" alt=""><figcaption></figcaption></figure>

The Real Transport can then be used by a Transport to define the flights used in one or both legs.

<figure><img src="../.gitbook/assets/20.08.2026_13.19.20_REC.png" alt=""><figcaption></figcaption></figure>

***

## Purpose

The Real Transport configuration enables you to:

* Create operational transport services.
* Define departure and arrival locations.
* Connect transports to suppliers and reporting structures.
* Configure automatic passenger seating.
* Control transport visibility in filters and lists.
* Support homebound transport selection.
* Provide additional customer information fields visible during booking and reporting.

***

## Prerequisites

Before creating a Real Transport, ensure that:

* Departure and Arrival locations already exist in the system.
* Transport suppliers have been configured.
* Required reporting types are available.
* Airlines

***

## How to Configure a Real Transport

Navigate to:

**Transport → Real Transport → Create**

The configuration screen contains two sections:

1. **General**
2. **Automatic Seating**

***

## General Section

**Code** \* - Defines the unique identifier for the transport.

***

**Departure** \* - Specifies the transport departure airport.

* Select an existing departure airport from the dropdown list. (**Example: Stockholm)**

***

**Arrival** \* - Specifies the transport destination airport.

* Select an existing arrival airport. (**Example: Barcelona)**

***

I**nfo Customer 1 / 2 / 3 -** These fields allow administrators to store additional information that can be displayed to customers during booking and is shown on the ticket.

Typical uses include:

* Check-in instructions
* Meeting point information
* Terminal details
* Supplier notes

**Examples**

| Field           | Example Value                            |
| --------------- | ---------------------------------------- |
| Info Customer 1 | Check-in opens 2 hours before departure. |
| Info Customer 2 | Meet guide at Terminal 3.                |
| Info Customer 3 | Bring valid passport.                    |

<figure><img src="../.gitbook/assets/05.08.2026_16.23.01_REC.png" alt=""><figcaption></figcaption></figure>

***

**Airline -** Associates the transport with a specific airline.

* Select an airline from the dropdown list.
* It is the default option and can be configured in the [**Departure**](departures/) tab (**Example:** Scandinavian Airlines (SAS))

***

**Tour Operator -** Specifies the responsible tour operator for the transport.

Enter the operator name if the transport belongs to a specific operator.(**Example: RWB Tours**)

***

**Reporting Type** \* - Select from the dropdown the reporting used for this transport

Select the appropriate reporting type from the dropdown list.

Examples may include:

* Passenger name List
* Pick up list (Bus)
* Train
* Paxport
* etc

***

**Parent -** Links this real transport, the child, to another real transport, the parent. You can select the parent only when you create the real transport. In an existing real transport, the field is read-only. See [Parent and child transports](create-new-real-transport.md#parent-and-child-transports).

***

**Transport Supplier -** Defines the supplier responsible for operating the transport (**Example: saxaxa)**

***

**Hide as Filter on Lists -** Hide the real transport in the lists throught the system

* Enabled - The transport will **not** appear as a selectable filter.
* Disabled - The transport can be selected in filters throughout the system.

***

**Use for Homebound -** Check this when is it used for return home

* Enabled - The transport becomes available for homebound assignments.

***

## Parent and child transports

Use a parent and a child when passengers from different departure points fly on the same main flight and share its seats.

* The **parent** is the real transport of the main flight, for example Copenhagen to Phuket (CPHHKT).
* A **child** is the real transport of another departure point that uses the main flight, for example Aalborg to Phuket (AALHKT), where the passenger changes flights in Copenhagen.

One parent can have several children, such as Aalborg, Aarhus, and Billund. A real transport has one parent at most.

A child can be only another departure point on the main flight. It can also include an extra feeder flight with its own cost. The **Real Transport: Use child cost** option decides whose cost Tourpaq uses. See [Cost](create-new-real-transport.md#cost).

### How the child and the parent work together

|                 | Parent                                                     | Child                                                                                                                                                                                           |
| --------------- | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Departures**  | Its own departures, with its own times and flight number.  | Its own departures, with its own times and flight number. You can create a child departure only on a date that exists in the parent. Tourpaq links it to the parent departure of the same date. |
| **Seats**       | The seats of the main flight.                              | Its own seats on each departure. A passenger also takes a seat of the parent departure.                                                                                                         |
| **Booked**      | The bookings of the parent and of all its children.        | Only the bookings made on the child.                                                                                                                                                            |
| **Seat layout** | The layout of the main flight.                             | Can use the same layout as the parent. See [Seat layout](create-new-real-transport.md#seat-layout).                                                                                             |
| **Cost**        | Used when **Real Transport: Use child cost** is unchecked. | Used when **Real Transport: Use child cost** is checked.                                                                                                                                        |

### Set up a parent and a child

1. Create the parent real transport and its departures.
2. Create the child real transport and select the parent in **Parent**. After you save, the field is read-only.
3. On the **Departures** tab of the child, create the departures. Use only dates that exist in the parent. Otherwise, Tourpaq shows the message “Some of the selected departures do not exist in the parent transport and cannot be added!”
4. To share the seat layout, select the layout of the parent for the child. See [Seat layout](create-new-real-transport.md#seat-layout).
5. If you use the child cost, enter the cost on each child departure. See [Cost](create-new-real-transport.md#cost).

### How a booking uses the seats of the parent

When you book a child transport, Tourpaq takes the seats from two departures for each leg of the trip:

* the child departure of that date, and
* the parent departure of the same date.

The outbound leg and the homebound leg are different real transports, so they have different parents. The outbound child uses the outbound parent, and the homebound child uses the homebound parent.

Tourpaq accepts the booking only if both departures have enough free seats. If the parent departure has too few free seats, Tourpaq refuses the booking and shows the message “There are no available seats for outbound in the parent transport!” (or “homebound” for the return leg). The parent limits the sales of all its children: when a parent departure is sold out, you can't book any of its children on that date, even if a child still has free seats.

On the **Departures** tab of a child, the **Booked attached** column shows the booked seats of the parent departure. The column is hidden by default. Select it in the column selector, the three-dot icon above the table.

**Example:** On 23-12-2026, the parent CPHHKT has 15 seats and 13 booked. The child AALHKT has 20 seats and 2 booked. Those 2 bookings are part of the 13 on the parent, which is the number in **Booked attached** on the child. Two seats are left on the parent, so Tourpaq refuses a booking for three passengers on any child of this parent. On 30-12-2026, the parent has 10 seats and 10 booked, so you can't book any of its children on that date, although the child AALHKT shows 20 seats and no bookings.

<figure><img src="../.gitbook/assets/child-departures-booked-attached.png" alt="The Departures tab of the child AALHKT with the columns Seats, Guaranteed, Booked, and Booked attached."><figcaption><p>The child AALHKT: Booked shows its own bookings, and Booked attached shows the booked seats of the parent.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/parent-departures-booked.png" alt="The Departures tab of the parent CPHHKT with 15 seats and 13 booked on 23-12-2026."><figcaption><p>The parent CPHHKT: Booked includes the bookings of its children.</p></figcaption></figure>

See: [Allotments](https://manual.tourpaq.com/transport/transport/allotments)

Also, for **child transports**, **Fix quota generation depends on the parents**—your child quota date range must fall within the parents’ date ranges.

See: [Transport creation](https://manual.tourpaq.com/transport/transport/transport-creation)

### Seat layout

If you use **shared layouts** (parent/child):

* Select the **same layout as the parent** in the child’s **Layout tab**
* Seats/occupancy stays synchronized both ways (child booking shows occupied on parent and vice-versa)

See: [Transport Layouts](https://manual.tourpaq.com/transport-layouts)

For a specific **Real Transport departure**, assign the seating layout in the Real Transport **Layout tab** (per departure date).

See: [Layout](https://manual.tourpaq.com/real-transports/layout)

### Cost

* Seat **cost price per seat** is derived from **transport allotments** (guaranteed seats, pro rates, free/booked intervals) and **tax**, per the algorithm in the Transport Dashboard.

See: [Transport Dashboard](https://manual.tourpaq.com/transport-dashboard)

If you set **Base Cost** on a **Real Transport** departure:

* it overrides **calculated seat cost in the Price List only**
* it **does not** change booking operational cost

**Child transport cost:** A child transport can have its own cost, for example when it includes an extra feeder flight. The **Real Transport: Use child cost** option in **Setup → System Setup → General Information** decides which cost Tourpaq uses:

* **Checked** – Tourpaq reads the cost and the Base Cost from the child transport. This cost applies to the sales price in the Price List and to the transport cost in the **Profit** tab of the booking.
* **Unchecked** – Tourpaq reads the cost and the Base Cost from the parent transport. The cost of the child transport is not used, even if the two flights have different costs.

The table shows what the option changes for a child transport:

|                                                     | **Checked**                           | **Unchecked**                          |
| --------------------------------------------------- | ------------------------------------- | -------------------------------------- |
| **Transport cost in the Profit tab of the booking** | The cost of the child transport.      | The cost of the parent transport.      |
| **Sales price in the Price List**                   | The cost of the child transport.      | The cost of the parent transport.      |
| **Base Cost in the Price List**                     | The Base Cost of the child transport. | The Base Cost of the parent transport. |
| **Seats, booked seats, and load factor**            | Always from the parent transport.     | Always from the parent transport.      |

<figure><img src="../.gitbook/assets/system-setup-use-child-cost.png" alt="The Real Transport: Use child cost option, checked, in System Setup, with its tooltip."><figcaption><p>The Real Transport: Use child cost option, checked, in System Setup.</p></figcaption></figure>

The next example and the two screenshots after it show a child transport with the option checked.

**Example:** A passenger flies from Aalborg to Phuket through Copenhagen. On the outbound departure, the child transport AALHKT has a guaranteed seat cost of 4,900 and a tax of 1,459. Its parent CPHHKT has a guaranteed seat cost of 4,750 and a tax of 1,393. On the way back, the child costs 4,900 plus a tax of 1,458, and the parent costs 4,750 plus a tax of 1,392. For two passengers, the transport cost in the **Profit** tab of the booking is 25,434 with **Real Transport: Use child cost** checked, and 24,570 with the option unchecked.

<figure><img src="../.gitbook/assets/booking-profit-child-transport-cost.png" alt="The Profit tab of a booking with a child transport and the option checked, with a transport cost of 25,434 DKK."><figcaption><p>The transport cost in the Profit tab of a booking with a child transport, with the option checked.</p></figcaption></figure>

**In the Price List**, hover over a value in the **PD1** column (**PD2** to **PD4** for the other intervals) to see the costs behind the profit forecast. **Transport** shows the Base Cost of the transport, followed by the calculated transport cost in parentheses. If no Base Cost is set, it shows only the calculated cost. With **Real Transport: Use child cost** checked, both values come from the child transport. With the option unchecked, they come from the parent transport. In the example, the Base Cost is 13,400 (6,700 for each leg) and the calculated cost is 12,717, the same cost per passenger that the **Profit** tab uses.

<figure><img src="../.gitbook/assets/price-list-pd1-tooltip.png" alt="The Price List with the option checked and the tooltip of a PD1 value, showing Transport 13400.00 (12717.00) and the other costs."><figcaption><p>The tooltip of a PD1 value in the Price List, with the option checked: the Base Cost of the child transport and, in parentheses, its calculated cost.</p></figcaption></figure>

{% hint style="warning" %}
Enter the cost on the departures of the child transport. Tourpaq doesn't use the parent cost as a fallback, so a child departure without a cost has a transport cost of 0.
{% endhint %}

When you check or uncheck the option, Tourpaq marks all future departures of child transports for recalculation. The price service then recalculates their cost in the background and updates the price lists and the bookings. See [When is the cost updated on the booking?](departures/#when-is-the-cost-updated-on-the-booking)

***

## Automatic Seating Section

The **Automatic Seating** functionality automatically distributes passengers into available seats.

This feature reduces manual seat assignment and ensures that unseated passengers are allocated before departure.

***

**Use Automatic Seating -** Activates automatic seat distribution.

When enabled, the system automatically assigns seats to passengers who do not already have seats.

When disabled, seat assignment must be performed manually.

***

**Hour Before Departure -** How many hours before departure the system will automatically place the passengers into the airplane

Enter the number of hours before departure when the system should execute seat allocation.

**Example**

| Value | Result                                                      |
| ----- | ----------------------------------------------------------- |
| `24`  | Seats are automatically assigned 24 hours before departure. |
| `12`  | Seats are assigned 12 hours before departure.               |

***

**Email Address(es)** - Enter one or more email addresses (separated by commas). After automatic seating is completed, a report is sent to the listed recipients, based on the chosen reporting type.

**Example:** operations@company.com, transport@company.com

When **Automatic Seating** finishes, the system sends **one “seating report” by email** to the recipients you configured under **Transport → (Automatic Seating) → Email address(es)** — and the exact report format is **based on the transport’s chosen reporting type** ([Automatic Seating](https://manual.tourpaq.com/transport/transport/automatic-seating)).

Common reporting types you can get via this email-based passenger reporting include:

* **Passenger name list (Air)** — generates a **PDF** sent via email to the airline ([Communication](https://manual.tourpaq.com/transport/transport/communication))
* **Passenger list with addresses**
* **Inflight**
* **Bus Feed**
* **Gate Gourmet**
* **Infection Detection**
* **AirSeven Full**

These reporting “list types” are described as **alternative reporting types** for passenger list sending via transport reporting ([Transport Reporting](https://manual.tourpaq.com/transport/transport/transport-reporting)).

***

## Example Configuration

| Field                 | Example                |
| --------------------- | ---------------------- |
| Code                  | STOBCN                 |
| Departure             | Stockholm              |
| Arrival               | Barcelona              |
| Airline               | SAS                    |
| Tour Operator         | RWB Tours              |
| Reporting Type        | PNL                    |
| Transport Supplier    | saxaxa                 |
| Use Automatic Seating | Enabled                |
| Hour Before Departure | 24                     |
| Email Address         | operations@company.com |

#### Result

* The flight is available in bookings.
* Passengers can be assigned to the transport.
* Unseated passengers automatically receive seats 24 hours before departure.
* The transport is included in manifests and supplier reports.
* Operational staff receive seating notifications by email.
