# Periods – Hotel Contract Configuration

### Overview

Use the **Periods** tab to define seasonal contract periods.

Each period contains rows for room/board basis combinations.

Rows control allotment, release, minimum stay, and cost. With **Room Occupancy** enabled, rows also limit how many rooms the hotel sells per number of passengers.

***

### Screenshot

<figure><img src="../.gitbook/assets/periods-pax-columns.png" alt="The Periods tab with the columns PAX1, PAX2, PAX3, and PAX4+ between Secured and Min Stay. Room DBLSUPXXX has fields for PAX2 and PAX3. Room SGLXXXXXX has a field for PAX1 only."><figcaption><p>The first period of a contract with Room Occupancy enabled. Each room shows only the PAX fields that fit its occupancy.</p></figcaption></figure>

***

### Preconditions

* Room types must be defined in the **Rooms** tab.
* Board types (AI, BB, etc.) should be configured in advance.
* Have the supplier’s release rules, guarantees, and minimum-stay terms ready.
* To use **PAX1** to **PAX4+**, a Super Administrator enables **Room Occupancy** for the company in **Users › Companies › Feature Access**.

***

### Fields

| Field                          | Description                                                                                   |
| ------------------------------ | --------------------------------------------------------------------------------------------- |
| **Start Date / End Date**      | Defines the date range for a contract period. Add multiple periods for seasonal pricing.      |
| **R (Release days)**           | Realease day                                                                                  |
| ➕ **Add Interval**             | Adds a new interval for the selected period.                                                  |
| 🗑️ **Trash Icon (on period)** | Deletes the entire period.                                                                    |
| 🗑️ **Trash Icon (on row)**    | Deletes a specific interval.                                                                  |
| **Room Code**                  | Room reference from the **Rooms** tab. Each row applies to one room code.                     |
| **Board Basis**                | Board basis for this row (for example, BB, HB, AI).                                           |
| **Allotments**                 | Number of rooms available for sale in this period.                                            |
| **Guarantee**                  | Number of guaranteed rooms you commit to sell (if applicable).                                |
| **Secured**                    | Number of secured rooms (if applicable).                                                      |
| **PAX1**                       | Maximum number of rooms the hotel sells for one passenger (single use). Empty means no limit. |
| **PAX2**                       | Maximum number of rooms the hotel sells for two passengers. Empty means no limit.             |
| **PAX3**                       | Maximum number of rooms the hotel sells for three passengers. Empty means no limit.           |
| **PAX4+**                      | Maximum number of rooms the hotel sells for four or more passengers. Empty means no limit.    |
| **Min Stay**                   | Minimum number of nights required for bookings in this period.                                |
| **Cost**                       | Supplier cost for the room and board in this period.                                          |
| **Single Cost**                | Single-occupancy supplement on top of **Cost**.                                               |
| **SP%**                        | Marks **Single Cost** as a percentage on top of **Cost** (instead of an amount).              |
| **Stay Type**                  | How cost is applied. Typical values are **Per Pax**, **Per Room**, or **Per Pax Per Night**.  |
| **Tr. Length**                 | Transport-length reference used by some setups (for example `5d` = 5 days).                   |

### PAX limits

With **Room Occupancy** enabled, **PAX1** to **PAX4+** split the rooms of a row by the number of passengers. For example, a hotel with 10 double rooms can sell no more than two of them to a single passenger.

* Leave a field empty for no limit. Enter `0` to sell no rooms for that number of passengers.
* A room shows only the PAX fields that fit its occupancy. A room with a minimum of 2 has no **PAX1**, and a room with a maximum of 3 has no **PAX4+**.
* **PAX1** + **PAX2** + **PAX3** + **PAX4+** can't be more than **Allotments** + **Guarantee** + **Secured** of the row. Tourpaq marks the PAX fields in red, and you can't save the contract until you fix them.
* **Single Cost** shows only for a room with a minimum occupancy of 1.
* The import copies the limits to **Allotment per Day**. See [Actions - Hotel Contract Configurations](actions-hotel-contract-configurations.md).

<figure><img src="../.gitbook/assets/periods-pax-validation.png" alt="The Periods tab with PAX2 set to 6 and PAX3 set to 5 for a room with 10 allotments. Both fields have a red border, and the Periods tab is outlined in red."><figcaption><p>PAX2 and PAX3 add up to 11 rooms, but the row has only 10. Both fields turn red.</p></figcaption></figure>

Without **Room Occupancy**, the tab has no PAX columns and works as before.

### Buttons and actions

* **Add new period**: Creates a new date range (period).
* **Add interval**: Adds a new row for room/board within the selected period.
* 🗑️ **Delete (period)**: Deletes the entire period and all rows.
* 🗑️ **Delete (row)**: Deletes a single row in the period grid.

***

### How it works

{% stepper %}
{% step %}
**Create the date range**

Add a period with **Start Date** and **End Date**.
{% endstep %}

{% step %}
**Add rows for rooms and boards**

Use **Add interval** to add rows for each room/board combination.
{% endstep %}

{% step %}
**Set availability rules**

Fill **Allotments**, **R**, **Min Stay**, and any guarantee fields you use.
{% endstep %}

{% step %}
**Set costs**

Enter **Cost**, plus optional **Single Cost** and **Stay Type**.
{% endstep %}
{% endstepper %}

### Notes (for internal use)

#### Overview

Use **Notes** to store internal comments for the period.

Notes are only visible in Tourpaq Office.

They are **not shared with suppliers**.

#### Purpose

Use Notes to:

* Provide internal context or reminders regarding specific contract periods.
* Help colleagues and administrators track changes and maintain consistency in contract management.

#### Field Explanation

* **Notes (Internal Use Only)** – A free-text field where the administrator can enter comments, clarifications, or reminders related to the hotel contract period.
  * **Visibility**: Notes are strictly internal.
  * **Format**: Free text, no character limit (though concise entries are recommended).

#### Instructions for Use

1. Go to **Hotel Contract → Periods**.
2. Open the relevant period.
3. Enter your comment in **Notes (Internal Use Only)**.
4. Save the contract.

{% hint style="info" %}
Keep notes short. Write what changed and why.
{% endhint %}

***

### Tips

* Align period dates with the supplier’s season definitions.
* Add periods in chronological order. It makes audits easier.
* Avoid overlaps unless your setup explicitly supports it.
* Set **Min Stay** early. It affects booking validation.

***

### Related workflows

* [Rooms – Hotel Contract Configuration](rooms-hotel-contract-configuration.md): Room codes must exist before you add period rows.
* [Board Supplements - Hotel Contract Configuration](board-supplements-hotel-contract-configuration.md): Supplements often reference period logic and room codes.
* [Hotel contract - General](hotel-contract-contract-name.md): Contract header settings can impact period behavior.
