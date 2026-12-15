---
description: >-
  Use the Tourpaq Office booking History tab to review the audit trail. See who
  changed what and when, including old/new values, passengers, and the source
  engine (user, web, API).
---

# History

### **Overview**

The **History** tab in **Tourpaq Office** is the booking **change log** and **audit trail**. It records every booking update (manual or automatic) with user, date/time, and **old vs new values**. Use it to trace changes to passengers, prices, status, rooms, and services.

<figure><img src="https://1539646852-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FZCqO8EQ5P5Mioq1zbQAc%2Fuploads%2FOaRRiQYaPaU602UjmhGu%2Fimage.png?alt=media&#x26;token=4567d405-889f-4d85-9270-63f05e6195ee" alt="Booking History tab showing change log with old and new values"><figcaption><p>Booking change log (History).</p></figcaption></figure>

***

### **Purpose**

The History view helps you:

* See **who** made a change and **when**.
* Understand **what** was modified (old and new values).
* Identify **which system component** (engine) triggered the update (office user, web booking, API/integration).
* Resolve customer support questions related to **price changes**, **cancellations**, **name corrections**, or other edits.

It is a key tool for **troubleshooting**, **auditing**, and support investigations.

***

### Preconditions

* You must have access to a booking that has been created and, ideally, modified.
* Your user role must include permission to **view booking history**.
* Changes must have been made in the system (by users or by integrations) for entries to appear in the History list.

***

### Using the History tab

#### Access the History tab

1. Open the relevant **booking** from the booking overview or via search.
2. Click the **History** tab in the booking details.
3. Use the expand/collapse controls or search field (if available) to focus on the entries you need.

***

#### Columns in History

Each history entry contains the following columns:

| Field         | Description                                                                                                                           |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Date**      | The date when the change was saved.                                                                                                   |
| **Time**      | The exact time the modification occurred.                                                                                             |
| **User**      | The name of the user or system that performed the change (for example, `rowebtpq`, `APICore`).                                        |
| **Version**   | Indicates the booking version affected by the change. Useful for tracking major updates.                                              |
| **Change**    | Short description of what was modified (for example, _Status change_, _Passenger name change_, _Room number update_, _Total change_). |
| **Old value** | The value before the modification.                                                                                                    |
| **New value** | The value after the modification.                                                                                                     |
| **Passenger** | Shows which passenger the change relates to, when applicable. Empty if the change is at booking level.                                |
| **Engine**    | Identifies the source system of the change (for example, `APICore`, web booking, office user).                                        |

***

#### Extra Orders in History

When an Extra Order paid via the booking is added, changed, or removed, the **Change** column shows one of these lines. It is recorded when you do it on the **Extra Orders** tab, when the guest does it on the My Booking page, and when a guide does it in the Guide App.

| Change                   | Old value and new value                                                                                                                      |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Extra order added:**   | The order number, and each excursion with its date, adults, children, and amount.                                                            |
| **Extra order changed:** | Before: the excursion with its date, and its adults and children. After: the adults and children left, the amount taken off, and the reason. |
| **Extra order removed:** | The order as when it was added, and the reason.                                                                                              |

Orders paid directly are not recorded. See Extra Orders.

***

#### Functions and filters

* **Expand / Collapse all**\
  Expands or collapses all history entries, making it easier to scan long histories.
* **Search by text**\
  Allows you to search for specific keywords, passengers, or change types (for example, search for “Total change” to find price modifications).
* **Terms History (sub‑tab)**\
  A dedicated sub‑tab that shows changes related to the **booking’s terms and conditions**, such as payment terms or cancellation rules linked to the booking.

***

#### Example use case: finding a price change

**Scenario**\
A booking shows an unexpected final price, and you need to verify when the change happened and who made it.

1. Open the **History** tab on the booking.
2. Use the text search to look for **“Total change”** or other relevant keywords.
3. Review the **Old value** and **New value** columns to see how the price changed.
4. Check the **User** and **Engine** columns to identify whether the change was made manually by an agent or automatically by the system or an integration.
