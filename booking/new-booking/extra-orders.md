---
description: >-
  See and order every Extra Order on a booking, such as excursions, wherever it
  was ordered. Check payment, open order details, change or remove orders paid
  via the booking, handle refunds and review se
---

# Extra Orders

<figure><img src="../../.gitbook/assets/extra-orders-tab-badge.png" alt="Extra Orders tab of a booking with a badge showing two active Extra Orders and a table with three orders: one paid in cash, one removed, and one partly removed, with the blue Book button top right"><figcaption><p>Extra Orders tab. The badge on the tab counts the active Extra Orders. The blue Book button opens the list of excursions the booking can order.</p></figcaption></figure>

### **Overview**

The **Extra Orders** tab in **Tourpaq Office** shows every Extra Order connected to a booking, for example excursions, no matter when or where it was ordered: before departure through WebBooking (paid with the booking), at the destination in the Guide App or Guest App, or from this tab with Book. A badge on the tab shows the number of active Extra Orders as soon as the booking opens, and is not shown when there are none. Point to the badge to see the count. The same view also includes **Service Cases**, where you can review support cases linked to the booking.

Use this page when you need to:

* Review which Extra Orders the booking has, both those ordered before departure and those ordered at the destination.
* Check payment references and confirmation status.
* Open order details and handle refunds.
* Add an Extra Order to the booking total, or lower or remove one that is paid via the booking.
* See related service cases raised for the same booking.

***

### **Purpose**

* Purchase **excursions (Extra Orders)** directly from the booking page (office/back-office).
* Track additional payments or services related to a booking.
* Monitor service-related issues or requests raised by customers.
* Support cancellation and refund workflows (depending on permissions and payment method).
* Provide a single overview for back-office users (e.g., support, accounting, agents).

***

### **Preconditions**

* You must have access to the **Booking details** view and the **Extra Orders** tab.
* Administrators, Brand Managers, and Sales users see the tab and can book, change, and remove Extra Orders. Support users see the tab but can't book or change. Other users see the tab only when the booking has an Extra Order or a service case.
* Save the booking before you book or change an Extra Order. Tourpaq shows "Save the booking first." when the booking has unsaved changes.
* At least one **extra order** or **service case** must exist for data to be shown.
* At least one guide must be assigned to the resort on the booking.
* The extra used for the extra order must have the resort on the booking assigned in the resource table.
* Refund handling requires that transactions are processed through an integrated **payment system** and that your user has the required permissions.
* The Extra is assigned to the brand of the booking with an option that includes **Guide sale** — see [Extras](../../extras-setup/extras-general-page/extras "relative-link").
* The Extra uses **Manual** or **Generic** allotment, and has allotment on a date within the stay — see [Allotments](../../extras-setup/extras-general-page/allotments "relative-link").

***

### **Instructions**

#### **Viewing and managing Extra Orders**

1. Open the relevant booking.
2. Go to the **Extra Orders** tab.
3. Review the list:
   * Each row represents a single **extra order**.
4. Click **>** at the start of a row to see the lines of the order. The **>** changes to **v** while the lines are open. Click **>** in the header to open or close every row.
5. For an order that is not paid via the booking, click **View Refunds** to review existing refunds or initiate a refund (if available).
6. For an order paid via the booking, click **Edit** to lower or remove it. See [Change or remove an Extra Order](extra-orders.md#change-or-remove-an-extra-order).
7. Click the blue **Book** button above the table to order an excursion for the booking. The **Search Extra Orders** window lists every excursion with **Category Type as Tours**, allotment during the stay, with **Allotment Date**, **Name**, **Allotments** (booked / total), **Adult Price**, **Child Price** and **Currency**. Click **Book** on a line to order it. Excursions with **Manual** and **Generic** allotment are both listed. See [Book an Extra Order](extra-orders.md#book-an-extra-order).

<figure><img src="https://1539646852-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FZCqO8EQ5P5Mioq1zbQAc%2Fuploads%2FuOGcQKGl5HQxJTKcIZAC%2Fimage.png?alt=media&#x26;token=cd44fe5b-e14b-472b-a038-c80b6c867224" alt="Search Extra Orders window listing excursions by allotment date with booked and total allotment, adult and child prices in DKK and a Book button per line"><figcaption><p>Search Extra Orders window. The Book button on each line orders that excursion.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/extra-orders-expanded.png" alt="Extra Orders list with every row opened to show the lines of the order: product code, trip name, adult and child price, date, and the number of adults and children"><figcaption><p>Extra Orders list with the lines of each order opened. The line of the removed order is highlighted.</p></figcaption></figure>

A line under the table tells the users who can edit orders that only orders paid via the booking can be changed or removed here until the excursion starts. All other orders are canceled by the guides in the Guide App, or in **Extras > Booked Extras**.

{% hint style="info" %}
If you cannot see **Book**, your user role does not have permission. **View Refunds** is not shown for orders paid via the booking, and **Edit** is shown only for those orders.
{% endhint %}

{% hint style="info" %}
An Extra Order created from WebBooking before departure, or added with the **Booking** payment type, is paid with the booking. It shows **Booking** in **PAID VIA**, no **PAYMENT ORDER ID**, and **ROOM NO.** shows `Not reserved yet`. If it is cancelled, the amount appears as a negative balance in [Balance Administration](../../balance-administration "relative-link") rather than as a refund.
{% endhint %}

#### **Book an Extra Order**

Add an excursion to the booking from the **Extra Orders** tab, and choose whether the guest pays now or with the booking.

1. On the **Extra Orders** tab, click **Book**.
2. In the **Search Extra Orders** window, click **Book** on the excursion line.
3. In the **Book Extra Order** window, enter the number of **Adults** and **Children**. **Total Price** shows the price. Tourpaq fills in the customer and contact details from the booking.
4. In **Payment Type**, choose how the guest pays:
   * **Booking** (the default): Tourpaq adds the price to the booking total. No payment is taken now, and **Fee** isn't shown. **Room No** can stay empty. The order then shows `Not reserved yet`.
   * **Cash**, **Card**, or **Agent Machine**: the guest pays directly, and **Fee** is shown.
5. Click **Add to booking** (for **Booking**) or **Pay** (for the other payment types).

<figure><img src="../../.gitbook/assets/book-extra-order-booking.png" alt="Book Extra Order window with the payment type Booking, the note that the price is added to the booking total and no payment is taken now, two adults, one child, and a total price of 1250 DKK"><figcaption><p>Book Extra Order window with the payment type <strong>Booking</strong>.</p></figcaption></figure>

Tourpaq shows "Extra order added to the booking." and reloads the booking with the new total. The order shows **Booking** in **PAID VIA**, with an **Edit** button. If the order is saved but the booking total can't be updated, Tourpaq shows the warning "The extra order is saved, but the booking total could not be updated." instead.

{% hint style="info" %}
After the stay has started, **Booking** is not offered. **Cash** is selected, and the window shows "Adding to the booking is not possible after departure."
{% endhint %}

#### **Change or remove an Extra Order**

You can lower or remove an Extra Order that is paid via the booking until the excursion starts. **Edit** is not shown when the booking is opened read-only, and Support users can't use it.

1. On the **Extra Orders** tab, click **Edit** on the order.
2. In the **Edit Extra Order** window, lower **Adults No.** or **Childs No.** for the excursion, or click **Remove the whole order**. You can only lower the numbers. To add people, book a new order.
3. In **Reason**, choose a reason. If you choose **Other**, type the reason in **Type Reason**.
4. Check **Booking total**. It shows the amount that comes off the booking total.
5. Click **Save changes**. When you remove the whole order, the button reads **Remove order**. Click **Back** to close the window without saving.

<figure><img src="../../.gitbook/assets/edit-extra-order.png" alt="Edit Extra Order window with one adult and no children left, the booking total going down by 750 DKK, and the reason Sickness chosen"><figcaption><p>Edit Extra Order window. <strong>Booking total</strong> shows how much the booking total goes down.</p></figcaption></figure>

If something is missing, Tourpaq shows a warning and keeps the window open:

| Warning                                              | Cause                                                                                |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------ |
| "Adults and children can only be lowered."           | A number is empty, is not a whole number, or is higher than the number on the order. |
| "Lower the adults or children, or remove the order." | No number was lowered.                                                               |
| "Please choose a reason."                            | No reason is chosen, or **Other** is chosen and **Type Reason** is empty.            |

Tourpaq takes the people off the order and releases their places on the excursion, takes the amount off the booking total, and shows the order as **Partly removed** or **Removed**, with the reason under the status. It then reloads the booking and shows a message with the order number and the amount, for example "Extra order 1234 changed. 750 DKK taken off the booking total." When you remove the whole order, the message says "removed" instead of "changed". If the order is changed but the booking total can't be updated, Tourpaq shows the warning "The extra order is saved, but the booking total could not be updated." instead. If the booking is already paid, refund the guest through the booking as usual.

The booking **History** tab records when an order paid via the booking is added, changed, or removed, with the user who did it. It also records it when the guest changes the order on the My Booking page, or a guide changes it in the Guide App.

<figure><img src="../../.gitbook/assets/booking-history-extra-orders.png" alt="Booking History tab with the lines Extra order added, Extra order changed, and Extra order removed, each with the old and new value"><figcaption><p>History lines of an Extra Order. Only orders paid via the booking are recorded.</p></figcaption></figure>

#### **Viewing Service Cases**

1. Scroll to the **Service Cases** section (below Extra Orders).
2. Review any service cases linked to the booking.

Service Cases are typically used to document and track follow-ups such as customer complaints, service requests, missing information, or other booking-related issues.

**Cancelling an Extra**

When an Extra is cancelled, what happens depends on the payment flow the Extra was booked with.

| Payment flow                                | How the Extra is booked and paid                                                                                                                                                                        | What happens on cancellation                                                                                                                                                                                  |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Extra Order**                             | Ordered in the Guide App or Guest App and paid with the Extra Order.                                                                                                                                    | Cancelled in the same way as today: the guide cancels the order from the **Booked** tab in the Guide App and can refund the guest.                                                                            |
| **Pre-booked Extra** (booking payment flow) | Added to the booking and paid with the booking.                                                                                                                                                         | The Extra is removed from the booking. The difference is shown as a negative balance for the booking in [**Balance Administration**](../../balance-administration "relative-link").                           |
| **OneHome (WebBooking)**                    | The Booking API inserts the product as an Extra Order. The price is added to the booking total, and no payment is assigned to the Extra Order, the same way as for bookings created from the Guide App. | The guide can cancel the Extra from the Guide App. The amount is shown as a negative balance for the booking, not as an Extra Order refund.                                                                   |
| **Booking (Tourpaq Office)**                | Added with **Book** and the payment type **Booking**. The price is added to the booking total, and no payment is assigned to the Extra Order.                                                           | You can lower or remove the order on the **Extra Orders** tab until the excursion starts, or the guide can cancel it in the Guide App. The amount comes off the booking total, and no refund payment is made. |

Because Extras booked through OneHome are stored as Extra Orders:

* The product is included in the export used by the Guide App.
* Guides can still cancel the Extra from the Guide App.
* When a pre-booked Extra is cancelled from the Guide App, the amount appears as a negative balance for the booking instead of being added to the Extra Order refund.

When you cancel the whole booking, Tourpaq cancels its Extra Orders too. Orders paid via the booking are removed without a separate refund, because the refund of the booking covers them. Orders paid directly are refunded as before.

***

### **Field Descriptions**

#### **Extra Orders section**

| Field                | Description                                                                                                                                                                                                                                                                                                    |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **>**                | Opens or closes the lines of the order. The **>** in the header opens or closes all rows.                                                                                                                                                                                                                      |
| **EXTRA ORDER NO**   | Unique identifier for the extra service order.                                                                                                                                                                                                                                                                 |
| **HOTEL NAME**       | Name of the hotel where the extra service was booked.                                                                                                                                                                                                                                                          |
| **CREATE DATE**      | Date and time when the extra order was created.                                                                                                                                                                                                                                                                |
| **TOTAL PRICE**      | Total price of the extra order (including any fees).                                                                                                                                                                                                                                                           |
| **CARD FEE**         | Additional fee applied for card transactions (if applicable). Shows – for an order paid via the booking.                                                                                                                                                                                                       |
| **PAYMENT ORDER ID** | Internal reference ID for the payment/order in the payment flow. Shows – for an order paid via the booking.                                                                                                                                                                                                    |
| **TRANSACTION CODE** | Payment provider/banking reference code.                                                                                                                                                                                                                                                                       |
| **PAID VIA**         | How the guest pays. **Booking** means the price is part of the booking total. Otherwise it shows the way the guest paid directly (**Cash**, **Card**, **Agent Machine**, or **Paid From Home**), with the payment method code under it. Point to the value for an explanation.                                 |
| **ROOM NO.**         | Room number associated with the extra order (if applicable).                                                                                                                                                                                                                                                   |
| **STATUS**           | **Active**, **Partly removed** or **Removed** for an order paid via the booking, **Partly cancelled** or **Cancelled** for an order paid directly, or **Not paid** (in bold) when the payment was never completed and the order is not active. The reason for a change or cancellation shows under the status. |
| **SOLD BY**          | Username of the user who created the order.                                                                                                                                                                                                                                                                    |
| **VIEW REFUNDS**     | Opens the refund view for the order (if supported). Not shown for an order paid via the booking.                                                                                                                                                                                                               |
| **Edit**             | Opens the window to lower or remove an order paid via the booking. Shown for an active order until its first excursion starts, to Administrator, Brand Manager, and Sales users when the booking isn't opened read-only.                                                                                       |

Opening an order shows its lines with these columns:

| Field            | Description                            |
| ---------------- | -------------------------------------- |
| **PRODUCT CODE** | Code of the Extra.                     |
| **TRIP NAME**    | Name of the excursion.                 |
| **PRICE ADULT**  | Price for one adult.                   |
| **PRICE CHILD**  | Price for one child.                   |
| **DATE**         | Date and time of the excursion.        |
| **ADULTS NO.**   | Number of adults still on the order.   |
| **CHILDS NO.**   | Number of children still on the order. |

{% hint style="warning" %}
A **cancelled** order is not necessarily the same as a **refunded** order. Always use **View Refunds** (and/or the payment reference fields) to verify whether money has been returned.
{% endhint %}

#### **Service Cases section**

The Service Cases table layout can vary by setup, but commonly includes:

* **Customer** (name or contact reference)
* **Hotel**
* **Reason / category**
* **Description**
* **Room number** (if relevant)
* **Created date** (and sometimes status/owner)
