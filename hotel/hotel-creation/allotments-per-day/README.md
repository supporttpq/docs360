# Allotments per day

### Overview

Use **Allotments per day** to set room availability per date and room type.

It shows what is allocated, booked, and still free.

This is the daily “inventory control” screen for hotels.

### Purpose

Use it to:

* Allocate a daily number of rooms for each room type.
* Define secured and guaranteed allotments with the hotel.
* Track how many rooms are already booked and how many remain free.
* Adjust daily availability to match contracts, demand, or sales limits.
* Avoid overselling by keeping availability accurate.

{% hint style="info" %}
Daily values typically come from your generated allotment periods. Set those on [Hotel allotments](../hotel-allotments/).
{% endhint %}

<figure><img src="../../../.gitbook/assets/allotment-per-day-table.png" alt="Allotment per Day for 1 to 30 April 2027 with the columns No., Allotment, Secured, Guaranteed, Book, Free, the release columns Days, R, AR, and SR, then PAX1, PAX2, PAX3, PAX4+, and Min."><figcaption><p>Allotment per Day with the release columns and the PAX columns.</p></figcaption></figure>

### Fields

<table><thead><tr><th width="224">Field</th><th>Description</th></tr></thead><tbody><tr><td><strong>Room Type</strong></td><td>The room type / category. Example formats: <code>2/2 + 2B</code>, <code>1/2-mel10</code>.</td></tr><tr><td><strong>Date</strong></td><td>The calendar date for which allotment is being defined.</td></tr><tr><td><strong>Day</strong></td><td>The day of week.</td></tr><tr><td><strong>No.</strong></td><td>The number of available rooms (free and booked). Calculated as <code>Allotment + Secured + Guaranteed</code>. Not editable.</td></tr><tr><td><strong>Allotment</strong></td><td>The number of allotment rooms. Editable. Subject to Stop Sales, Release, and Close Out.</td></tr><tr><td><strong>Secured</strong></td><td>The number of secured rooms. Subject to Release and Close Out.</td></tr><tr><td><strong>Guaranteed</strong></td><td>The number of guaranteed rooms.</td></tr><tr><td><strong>Book</strong></td><td>Rooms already booked for that date.</td></tr><tr><td><strong>Free</strong></td><td><p>Rooms still available on that date:</p><ul><li>During a stop sale, only secured and guaranteed rooms can be sold. <strong>Free</strong> is <strong>Secured</strong> or <strong>Guaranteed</strong> (whichever the date has) minus <strong>Book</strong>. <strong>Book</strong> counts all rooms booked on that date, also rooms booked before the stop sale. <strong>Free</strong> is never below 0. See the example after this table.</li><li>Otherwise: <code>No. - Book</code>.</li></ul><p>If the room type has parent rooms, <strong>Free</strong> is the lowest of this value and each parent room's value on the same date, calculated the same way. If a parent room has more than one allotment row on that date, its lowest value counts.</p><p>In the price list, <strong>FHA</strong> is the lowest <strong>Free</strong> over all nights of the stay. If one night has no allotment, <strong>FHA</strong> is 0.</p></td></tr><tr><td><strong>Days</strong></td><td>The number of days before arrival, the release is executed (only daily releases).<br>The cell is empty if no release rules are defined.<br>The cell is editable, allowing the release days to be edited.</td></tr><tr><td><strong>R</strong></td><td><p>If the release is executed, the box is checked, and the release can be undone by removing the checkmark.</p><p>When a release is undone, edit DAYS with the new deadline and update AR and SR to make rooms available.</p></td></tr><tr><td><strong>AR</strong></td><td><p>The number of allotment rooms released.</p><p>Edit AR when a release is undone to adjust the number of rooms moved back.</p></td></tr><tr><td><strong>SR</strong></td><td>The number of secured rooms released.<br>Edit SR when a release is undone to adjust the number of rooms moved back.</td></tr><tr><td><strong>PAX1 – PAX4+</strong></td><td>Maximum number of rooms by number of passengers: <strong>PAX1</strong> for one passenger, <strong>PAX2</strong> for two, <strong>PAX3</strong> for three, and <strong>PAX4+</strong> for four or more. Empty means no limit. Shown only if the company has <strong>Room Occupancy</strong> enabled. The hotel contract import fills these columns. See <a href="../../../hotel-contracts/periods-hotel-contract-configuration.md#pax-limits">PAX limits</a>.<br>The tooltip of the <strong>PAX4+</strong> title reads: “The maximum number of rooms with a maximum of 4 or more pax”.</td></tr><tr><td><strong>Min</strong></td><td>Minimum stay in nights.</td></tr><tr><td><strong>Stay length</strong></td><td>Rooms allocated per charter transport, based on selected stay days.</td></tr></tbody></table>

{% hint style="warning" %}
**PAX1, PAX2, PAX3, PAX4+** – When you hover over these cells, a tooltip appears showing the number of booked rooms for each corresponding PAX category (PAX1, PAX2, PAX3, PAX4+).
{% endhint %}

<figure><img src="../../../.gitbook/assets/allotment-per-day-pax4-plus.png" alt="Allotment per Day with the columns PAX1, PAX2, PAX3, and PAX4+. The tooltip of PAX4+ reads: The maximum number of rooms with a maximum of 4 or more pax."><figcaption><p>The PAX columns of Allotment per Day. Hover over a column title to see its tooltip.</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/allotment-per-day-booked-tooltip.png" alt="Allotment per Day with a tooltip over a PAX1 cell that reads Booked rooms: 0."><figcaption><p>Hover over a PAX cell to see the booked rooms for that number of passengers.</p></figcaption></figure>

{% hint style="info" %}
If a **Stop Sale** is active for a date, you will see a yellow warning icon next to the **Allotment** value. The stop sale does not change **Allotment** or **No.**; it only stops the allotment rooms from being sold. Stop sales are configured in [Stop Sales](../../../stop-sales.md).
{% endhint %}

**Example:** **Free** on a date with a stop sale:

| Allotment | Secured | Guaranteed | Book | Free                 |
| --------- | ------- | ---------- | ---- | -------------------- |
| 5         | 2       | 0          | 0    | 2                    |
| 5         | 2       | 0          | 1    | 1                    |
| 5         | 2       | 0          | 3    | 0 (2 - 3 is below 0) |
| 5         | 0       | 3          | 1    | 2                    |

Without a stop sale, **Free** in the first row is 7 (`No. - Book` = 7 - 0).

<figure><img src="../../../.gitbook/assets/image (581).png" alt=""><figcaption></figcaption></figure>

### Search with allotment control

<figure><img src="../../../.gitbook/assets/image (582).png" alt=""><figcaption></figcaption></figure>

Use this search when you need availability split by transport departures.

#### Functionality

When searching with **Allotment Control**:

* The search is based on **departure date**.
* Results display per transport, with columns for:
  * **RESV (Reserved allotment)** – Rooms reserved for that transport.
  * **BOOK** – What is already booked on that transport.

The columns together provide a quick overview of remaining availability.

{% hint style="info" %}
If **RESV** is empty, no extra transport limit applies. Use `0` to block sales for that transport.
{% endhint %}

#### Stay length

Stay length columns reserve rooms for specific trip durations.

When you reserve rooms for a stay length, Tourpaq also reserves multiples of it. Example: reserving 7 days impacts 14 days too.

For the full workflow, see [Reserve rooms for stay lengths](reserve-rooms-for-stay-lengths.md).

{% hint style="warning" %}
**STAY LENGTH (7)** – Hover a cell to see reserved, booked, available, and free rooms.
{% endhint %}

<figure><img src="../../../.gitbook/assets/allotment-per-day-stay-length-tooltip.png" alt="Tooltip over a Stay Length cell of Allotment per Day with the lines Reserved rooms, Booked rooms, Available rooms, Free rooms (FHA), and Free rooms for all."><figcaption><p>The tooltip of a Stay Length cell.</p></figcaption></figure>

The tooltip for each cell displays detailed reservation data to make it easier to interpret the information behind the cell values.

| **Value**              | **Explanation**                                                                                                                                                                                                                     |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Reserved**           | The number of rooms reserved for the current stay length. This is the same number shown in the cell, displayed in the tooltip for easier visibility.                                                                                |
| **Booked**             | The number of rooms booked with a stay length equal to the current stay length, or a multiple of it.                                                                                                                                |
| **Available**          | The number of rooms still available from the total reserved rooms.                                                                                                                                                                  |
| **Free rooms (FHA)**   | The number of free rooms for the current stay length, including the rooms reserved for it. The price list shows it as **FHA**.                                                                                                      |
| **Free rooms for all** | The number of rooms that are not reserved for any stay length and are free to book. It is **Free rooms (FHA)** minus **Available**, and never below 0. It shows if it is possible to reserve additional rooms for this stay length. |

#### Room control status

Each transport displays a **control status value** that determines how many rooms can be sold:

* **-1** → No room limit (unlimited sales possible).
* **0** → No rooms can be sold on this transport.
* **1+** → The exact maximum number of rooms that can be sold for the specified transport and interval.

#### Usage notes

* This feature is critical for **capacity planning** and ensuring correct allocation of hotel rooms per flight.
* The status values should be monitored regularly, especially during peak booking periods, to avoid overselling.
* Adjustments to allotments must be coordinated with both transport and hotel availability.
* The MAX setting is applied per room type, allowing you to control availability individually for each room. If you want to restrict availability for a shared room type (e.g., a single room), you must also define a MAX value for that room. Otherwise, it may remain bookable as long as availability exists in the higher-level room category (shared room).

### Search with Stay Lenghts

<figure><img src="../../../.gitbook/assets/allotment-per-day-stay-length.png" alt="Allotment per Day after Search With Stay Length. The Stay Length column 7 is at the right of the table, after the PAX1, PAX2, PAX3, PAX4+, and Min columns."><figcaption><p>The result of Search With Stay Length: one column for each stay length.</p></figcaption></figure>

The **Search with Stay Length** option is used to filter hotel allotment data based on the selected stay duration.

When **Search with Stay Length** is used:

* The search **does not include Transport allotments**
* Only **hotel-related allotments and controls** are shown
* Results reflect availability based on the defined stay length rules

This helps users focus strictly on hotel availability without mixing transport data into the results.

### How to update daily allotments

{% stepper %}
{% step %}
**Open the screen**

Go to **Hotel → Allotment per Day**.
{% endstep %}

{% step %}
**Search the dates you need**

Select **Period**, **Room Type**, and optional **Week Days**.

Click **Search**.
{% endstep %}

{% step %}
**Edit the values**

Update **Allotment**, **Secured**, and **Guaranteed** as needed. **No.** is calculated from these three values.

To change many rows at once, use the **Change Value** tool and select **ALLOTMENT**, **SECURED** or **GUARANTEED**.

Check **Book** and **Free** for sanity.
{% endstep %}

{% step %}
**Save or revert**

Click **Update** to save.

Click **Cancel** to discard changes.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
You can change **Allotment** also while a stop sale is active. For example, if the hotel opens only some rooms again, set **Allotment** to that number before you delete the stop sale.
{% endhint %}

### How to edit releases (manual adjustment)

Use this when you need to override the automated release result for specific dates.

{% stepper %}
{% step %}
**Open the screen**

Go to **Hotel → Allotment per Day**.
{% endstep %}

{% step %}
**Search the dates and room types**

Select **Period** and **Room Type**.

Click **Search**.
{% endstep %}

{% step %}
**Adjust release status and quantity**

Edit **R** to mark/unmark as released.

Edit **For R** to control how many rooms are available for release.
{% endstep %}

{% step %}
**Save**

Click **Update**.
{% endstep %}
{% endstepper %}

### SkiStar Allotment per Day

For a hotel managed by **SkiStar**, each room type is one SkiStar accommodation: one house or one apartment. SkiStar Sync sets its allotment twice a day (see [SkiStar integration](../../../integration/hotel-providers/skistar-integration.md)):

* SkiStar has the accommodation free: **Free** is `1` (allotment = rooms booked + 1).
* SkiStar has no free accommodation for the stay: **Free** is `0` (allotment = rooms booked).

The sync writes the nights of each Sunday arrival for the room's stay length, e.g. Sunday to Wednesday for a room coded `-7D4`.

<figure><img src="../../../.gitbook/assets/skistar-allotment-per-day.webp" alt="Allotment per Day for room type 3691-7D4, 13 to 23 December 2026: No., Allotment and Free are 1 from Sunday 13 to Wednesday 16 December and 0 from Sunday 20 to Wednesday 23 December"><figcaption><p>A 4-night SkiStar room: free from Sunday 13 December, not from Sunday 20 December.</p></figcaption></figure>
