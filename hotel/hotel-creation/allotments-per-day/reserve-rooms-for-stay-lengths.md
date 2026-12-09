# Reserve rooms for stay lengths

### Overview

The **Reserve rooms for stay lengths** feature allows agencies to reserve hotel rooms for guests on specific arrival days, **independent of transport**.

This is useful in cases where:

* A destination has multiple transports arriving on the same day.
* Agencies want to reserve rooms for arrivals on a certain weekday (e.g., Friday), regardless of which transport the guests use.
* Room reservations need to be managed by **stay duration** (e.g., reserving rooms for long stays vs. short stays).
* The agency protects the rooms from being booked between its normal charter flights, thus using the rooms every day.

### Before you start

Set up the following before you reserve rooms for stay lengths.

#### Room Occupancy

{% hint style="warning" %}
This option requires **Room Occupancy** to be enabled by a **superadmin**.
{% endhint %}

#### Minimum Reserve Stay Length

The shortest stay length you can reserve rooms for is set per company in **Setup → System Setup → General Information → Other settings → Minimum Reserve Stay Length**. The setting is visible only when **Room Occupancy** is enabled.

| Value              | Use                        |
| ------------------ | -------------------------- |
| **Five** (default) | Stays of 5 days or longer. |
| **Three**          | Stays of 3 days or longer. |

Stay lengths shorter than the minimum are not shown and cannot be reserved.

#### Transport interval 1

The company must use only transport **interval 1**. Stay lengths are read from interval 1; a company that still has prices on intervals 2, 3 or 4 must switch to interval 1 first.

#### Changing the minimum stay length

When you change the value and save, the dialog **Change Minimum Reserve Stay Length?** opens. It warns that the change can cause errors when booking or when calculating reserved stay lengths.

* Click **Accept & Save** to save the new value.
* Click **Cancel** to keep the current value. Nothing is saved.

{% hint style="danger" %}
If rooms are already reserved for stay lengths, contact Tourpaq Support **before** you change the setting.

Reservations for a stay length below the new minimum (for example, 3 or 4 days when you change from **Three** to **Five**) keep affecting the allotment, but they are no longer shown in **Allotment per day** and cannot be edited there. Support must remove them.
{% endhint %}

### How to access

1. Go to **Hotel → Allotment per day**.
2. Open **Search with Stay Length**.
3. Find **Reserve rooms for stay lengths**.

{% hint style="info" %}
If you need the basics of the daily allotment screen first, see [Allotments per day](./).
{% endhint %}

### How it works

You reserve rooms for an **arrival day** and a **stay length**.

This lets you reserve rooms for specific durations.

<figure><img src="https://content.gitbook.com/content/ZCqO8EQ5P5Mioq1zbQAc/blobs/UEHcKjfKikuzaCjTXONn/allotment-per-day-stay-length.png" alt="Allotment per Day after Search With Stay Length. The Stay Length column 7 is at the right of the table, after the PAX1, PAX2, PAX3, PAX4+, and Min columns."><figcaption><p>The result of Search With Stay Length: one column for each stay length.</p></figcaption></figure>

### Fields

| Column       | Meaning                                                                                                                                                                                                                       |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ROOM TYPE    | Room type / code.                                                                                                                                                                                                             |
| DATE         | Date of arrival.                                                                                                                                                                                                              |
| DAY          | Weekday.                                                                                                                                                                                                                      |
| NO.          | Total rooms allocated for the date.                                                                                                                                                                                           |
| SECURED      | The number of secured rooms                                                                                                                                                                                                   |
| GUARANTEED   | The number of guaranteed rooms                                                                                                                                                                                                |
| BOOK         | Rooms booked for the date.                                                                                                                                                                                                    |
| FREE         | Rooms still available.                                                                                                                                                                                                        |
| DAYS         | <p>The number of days before arrival, the release is executed (only daily releases).<br>The cell is empty if no release rules are defined.<br>The cell is editable, allowing the release days to be edited.</p>               |
| R            | <p>If the release is executed, the box is checked, and the release can be undone by removing the checkmark.</p><p>When a release is undone, edit DAYS with the new deadline and update AR and SR to make rooms available.</p> |
| AR           | <p>The number of allotment rooms released.</p><p>Edit AR when a release is undone to adjust the number of rooms moved back.</p>                                                                                               |
| SR           | <p>The number of secured rooms released.<br>Edit SR when a release is undone to adjust the number of rooms moved back.</p>                                                                                                    |
| PAX1 - PAX4+ | Max rooms by occupancy (one to four or more passengers).                                                                                                                                                                      |
| MIN          | Minimum stay (nights).                                                                                                                                                                                                        |
| STAY LENGTH  | Columns where you reserve rooms per stay length. Only stay lengths from the company's **Minimum Reserve Stay Length** (3 or 5 days) and up are shown.                                                                         |

{% hint style="warning" %}
**Stay length (for example 5, 6, 7, 8)**: Hover a cell to see reserved, booked, available, and free rooms for that stay length.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/ZCqO8EQ5P5Mioq1zbQAc/blobs/fsc1hV5S0hlbssntgyrl/allotment-per-day-stay-length-tooltip.png" alt="Tooltip over a Stay Length cell of Allotment per Day with the lines Reserved rooms, Booked rooms, Available rooms, Free rooms (FHA), and Free rooms for all."><figcaption><p>The tooltip of a Stay Length cell.</p></figcaption></figure>

The tooltip helps you interpret what the cell value actually means.

| **Value**              | **Explanation**                                                                                                                                                                                                                           |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Reserved rooms**     | The number of rooms reserved for the current stay length. This is the same number shown in the cell, displayed in the tooltip for easier visibility.                                                                                      |
| **Booked rooms**       | The number of rooms booked with a stay length equal to the current stay length, or a multiple of it.                                                                                                                                      |
| **Available rooms**    | The number of rooms still available from the total reserved rooms.                                                                                                                                                                        |
| **Free rooms (FHA)**   | The number of free rooms for the current stay length, including the rooms reserved for it. The price list shows it as **FHA**.                                                                                                            |
| **Free rooms for all** | The number of rooms that are not reserved for any stay length and are free to book. It is **Free rooms (FHA)** minus **Available rooms**, and never below 0. It shows if it is possible to reserve additional rooms for this stay length. |

{% hint style="info" %}
Stay length reservations are applied per eligible transport interval.
{% endhint %}

For each possible duration (based on the eligible transport intervals), rooms can be reserved for a specific arrival day. For example, if three transports arrive on Friday with durations of 5, 6, 7, and 8 days, rooms can be reserved for that Friday separately for each duration.

{% hint style="info" %}
**Important:** When a room is reserved for a specific stay length and arrival day, for example a **7-day stay**, the room is also considered reserved for **any multiple of that stay length** (such as 14 or 21 days).

The same rule applies to the **number of booked rooms**. The booked value reflects not only the exact stay length, but also all multiples of that stay length.
{% endhint %}

The **Free Hotel Allotment (FHA)** in the price list represents the total of **Available rooms** plus **Free rooms for all**.

<figure><img src="https://content.gitbook.com/content/ZCqO8EQ5P5Mioq1zbQAc/blobs/v6K6Lxxf48Iq3RfDxOqz/price-list-and-stay-length.png" alt="The Price list with the Stay Length filter set to 7 and the FHA column showing 2 for a room. Below it, Allotment per Day for the same room and date with the Stay Length tooltip: Reserved rooms 2, Booked rooms 0, Available rooms 2, Free rooms (FHA) 2, Free rooms for all 0."><figcaption><p>The FHA column in the price list and the Stay Length cell in Allotment per Day for the same room and date.</p></figcaption></figure>

{% hint style="info" %}
* After changes are made, the system may require up to one minute to update and display the new values.
* Updates to the price list, including **Free Hotel Allotment (FHA)** values, may take a few minutes to be reflected in the system.
{% endhint %}

In Tourpaq, there is a service called FRC (free room count) that runs between 2 minutes and up to several hours, depending on how many tasks are in the database.

How long a change takes to apply depends on FRC and the Elastic search engine:

* In Office, it takes effect immediately.
* On Site, you must wait for the price list update (only after running FRC + Elastic).
