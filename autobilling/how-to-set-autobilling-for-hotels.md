---
description: >-
  Enable Autobilling for hotels in Tourpaq Office. Link a creditor, choose
  invoice schedule (daily/weekly/monthly/after departure), and save to generate
  supplier hotel invoices automatically.
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# How to set autobilling for hotels

### Overview

This page explains how to configure Autobilling for hotels, allowing the system to automatically generate supplier invoices based on booking and cost data.

Autobilling ensures that hotel-related costs are invoiced without manual intervention, using predefined schedules and creditor settings.

### Business Context

Hotel billing is one of the most repetitive and error-prone processes in travel operations.

Without automation:

* invoices must be created manually
* costs may be missed or delayed
* inconsistencies appear across bookings

Autobilling for hotels solves this by:

* automatically generating invoices based on bookings
* aligning invoices with contract costs
* ensuring suppliers receive consistent and timely billing

This feature is mainly used by:

* finance teams
* operations teams managing suppliers

### Prerequisites

Before configuring Autobilling for hotels:

* Autobilling services must be active (IGS, EBL, etc.)
* A **Creditor** must be created and configured
* Room costs must be defined in the hotel
* Booking flow must be operational
* Email templates for invoices must exist

### Configuration

#### 1. Access

Navigate to: `Hotel → Basic setup`, then open the **Automatic billing** panel

#### 2. Enable Autobilling

In the hotel configuration: Enable the **Automatic Billing** checkbox.

<figure><img src="../.gitbook/assets/image (319).png" alt="Hotel autobilling settings with creditor and schedule options"><figcaption><p>Enable hotel Autobilling, link a creditor, and choose how hotel supplier invoices are generated.</p></figcaption></figure>

#### 3. Configure Required Fields

All fields are mandatory for Autobilling to work correctly:

| Field                   | Description                         | Impact                |
| ----------------------- | ----------------------------------- | --------------------- |
| Automatic Billing       | Enables invoicing                   | Activates Autobilling |
| Schedule                | Defines when invoices are generated | Controls timing       |
| Account debit           | Accounting reference                | Used in exports       |
| Creditor                | Supplier receiving invoice          | Defines recipient     |
| Account deposit         | Deposit accounting                  | Used for prepayments  |
| Department Code         | Internal accounting mapping         | Used in finance       |
| Schedule before arrival | Allows invoicing before arrival     | Enables pre-invoicing |

* **Creditor:** A linked creditor is mandatory for autobilling to function. See [How to create a creditor](how-to-create-a-creditor.md).

### System Behavior

#### Invoice Generation

* The system generates invoices automatically based on schedule
* Only bookings that match the rule are included

Invoices are generated periodically using background services (e.g. every 30 minutes or daily depending on type)

#### Invoice types

Autobilling creates a separate invoice for each kind of cost. The **Type** column in **Finance → Invoices** shows the type of each invoice. The type decides how you fix a missing or wrong invoice.

| Type               | What it invoices                                                                                 | Schedule in the past |
| ------------------ | ------------------------------------------------------------------------------------------------ | -------------------- |
| Hotel Invoice      | The room costs of the bookings at the hotel, with the extras that have no schedule of their own. | Yes, on the hotel    |
| Extra Invoice      | The extras that have **Add own schedule** switched on, on their own invoice.                     | Yes, on the extra    |
| Deposit            | A deposit added on the **Deposit** tab of the hotel. See **Deposit invoices** below.             | No                   |
| Early bkg. deposit | The early booking deposit for booked hotel rooms.                                                | No                   |
| Extra bkg. deposit | The early booking deposit for booked extras.                                                     | No                   |
| Handling Invoice   | The handling costs of a supplier.                                                                | No. Contact support. |

### Scheduling options

Invoices can be generated on the following schedules:

* **Daily**
* **Weekly** – select the weekday.
* **Monthly** – select the day of the month.
* **Days after** – generate invoices a set number of days after guest departure.

### Invoice information fields

The following fields appear on the generated invoice:

* **Department Code**
* **Account Deposit**
* **Account Debit**

### Pre-arrival schedules

Invoices can also be scheduled **before the guest's arrival** at the hotel.\
The same scheduling options apply:

* Daily
* Weekly
* Monthly

#### Generating past invoices

Use **Schedule in the past** to create invoices for bookings that were never invoiced, for example because the creditor had no schedule when the bookings were made. It does not recreate an invoice that already exists.

1. Open the hotel and go to **Basic setup**. In the **Automatic billing** panel, select **Schedule in the past**.
2. Enter **Date From** and **Date To**. **Date To** cannot be in the future.
3. Click **Save**. The invoice service creates the invoices, and they appear under **Finance → Invoices**.

For an extra, use the same fields in the **Automatic Billing** panel on the **Basic setup** tab of the extra.

<figure><img src="../.gitbook/assets/schedule-in-the-past-panel.png" alt="Automatic billing panel with Schedule in the past selected, the Date From and Date To fields, and the list of periods already scheduled"><figcaption><p>Select Schedule in the past, enter the period, and save the hotel.</p></figcaption></figure>

**What it covers**

* **Hotel Invoice**, including the extras that are invoiced with the hotel invoice (**Add own schedule** off).
* **Extra Invoice** for extras with their own schedule. Use **Schedule in the past** in the **Automatic Billing** panel of the extra, not on the hotel.
* It does not create **Deposit**, **Early bkg. deposit**, **Extra bkg. deposit** or **Handling Invoice** invoices.
* It ignores the **Send only deposit invoices** setting of the hotel, so it can create a hotel invoice for a hotel that should only receive deposit invoices.
* It skips bookings that are already on an invoice for that creditor, and bookings with a calculated cost of zero.

**Choose the date range**

Enter the period the bookings fall in, not the date the invoice should have been sent. The **Days after** and **Days before** offsets of the schedule are ignored.

For example, a hotel invoice is missing for a stay that starts on 22 February, and the schedule is set to 20 days before arrival. Enter 15 February to 22 February.

**Choose the right action**

| Situation                                                        | What to do                                 |
| ---------------------------------------------------------------- | ------------------------------------------ |
| A hotel invoice was never generated                              | Use **Schedule in the past** on the hotel. |
| An extra with its own schedule was never invoiced                | Use **Schedule in the past** on the extra. |
| The invoice exists, but the content is wrong or the email failed | Regenerate the invoice (see below).        |
| A hotel deposit invoice is missing                               | See **Deposit invoices** below.            |
| A handling invoice is missing                                    | Contact support.                           |

{% hint style="warning" %}
Do not delete a hotel invoice to run it again with **Schedule in the past**. Bookings that are already on an invoice for the creditor are skipped, so no invoice is created. Regenerate the invoice instead.
{% endhint %}

To regenerate an invoice, go to **Finance → Invoices**, click the clock icon next to the invoice status, and confirm with **Regenerate**. The invoice keeps its number, and regenerating does not use up the deposit.

<figure><img src="../.gitbook/assets/invoice-regenerate-icon.png" alt="Finance invoice list with a clock icon next to the Pending status and the tooltip Add to the invoice regenerate queue"><figcaption><p>The clock icon next to the status adds the invoice to the regenerate queue.</p></figcaption></figure>

**Deposit invoices**

This section applies only to hotel deposit invoices (type **Deposit**). They are created from the deposits on the **Deposit** tab of the hotel. The service creates a deposit invoice when all of these are true:

* **Automatic Billing** is switched on for the hotel.
* The creditor of the hotel has **Automatic** switched on (on the **General** tab) and at least one schedule of any type. The schedule can be on any of the tabs **Schedules Hotel**, **Schedules Hotel Before Arrival**, **Schedules Extra**, **Schedules Supplements**, or **Schedules Handling** under **Users → Creditors**. The day and type of the schedule make no difference.
* The **Deposit Date** is today or in the past.
* The deposit has no invoice number yet.

The invoice number then appears in the **Invoice No** column of the deposit, and Tourpaq sends the invoice email. If no invoice is created, no email is sent. Deleting a deposit also deletes its deposit invoice.

{% hint style="warning" %}
**Schedule in the past** does not create deposit invoices. If a deposit invoice is deleted, running **Schedule in the past** does not bring it back.
{% endhint %}

| Situation                                                                           | What to do                                                                                                                                                       |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The deposit invoice exists, but it is wrong or the email failed                     | Regenerate it in **Finance → Invoices**.                                                                                                                         |
| The deposit has no invoice number, and the **Deposit Date** is in the future        | Nothing. The invoice is created on the **Deposit Date**.                                                                                                         |
| The deposit has no invoice number, and the **Deposit Date** is today or in the past | Check the conditions above. If the creditor has no schedule, add one under **Users → Creditors**. Then delete the deposit and add it again with **New deposit**. |

{% hint style="warning" %}
Delete only a deposit that has no invoice number. Deleting a deposit that has an invoice number also deletes that invoice.
{% endhint %}

<figure><img src="../.gitbook/assets/deposit-tab-annotated.png" alt="The hotel Deposit tab with five numbered callouts. 1: the Deposit Date column; the deposit invoice is created when this date is today or in the past. 2: the Invoice No column; a deposit invoice exists for these deposits, and the number opens it. 3: rows without an invoice number; the Deposit Date is in the future or the creditor has no schedule. 4: the delete icon; it also deletes the deposit invoice. 5: the Invoices table with the deposit invoices of the hotel."><figcaption><p>The hotel Deposit tab: what each part of a deposit row and the Invoices table shows.</p></figcaption></figure>

**Creditors that should only get deposit invoices**

Some hotels should get deposit invoices from Autobilling but no regular hotel invoices. Set them up like this:

1. Open **Users → Creditors**, select the creditor, and on the **Schedules Hotel** tab add a Hotel schedule. Any day works.
2. Open the hotel. In the **Automatic billing** panel on **Basic setup**, switch on **Automatic Billing** and **Send only deposit invoices**.

The schedule makes Autobilling pick up the deposits of the creditor. **Send only deposit invoices** makes the regular hotel invoice run skip the hotel.

{% hint style="info" %}
Don't use a **Schedules Extra**, **Schedules Supplements**, or **Schedules Handling** schedule for this. They have no **Send only deposit invoices** option, so they may create other invoices for the creditor.
{% endhint %}

#### Finalizing settings

After all configurations are made, click **Save** to apply the changes.

### Example Scenario

**Configuration:**

* Hotel: Marina Hotel
* Creditor: Supplier A
* Schedule: Weekly
* Automatic Billing: Enabled

**Flow:**

1. Bookings are created for the hotel
2. Weekly schedule triggers Autobilling
3. System generates invoice for all new bookings since last run
4. Invoice is sent to the creditor

**Result:**

* Supplier receives invoice automatically
* No manual billing required

### Edge Cases

* If **Automatic Billing is disabled**:
  * no invoices will be generated
* If **Creditor is missing**:
  * Autobilling will fail
* If **Room costs are not configured**:
  * invoice values may be incorrect or missing
* If **Hotel is part of a combination**:
  * invoicing is based on individual hotels in the combination

### Troubleshooting

| Issue                                                        | Cause                                                                                | Solution                                                                                                                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No invoice generated                                         | Automatic Billing disabled                                                           | Enable checkbox                                                                                                                                                       |
| Invoice missing bookings                                     | Schedule not triggered yet                                                           | Check schedule timing                                                                                                                                                 |
| Incorrect amounts                                            | Room cost misconfigured                                                              | Verify hotel cost setup                                                                                                                                               |
| Invoice not sent                                             | Email setup missing                                                                  | Configure Email Center                                                                                                                                                |
| Missing extras in invoice                                    | Separate schedule enabled                                                            | Check “Add Own Schedule”                                                                                                                                              |
| No deposit invoice, although the **Deposit Date** has passed | The creditor has no schedule of any type                                             | Add a Hotel schedule under **Users → Creditors → Schedules Hotel**. Then delete the deposit (only if it has no invoice number) and add it again with **New deposit**. |
| No deposit invoice                                           | **Automatic Billing** is off for the hotel, or **Automatic** is off for the creditor | Switch on **Automatic Billing** on the hotel, or **Automatic** on the **General** tab of the creditor.                                                                |
| No deposit invoice email                                     | No invoice was created, so there is nothing to send                                  | Fix the missing invoice first (see the rows above). If the invoice exists but no email was sent, check the Email Center setup.                                        |
| Unwanted hotel invoices after adding a schedule              | **Send only deposit invoices** is off for the hotel                                  | Switch on **Send only deposit invoices** on the hotel.                                                                                                                |

### Related Pages

* [Autobilling Overview](./)
* [Creditors](../creditor.md)
* [Hotel Setup](../hotel/hotel-creation/)
* [Room Cost Configuration](../hotel/hotel-creation/room-cost/)
* [Finance → Invoices](../invoice.md)
