---
description: >-
  Deduplicate Tourpaq Office CRM customer records. Find duplicates by email,
  phone, or address, then merge, accept, or delete customer profiles while
  keeping bookings and bonus points consistent.
---

# Merge customers

The **Merge customers** tool helps you deduplicate customer profiles in Tourpaq Office CRM. Duplicates often come from manual entry, imports, or multiple sales channels (web booking, call center, agents).

Merging customers keeps your customer database clean and improves reporting quality. It also helps keep bonus points, bookings, and contact details consistent.

***

### Overview

At the top of the page, duplicates are automatically grouped based on three criteria:

1. **Email address**
2. **Phone number**
3. **ZIP code + address**

Users can switch between categories using the tabs above the list.\
The number of remaining groups is shown next to each tab (e.g. _34 remaining_).

Select a brand before you merge. Tourpaq doesn't merge customers between brands.

Each group contains potential duplicates that you can review and merge into a single main customer profile.

***

### Grouping logic

Customers are automatically grouped by one or more of the following matching criteria:

* **Phone number**
* **Email address**
* **ZIP code + address**

Within each group:

* You may **act on the entire group**.
* Or you can create and manage **subgroups** (by selecting specific duplicates).

Once a customer is processed (merged, deleted, or accepted), it will no longer be proposed in future duplicate matches, even if newly created customers share the same data.

### Table explanation

Each row represents a customer record within a detected duplicate group.

#### **Columns**

<figure><img src=".gitbook/assets/merge-customers-page.png" alt="Merge Customers page on the ZIP and Address tab. A group of two customers is shown with the Main checkbox ticked and the Merge, Accept, and Delete buttons above the group."><figcaption><p>Merge Customers page: tick Main on the customer to keep. The Merge, Accept, and Delete buttons appear above the group.</p></figcaption></figure>

| Column              | Description                                                                                                                    |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Main**            | Checkbox indicating which customer is kept as the “main” profile when merging. Only one main record can be selected per group. |
| **Subgroup**        | Checkbox to include customers in the merge operation. All selected records will be merged into the chosen Main customer.       |
| **Cust ID**         | Unique customer ID in Tourpaq.                                                                                                 |
| **Booking No**      | Shows if the customer is attached to existing bookings (important when deciding what to merge).                                |
| **Bkgs. in future** | Shows a `✓` if the customer has a booking in the future, and a `×` if not.                                                     |
| **Name**            | Registered customer name.                                                                                                      |
| **Email**           | Customer email address used for grouping and verification.                                                                     |
| **Day Phone**       | Primary phone number.                                                                                                          |
| **Gained Bonus**    | Shows accumulated bonus points associated with the customer profile.                                                           |
| **P. Code**         | Postal code.                                                                                                                   |
| **Place**           | City or locality.                                                                                                              |
| **Address**         | Full address.                                                                                                                  |
| **News**            | Indicates if the customer is subscribed to newsletters (`✓`) or not (`×`).                                                     |

The table helps you compare duplicates before merging (email, phone, spelling, address, newsletter status, and bonus points).

***

### Actions toolbar

Located in the top-right of the list:

#### **Delete All**

Deletes _all selected customers_ in the group.\
Useful when all detected profiles are invalid test entries or data imports.

#### **Accept All**

Marks all selected customers as “accepted” duplicates without merging.\
They will be hidden from future duplicate detection.

#### **Merge All**

Merges all selected subgroup customers into the main customer selected in each group.

#### **Merge, Accept, and Delete (one group)**

When you tick **Main** or **Subgroup** in a group, the **Merge**, **Accept**, and **Delete** buttons appear above that group. They work like the buttons above, but only for that group.

***

### Merge workflow

#### **1. Identify duplicates**

The system pre-groups customers using email, phone, or address similarities.

#### **2. Select a Main customer**

Tick the checkbox under **Main** on the row you want to keep.

#### **3. Select customers to merge**

Use the checkboxes under **Subgroup** for every profile that should be merged into the Main.

#### **4. Apply an action**

Choose whether to:

* **Merge All** – combine the selected records into the main profile
* **Delete All** – remove invalid duplicate records
* **Accept All** – mark duplicates as handled without merging

***

### What happens when customers are merged

When merging:

* All customer information (email, address, phone, newsletter preferences) is consolidated under the **main** customer.
* Bonus points from subgroups are combined and added to the main profile.
* Bookings of the other customers move to the **main** customer in these cases:
  * Merges in the **ZIP code + address** tab.
  * Merges in the **Email address** and **Phone number** tabs, if your company has the **Merge customers without deletion** setting.
* Without that setting, a merge in the **Email address** or **Phone number** tab deletes the other customers. Their bookings don't move and don't count for the main customer.
* When bookings move, Tourpaq keeps the other customers as linked profiles. Open the **Merged Info** panel on the main customer to see them.

This ensures a unified, clean customer database.

#### Special Guest after a merge

A customer is a Special Guest when they have more than one booking with the status **OK**. After a merge that moves bookings, Tourpaq counts the **OK** bookings of the main customer and of the merged customers together:

* If the total is more than one, the main customer becomes a Special Guest.
* The merged customers are not Special Guests.

Canceled bookings and bookings with the status **Error** don't count. If an **Error** booking later becomes **OK**, Tourpaq counts it from then on. For the full rule, see [Special Guest on the customer page](customer/customers/customer-details.md).

***

### Summary

The **Merge customers** page helps administrators:

* Detect duplicate customer entries
* Clean CRM data across web bookings and manual entries
* Maintain consistent customer information
* Ensure correct bonus point accumulation
* Improve communication accuracy (email/SMS/newsletter)

***

### Special case: ZIP code + address grouping

* Instead of deleting duplicates, this method **links** all customers in the group.
* A **parent customer** must be selected.
  * All **bonuses and rewards** are redirected to the parent.
  * The **bookings** of the linked duplicates move to the parent.
* On the **parent customer page**, you can:
  * View links to the linked duplicates.
* On each linked duplicate customer page, a link to the parent is also available.

📌 **Important:** If any customers in the group have **future bookings**, one of them must become the **parent** during the merge.

### Performance Tips

* For large groups:
  * Perform **several subgroup operations** first.
  * Follow up with a **final group-level action**.
* You can manually **edit customer details** for more refined control before merging.
