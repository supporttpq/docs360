---
description: >-
  Find, edit and delete Close Out rules that block hotel sales for selected
  dates, brands, arrivals, transports, destinations, resorts and hotels.
---

# Close Out

_Close Out is the Travel Agency's own tool for stopping sales during daily office operations — for example, while a hotel contract is still being negotiated, or when a charter flight to one airport is full. When the hotel suppliers themselves want to make a stop sale on a Hotel or specific rooms,_ [_Stop Sales_](https://manual.tourpaq.com/stop-sales) _is used._

### Overview

A **Close Out** rule blocks new bookings for the hotels and room types it matches, on the arrival dates it covers. Tourpaq does this by setting **Free Hotel Allotment (FHA)** to `0` in the matching price lists.

A rule is always limited by dates, and can be narrowed further by:

* **Brand** — only the selected [brands](../brands/) are closed.
* **Arrival** — only packages arriving at the selected [arrival gateway](../setup/arrival-gateways/) are closed.
* **Transport type**, **Transport**, **Destination**, **Resort**, **Hotel** and **Room Type**.

The **Close Out** screen lists all rules. You filter the list, edit rules directly in the table, and delete rules you no longer need. New rules are created on a separate page — see [Create a Close Out rule](create-edit-rule.md).

{% hint style="warning" %}
A Close Out blocks **arrivals** on the dates in the rule. It does not block bookings that arrive earlier and stay over those dates. A Close Out on Monday `12-10-2026` does not prevent a 14-day booking arriving on `05-10-2026`.
{% endhint %}

### Purpose

Use the Close Out screen to:

* Stop sales for part of your programme as part of daily operations — one brand, one arrival airport, one destination or a list of hotels.
* Correct a rule after it is created — dates, brands, arrival, transports, destinations, resorts, hotels or note.
* Remove a rule completely when the reason for it is gone, for example when a hotel contract is signed.

### Preconditions

* Your user has access to **Hotel → Close Out** — see [Users](../users/users/).
* The brands, arrival gateways, transports and hotels you want to filter by or close already exist.
* You know whether the stop comes from your own operation (use Close Out) or from the hotel (use [Stop Sales](../stop-sales.md)).

### How-to

{% stepper %}
{% step %}
**Find a rule**

1. Go to **Hotel → Close Out**.
2. Set **Start date** and **End date**.
3. Optionally select a **Brand**, an **Arrival** or a **Transport Type**.
4. To filter by transport, destination, resort, hotel or room type, click **+ More filters** and click **Edit** above the filter you need.
5. Click **Display**.

To sort the list, click the **FROM DATE** or **TO DATE** column header. Click **Clear** to reset all filters.
{% endstep %}

{% step %}
**Edit a rule**

1. Change the values directly in the row. All rows are open for editing.
2. To change a note, click the **NOTE** cell. Edit the text in the **Edit Note** window and click **Save** in that window.
3. Click **Save** at the bottom of the screen to store all changes. Click **Cancel** to discard them.

A rule can have up to 100 items in each of **Transport**, **Destination**, **Resort**, and **Hotel**. Tourpaq rejects a change that goes over this limit.

Tourpaq updates the affected price lists for the changed part of the rule only. If you extend a rule by a week, only that extra week is recalculated.
{% endstep %}

{% step %}
**Delete a rule**

1. Click the bin icon at the end of the row.
2. In **Delete Close Out**, click **Delete** to confirm, or **Cancel** to keep the rule.

When a rule is deleted, Tourpaq recalculates FHA on the affected price lists from the current hotel setup. Any other Close Out rule or stop sale that still covers the same dates stays in force.
{% endstep %}
{% endstepper %}

The list shows the rules that match your filters. Changes reach the price lists in the background, so allow a few minutes before you check availability.

{% hint style="warning" %}
**Edit** and **Delete** change availability for every price list the rule matches — for a rule on a whole destination this can be many thousands of price lists. Deleting a rule cannot be undone: to restore it, create it again.
{% endhint %}

### Field Reference

<div data-with-frame="true"><figure><img src="../.gitbook/assets/02.10.2026_09.20.37_REC.png" alt="Close Out list with the filter bar above the table, rules sorted by FROM DATE, editable dropdowns in every row and a bin icon at the end of each row"><figcaption><p>The Close Out list under Hotel → Close Out.</p></figcaption></figure></div>

#### Filters

| Field              | Description                                                                                    | Notes                                                                                                                                                                                               |
| ------------------ | ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Start date**     | First date of the period you want to see rules for.                                            | Defaults to today.                                                                                                                                                                                  |
| **End date**       | Last date of the period you want to see rules for.                                             | Defaults to one year from today.                                                                                                                                                                    |
| **Brand**          | Shows only rules that close sales for the selected brand.                                      | Default `All Brands`. Rules that apply to all brands are also shown, because they affect the selected brand too.                                                                                    |
| **Arrival**        | Shows only rules that are limited to the selected arrival gateway.                             | Default `All Arrivals`. Rules set to **All Arrivals** are **not** shown when you pick an arrival. Arrivals are listed as `CODE - Name`, in alphabetical order, for example `CHQ - Chania Lufthavn`. |
| **Transport Type** | Shows only rules for the selected type of transport.                                           | Default `All transport types`.                                                                                                                                                                      |
| **+ More filters** | Opens the **Transports**, **Destinations**, **Resorts**, **Hotels** and **Room Type** filters. | Click **Edit** above a filter to choose values. Click **- More filters** to hide them again.                                                                                                        |
| **Display**        | Runs the search with the current filters.                                                      |                                                                                                                                                                                                     |
| **Clear**          | Resets all filters to their defaults.                                                          |                                                                                                                                                                                                     |
| **Create**         | Opens **New Close Out**.                                                                       | See [Create a Close Out rule](create-edit-rule.md).                                                                                                                                                 |

#### Table

The list shows 25 rules per page by default. Change this in the page-size selector next to the page numbers.

{% hint style="info" %}
Close Out rules have no **Enabled** setting. A rule is active from the moment it is saved until it is deleted. To stop a rule, delete it.
{% endhint %}

{% hint style="info" %}
Tourpaq processes each change to a rule as a background job. If you change a rule again while the previous change is still waiting to be processed, Tourpaq shows a warning. Wait a few minutes for the first change to finish, then make the next one.
{% endhint %}

#### **Processing and status**

The service runs every two minutes and adds all new changes to a processing queue. Changes are processed one by one, in the order they were added.

While a creation or change is being processed, the affected row is highlighted in **red**. The row remains highlighted until the processing is completed.

The two-minute interval refers to how often the service checks for and picks up new changes, not to the total processing time. The actual completion time depends on the size and complexity of the changes and the number of tasks already waiting in the queue. Small changes may be completed within a few minutes, while larger jobs or jobs waiting behind other tasks can take **30 minutes or more**.

#### Close Out in the price list

In **Price List → Price list**, a line whose package is blocked by an active Close Out shows a yellow warning icon right after the lightning icon. The icon's tooltip reads:

_"The room type has sales blocked due to an active Close Out"_

### Related pages

* [Create a Close Out rule](create-edit-rule.md)
* [Stop Sales](../stop-sales.md)
* [Price List](../price-list/pricelist.md)
* [Brands](../brands/)
* [Arrival Gateways](../setup/arrival-gateways/)
* [Glossary](../integration/glossary.md)
