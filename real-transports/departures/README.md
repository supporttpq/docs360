# Departures

### Overview

**Departures** (under _Real Transports_) shows every planned departure for a specific real transport.

Each row is one departure. It includes the date, times, airline, flight number, seats, prices, and status.

You can edit one row at a time. You can also update many rows at once.

### Purpose

Use this page to keep departures correct and up to date.

This helps your bookings match what the supplier will actually operate.

### Before you start

Make sure these are in place:

* You have confirmed times, seats, and prices with the supplier.

### View departures

1. Open **Transports → Real Transports → Departures**.
2. Review the list for the selected real transport.
3. Turn on **Show Older** if you also need past departures.

### Page layout

<figure><img src="../../.gitbook/assets/image (17)" alt=""><figcaption></figcaption></figure>

#### Filters and tools

Use these filters at the top of the page:

* **Date / End** – Choose the date range to display.
* **Week Days** – Filter by day of the week (you can pick more than one).
* **Flight No** – Search by flight number.
* **Show Older** – Include departures from the past.
* **Clear** – Reset all filters.
* **Run** – Apply the filters.

#### Buttons and actions

* **Create** – Opens a new line to create a departure manually.
* **Send Flight Change** – Sends updated flight details to connected systems. It also saves your edits.

{% hint style="info" %}
When a flight change is submitted, a **notification email** is sent to the guest.

* The email contains a **confirmation link** for the guest to acknowledge the change.

If the guest **does not confirm receipt**, the system will folow the settings made in system setup regarding Flight Change Schedules:

* **First resend**
* **Second resend**
* Then, **send an SMS reminder** asking the guest to check their email and confirm the change.

Example: if there is a departure in 20 days, and there is a flight change, in the system setup you can set when to resend the flight change email:

* First resend - 10 days before departure,
* Second resend - 5 days before departure and
* SMS sending - 1 day before departure.

Within the system, it is easy to identify guests who **have not yet confirmed** receipt.

If no confirmation is received after multiple attempts, the flight change is **forwarded to a service email**, allowing the team to take further action (such as calling the passenger).
{% endhint %}

* **Queue Flight Change** – Saves your edits and puts the change in a queue for later processing.

See [Flight Change](../../flight-change/)

### Select rows (row selector)

Located on the left of the table.

* You can select **one**, **many**, or **all** departures.
* The header shows **“N of M selected”**.
* **Select All** selects all rows in the current result set.

Row selection is required for:

* Updating many rows at once
* Running the **Change Value** tool
* Sending or queueing flight changes

### Change Value tool (update many rows)

Use **Change Value** when you need the same change on several departures.

#### Available options

* **Column**: Choose which column to update
* **Operation**: Add, subtract, or replace
* **Value**: Numerical or text, depending on the field
* Press **Run** to apply the change to all selected rows

#### Examples

* Add +10 to PR Seat
* Replace Airline with “Airseven”
* Subtract 5 minutes from Departure Time

Some columns do not support Change Value. Those fields must be edited per row.

### Table columns

These are the most common columns on this page.

| Column                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Departure**          | The planned departure date                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Flight Change Type** | <p>Displays the type of flight change for the given date based on what changed at the respective departure.<br>Flight change types are configured in System Setup -> Flight Change Queue. (See <a href="../../flight-change/">Flight Change</a>)</p>                                                                                                                                                                                                                                                                                                                                      |
| **Day**                | Weekday of the departure                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Departure Time**     | Planned time of departure                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Arrival Time**       | Planned time of arrival                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Airline**            | Airline operating the flight                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Stop Sale**          | If checked, then the departure is no longer available for sale. Existing bookings on the departure are not affected.                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Days**               | If the arrival passed midnight, specify the number of days added                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Offset**             | Is used to adjust hotel check-in or hotel check-out. For an outbound, the offset determines the hotel check-in, and for a homebound, the check-out is adjusted. A positive value adjusts the check-in/out later, and a negative value adjusts the check-in/out earlier.                                                                                                                                                                                                                                                                                                                   |
| **Flight No**          | Flight number (editable)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Class**              | Flight class                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Transport Supplier** | Supplier configuration                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Seats**              | Total seats on the departure. Allotment seats = Seats − (Guaranteed + Pro Rate).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Allotment (seats)**  | Seats available as allotment seats                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Guaranteed (seats)** | Seats you have guaranteed with the supplier                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Pro Rate (seats)**   | Seats handled as pro rate seats                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Allotment cost**     | Cost per allotment seat                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Guaranteed cost**    | Cost per guaranteed seat                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Pro Rate cost**      | Cost per pro rate seat                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Tax**                | Tax amount per passenger                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Base cost**          | <p>If a base cost is specified, it will be used as the transport cost when calculating the price in the price list. The load factor will not impact the base cost. Note: The transport cost used in a booking is the actual cost of a seat (calculated based on the load factor, etc.).</p><p>If Base Cost is specified:</p><ul><li>It overrides Guaranteed, Allotment, and Pro-rate seat costs in the Price List</li><li>The Load Factor does not affect this value</li></ul><p>If Base Cost is empty:</p><ul><li>The system uses the current transport cost calculation logic</li></ul> |
| **Load Factor (%)**    | Expected percentage of seats that will be filled                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Booked**             | Number of booked passengers                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **PNR**                | Booking reference (PNR), if used for this departure                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Booked Attached**    | On a child transport, the number of seats booked on the parent departure of the same date, including the bookings of all its children. Empty on a transport without a parent. The column is hidden by default. Select it in the column selector, the three-dot icon above the table. See [Parent and child transports](../create-new-real-transport.md#parent-and-child-transports).                                                                                                                                                                                                      |

You can edit most fields directly in the table. Some fields may be locked.

### Sorting

Columns marked as **sortable** can be clicked to reorder departures:

* Ascending
* Descending

Useful for:

* Grouping by airline
* Sorting by date
* Finding high load factor departures

### Create departures

1. Click **Create** to add a new departure.
2.  Fill in the fields below. Fields marked with `*` are required.

    * **Type** – Select **Daily** or **Weekly**.

    <figure><img src="../../.gitbook/assets/image (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1)  (17).png" alt=""><figcaption></figcaption></figure>

    * **Frequency**
      * If **Daily**: set **Every N days**.
      * If **Weekly**: set **Every N weeks**, then select the weekday(s).
    * **Period** – Set the date period you want to create departures for.
    * **Seats and pricing**
      * **Guaranteed seats** `*` – Number of guaranteed seats.
      * **Guaranteed seat cost** `*` – Cost per guaranteed seat.
      * **Allotment seats** – Number of allotment seats.
      * **Allotment seat cost** – Cost per allotment seat.
    * **Flight info**
      * **Airline** – Airline operating the flight.
      * **Flight no** `*` – Flight number.
      * **Transport Supplier** – The supplier responsible for the transport.
      * **Departure / Arrival Time** – Planned take-off and landing times.
      * **Add days** – Add days to the arrival date (for overnight flights).
      * **Class** – Travel class, if used.
      * **Departure time UTC** icon – Shows the UTC times and flight time.
3. Click **Save** to store the departure.

**Child transport:** Create departures only for dates that exist in the parent transport. Tourpaq links each new departure to the parent departure of the same date. See [Parent and child transports](../create-new-real-transport.md#parent-and-child-transports).

## Real Transport Cost Calculation

The Real Transport cost represents the cost allocated to each passenger based on the transport's guaranteed commitment and the number of passengers booked on the corresponding departure.

The cost is calculated separately for the **outbound** and **homebound** flights. The resulting costs are then combined to determine the total transport cost for the passenger's round trip.

### Cost configuration

The Real Transport departure contains the values used as the basis for the cost calculation.

In the **Departures** tab, the relevant cost fields are displayed in the **Cost** section:

<figure><img src="../../.gitbook/assets/21.08.2026_15.28.51_REC.png" alt=""><figcaption></figcaption></figure>

| Field           | Description                                                                                                                      |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **Allotment**   | The number of seats allocated to the departure.                                                                                  |
| **Guaranteed**  | The guaranteed number of seats committed for the departure. This value is used to calculate the guaranteed transport commitment. |
| **Pro Rate**    | The pro-rata cost associated with the departure, when applicable.                                                                |
| **Base Cost**   | The base cost used for the transport cost calculation.                                                                           |
| **Load Factor** | The load factor applied to the transport cost, when configured.                                                                  |
| **Booked**      | The number of passengers booked on the departure.                                                                                |

{% hint style="info" %}
The guaranteed commitment is calculated from the guaranteed seats and the applicable cost per guaranteed seat.
{% endhint %}

### Cost of a child transport

On a child transport, an info icon appears next to **Cost**. Hover over the icon to see where the child cost is used: the sales price in the Price List, when a Profit Margin rule is set, and the **Profit** tab of a booking with a child transport.

The **Real Transport: Use child cost** option in **Setup → System Setup → General Information** decides which cost applies. When it is checked, Tourpaq uses the cost and the Base Cost of the child transport. When it is unchecked, Tourpaq uses the cost and the Base Cost of the parent transport. See [Create New Real Transport](../create-new-real-transport.md).

<figure><img src="../../.gitbook/assets/departures-cost-tooltip.png" alt="The info icon next to Cost in the Departures tab of a child transport, with its tooltip."><figcaption><p>The info icon next to Cost on a child transport.</p></figcaption></figure>

### How the passenger cost is calculated

There are **two methods for calculating the passenger cost**, depending on whether the flight has departed:

1. **Before departure**\
   The passenger cost is calculated based on the expected **Load Factor**. This provides an estimated cost per passenger based on the expected number of seats to be sold. The result is therefore an **approximate cost**, based on projected sales.
2. **After departure**\
   The day after the flight has departed, the passenger cost is recalculated using the **actual number of seats sold**. The total flight cost is divided by the actual number of passengers booked. This represents the **actual passenger cost for the flight** and is no longer based on the expected Load Factor or sales projections. For when this cost is applied to the booking, see **Cost update on bookings after departure**.

***

### Examples

The passenger cost is calculated differently before and after the flight departure.

#### Example 1: Passenger cost before departure

Before departure, the passenger cost is based on the expected **Load Factor**.

Assume:

* Guaranteed seats: **174**
* Cost per guaranteed seat: **1,283.00**
* Total flight cost: **174 × 1,283.00 = 223,242.00**
* Expected Load Factor: **90%**
* Expected passengers: **174 × 90% = 156.6**, approximately **157 passengers**

The estimated passenger cost is:

**223,242.00 ÷ 157 = 1,421.92**

Therefore, before departure, the estimated passenger cost is approximately **1,421.92 per passenger**.

This is an **estimated cost**, because it is based on the expected Load Factor and the number of passengers expected to be sold.

#### Example 2: Passenger cost after departure

After the flight has departed, the calculation uses the **actual number of passengers booked** instead of the expected Load Factor.

Assume:

* Guaranteed seats: **174**
* Cost per guaranteed seat: **1,283.00**
* Total flight cost: **174 × 1,283.00 = 223,242.00**
* Actual passengers booked: **171**

The actual passenger cost is:

**223,242.00 ÷ 171 = 1,305.51**

Therefore, after departure, the actual passenger cost is **1,305.51 per passenger**.

#### Difference between the two calculations

|                            |     Before departure |          After departure |
| -------------------------- | -------------------: | -----------------------: |
| Calculation basis          | Expected Load Factor | Actual passengers booked |
| Expected/actual passengers |                  157 |                      171 |
| Total flight cost          |           223,242.00 |               223,242.00 |
| Passenger cost             |             1,421.92 |                 1,305.51 |
| Cost type                  |            Estimated |                   Actual |

The key difference is that **before departure, the calculation uses projected sales based on the Load Factor, while after departure, it uses the actual number of passengers booked**. Therefore, the post-departure calculation represents the actual cost per passenger for the flight.

***

### When is the cost updated on the booking?

The transport cost on the booking is based on the cost calculated for the relevant Real Transport departures and is updated when the cost is changed.

When the cost of a **Departure** is modified, the updated cost is not applied to the related bookings immediately.

A background service runs at a configurable interval, **30 minutes by default**, and recalculates:

* all **Pricelists** linked to the affected **Real Transport**
* all **Bookings** that use that **Real Transport**

The **30-minute interval is configurable per company**.

The total time required to complete the recalculation depends on the number of records that need to be processed. A large number of affected **Pricelists and Bookings** can increase the time required for the service to complete the update.

Therefore, the cost update on a booking may not be immediate. The booking is updated when the background recalculation service processes the affected records.

### Cost update on bookings after departure

For bookings that use a **Real Transport**, Tourpaq can update the transport cost on the booking automatically after departure. The cost is calculated separately for the outbound and homebound legs.

The day after the outbound departure date, Tourpaq updates the booking with the actual cost of the outbound leg and the estimated cost (based on the expected Load Factor) of the homebound leg. Whether the booking is updated again after the homebound flight depends on the **Update cost on bookings after the homebound flight** setting.

#### Update cost on bookings after the homebound flight

The setting is found under **Super Administration → Company → Features**. It is unchecked by default and is only relevant for transports that use Real Transports.

<figure><img src="../../.gitbook/assets/28.09.2026_14.42.57_REC.png" alt=""><figcaption></figcaption></figure>

The tooltip on the setting reads:

_If checked, the booking will have the transport cost based on the load factor on the homebound flight._\
_&#x54;his option is only relevant when Real Transports are used._

| Setting                 | Day after the outbound departure                                                                                                                           | Day after the homebound departure                                                                                                                                     |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Unchecked** (default) | The booking is updated with the **actual cost** for the outbound leg and the **estimated cost** (based on the expected Load Factor) for the homebound leg. | No update. The homebound leg keeps the estimated cost (based on the expected Load Factor). No recalculation is done based on the actual load of the homebound flight. |
| **Checked**             | The booking is updated with the **actual cost** for the outbound leg and the **estimated cost** (based on the expected Load Factor) for the homebound leg. | The homebound leg is updated to the **actual cost**, based on the actual load of the homebound flight.                                                                |

Regardless of the setting, the day after the outbound departure the booking is updated with the actual cost for the outbound leg and the estimated cost (based on the expected Load Factor) for the homebound leg.

If the setting is unchecked, the homebound leg is not recalculated after departure. The homebound cost on the booking stays based on the expected Load Factor, also after the homebound flight. If the setting is checked, the homebound leg is updated to the actual cost one day after the homebound departure.

#### Example: cost update after departure

A booking travels out on 23 July and home on 30 July.

| Date                              | Setting unchecked                                 | Setting checked                                             |
| --------------------------------- | ------------------------------------------------- | ----------------------------------------------------------- |
| **24 July** (day after outbound)  | Outbound: actual cost. Homebound: estimated cost. | Outbound: actual cost. Homebound: estimated cost.           |
| **31 July** (day after homebound) | No update. Homebound stays at the estimated cost. | Homebound: updated to the actual cost. Outbound: unchanged. |
