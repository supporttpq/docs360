# Discounts/Supplements combination in Tourpaq

## Discounts/Supplements combinations in Tourpaq

### Overview

The **Discounts and Supplements** module allows each company to define and manage discounts and supplements for passengers. These can be general or specific, permanent or manual, and optionally linked to products (extras). The module supports applying rules based on age, trip duration, transport, room type, departure/booking dates, and other criteria.

### Purpose

This module provides a flexible system to:

* Automatically or manually apply discounts and supplements to passengers.
* Link discounts to extras, allowing automatic or optional selection in web bookings.
* Ensure pricing rules are consistent across different periods, passenger types, and booking conditions.
* Control availability based on destinations, resorts, hotels, transports, and room types.
* Support bonus codes and campaign discounts.

### Create a Discount/Supplement

Each discount/supplement is defined with the following information:

* **Category** – Assigned via the Assets Management Center.
* **General or Specific** – Determines the selection criteria.
* **Permanent or Manual** – Determines automatic application.
* **Price and Description** – Define cost or discount amount.
* **Linked to Extras** – Optional; allows discounts to be applied when a product is selected.
* **Automatic Selection** – Optional; selects linked extras automatically in Web Booking.

**Important:** Tourpaq does not reliably support multiple supplements from the same category in Web Booking.

### Combination rules <a href="#discounts-and-supplements-combinations-in-tourpaq" id="discounts-and-supplements-combinations-in-tourpaq"></a>

{% hint style="warning" %}
Please set them as you will see them here, as other combinations are not defined or supported in Tourpaq
{% endhint %}

**Specificate** + **Permanent** = **AUTOMATIC** (always on the booking, cannot be changed)

**Specificate** + **Manual** + **Bonus Code** = **Optional and/or Automatic** based on the bonus code.

### General versus Specific <a href="#general-versus-specific" id="general-versus-specific"></a>

#### General discounts/supplements

A general discount/supplement will be chosen manually for each passenger of a booking. It will be chosen from a range of discounts/supplements that must fulfill the following conditions:

* If any price is defined, the booking’s departure date must be in the interval departure start date and departure end date; if the booking start date and the booking end date are filled in for that price, the booking date must be in the defined interval
* If any filter is chosen(destination, resort or hotel), it must correspond to the booking’s destination, resort, or hotel
* It must be assigned to the booking’s agency Even if you define a general discount/supplement as "permanent", it will not be applied automatically(it must be specific + permanent in order to be applied automatically)

#### Specific discounts/supplements

A specific discount/supplement will define the following extra information(not available for a general discount/supplement)

* Price type( the possible values should be: normal, discount, group, manual, all of them)
* Age( the possible values should be: adult, child, infant, no importance)
* Trip duration( possible values: Interval 1, Interval 2, Interval 3, Interval 4, No importance)
* Transport( possible values: a certain transport or no transport)
* Type of room( is chosen from all the room types that have been inserted in the system for the current company, or it can be no room selected)
* Departure start date, departure end date
* Booking start date, booking end date

### Permanent versus Manual <a href="#permanent-versus-manual" id="permanent-versus-manual"></a>

#### Permanent discounts/supplements

A permanent discount/supplement will automatically be applied for a passenger and cannot be deleted. It will be applied if it fulfills the following conditions:

* It must be specific
* If the price type is chosen, it must match the type of price chosen for the passenger or it must have the value “No importance”
* If the age is chosen, it must match the gender of the passenger or it must have the value “No importance” or “Everyone”
* If the travel length is chosen it must match the interval period of the booking or it must have the value “No importance”
* If the room type is chosen it must match the room type of the passenger
* If the transport is chosen, it must match the transport of the booking
* The booking’s departure date must be in the interval Departure start date and Departure end date (if these dates are set)
* The booking’s creation date must be in the interval Booking start date and Booking end date (if these dates are set)
* If any price is defined in the Prices section, it must be a price defined for the booking’s creation date and departure date
* If at least one filter is chosen for destination, resort or hotel, the value of the filter must correspond to the booking’s destination, resort or hotel
* The discount/supplement must be associated to the booking’s agency

![!](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACQAAAAkCAYAAADhAJiYAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAAadEVYdFNvZnR3YXJlAFBhaW50Lk5FVCB2My41LjExR/NCNwAABUFJREFUWEe1WEtvW0UUvknaqkWlUEBdsa0EiAUSvwGxROIfwAoVAcqCPUhNHNsxdRALXqmglRAVoqgVlAYqBN0FNi1t7HttI7shrU1LHNtxkIgTH853zsz4+pmH8Uhf7tx758758p3HzNgjIu9+uUBXC2/QXPYJmkmPM7yRIro0RrGU9s/knqRvl1+jB+U/mQp53kq1QPPB0zTjT9A0D4iYgaMGbFl7U75HZzPPUImF8a7ceZ3ihkTMDB41YqlxijCJiPEG7qHYlZVT5CUyx5RI6lDXh/0Q8w/Tz39N0u9r83Szco5uVj+l29XP6VblLN2onqNfSm9TLFCjmFvARmdSB7rmiqYPOq8kM8fJw+RRebD72LldOU/NJnuc0aRN+N7dEzVom6831s8LiegSvhmnqcC4iElijqi54h0IAfHUEfLwYK+uqjXvKxkhpAAJ/os/8mCjuUrx9ISoInHChMQW3GUUAVyfCUaXJkCImTm2u0NlM89Gt9S4IdG0ZEwrN/IcI+YbGOOkQV+9ASJjIZUUiCMhhE6Y9U4o1BdUFm5NEOP+NunVPKbCxjWZFyoheOG6cCCDUGtOG9z7JHSr8hkT4NiBdWEAdUIK8TMEu4QCkzjN13iaFRG39bLVQWivuP73O9BDFQG06/po1x+8a8bDmBqEuzTIe8MRsox3q9LVe6+q4WZDjFtC1GSVDKnv777i4gZKwVXiMhM3vWy1uazz5SB8sfICGzVuUg7SV1Lav7D8ooyVWtSRWZ2wJIF9uezD3ElYNa1FpEWI6OPsSTNe3YVY6kdqaEKJ9CGXXSiE0rgQ2dTHNZE+bMaHCSGzzH0IQxMC/mkUjXHbjAu51beKxlUaP/Ybm/KdGJoQJihtLIoSLTc1WDWld2/jV1d7JKDFIMgwQsbD89n+vgn51a/ZtFFFeBhy3PzaVzJGqrJZOqL+2OhiCFhcTRjz6iY0JbTN7+KhseomKGWrdeudYmhCmPzH0qSYd7Jws8XyWnHS7SBEKVZH4okx3bZkKLoI7bUOYUP3ZfFltq1bDyHFsJl34e5LbtPXS5FODK0QMF94TnjYtiUxpO6bzz/fRWikhRGxkMw+wqY1oEUgk2F4Nsc7P1W9leYjJSS1hdepP9a/UzaGGJCr/9Dzm0EY3mVM5jRPkgwepp+Kb9Fvq7O0WH5P+rOZh3p+07kZC2N4hVDwsGBiIrOiwyWR9AHZN0t2wUViqHd1DmN4hbBhxyRm454MjtEcqxVeGtp3hEB/YkMTQi3BDjAZPOriCFmWq13i0+9jbcrYYI7wBr6fYm2E7LEWD5Gqg7IhDIzP1S4LGY1nrklchrL1y265cGM75oQdnDDkHRNECNgq7mGw3c2FP9oJs5mjUpntCtakf4UZjkOJ7BG3WwTEhoHciy1Wil3u7JpDZMhlfJjjl/aYMgjxpXE64x9lGpuqDv+RK9KfIZnW45RqCU0HfBLhviaAnu1xRTkRQuhANjtgJ8i4YIz89YtKAmykSG9TZv2ScVn3mmUBVexyBds2MxFjTiGJIxnUPxssENA42qAiB/VvmAbWtAYFtYtyPu8cb5WxkMKKKz/XPtvkfwKnW28uOCFFDnG0lxMsJpvyNXjxgwWKpDup7gAcHq0qUEv2Snw/lz1BHn6owgMnm/loEFwgmquct6CCf9C5QsaF+u3QHx+UiBZRFNqFO2+SVyqv0Ce5p2Si3cYQgBjBJHqv/6lVqD8RhbxnQvYetj/KPUvFSp7kJ72VtTwtLJ+i94PjPGl3dvzfQJaCfIRPLx/4j9MCe6m4tsxUyPsPEiJBxYwnODoAAAAASUVORK5CYII=) **Note:** Do not use a permanent and a manual item in the same supplement category. The system does not support this scenario. Create separate categories for manual or optional supplements.

#### Manual discounts/supplements <a href="#manual-discountsupplements" id="manual-discountsupplements"></a>

A manual discount/supplement will be manually chosen for a passenger; it can be either general or specific.

### Tabs <a href="#tabs" id="tabs"></a>

#### Overview

<div data-with-frame="true"><figure><img src="../.gitbook/assets/disc name.png" alt="Discount/Supplement General tabs"><figcaption></figcaption></figure></div>

* Discount or Suppl: choose between either discount or supplement behaviour
* General/Specified: choose between the general or specific behaviour
* Fixed/Manual: choose between manual or fixed behaviour
* Price type: choose between normal, discount, group or manual prices
* Age: choose the gender of the guest who will benefit from the discount or supplement
* Period/Trip length: choose the interval in which the discount or supplement is available
* Status: choose if anyone can see the disc/suppl in Tourpaq
* Currency: choose the currency of the price
* Category: choose the category of the disc/suppl
* Dept.date Start: set the departure dates from which the disc/suppl is available
* Dept date Stop: set the departure dates from which the disc/suppl is unavailable
* Bkg.date Start: set the booking dates from which the disc/suppl is available
* Bkg.date Stop: set the booking dates from which the disc/suppl is unavailable
* Room type: select the room that will receive the disc/suppl
* Tranport no: select the transport for which the disc/supple is available
* Price: set the price of the disc/suppl
* Supplier: select the supplier of the disc/suppl
* Family discount: set the disc/suppl to behave as a family discount. This discount applies only if the first passager has the age between age rage from the discount's price section. Otherwise, a warning that the first passager doesn't meet the requirements is showing and the booking's status is changed in "Error".
* Include in basic price: add the price of the supplement to the price of the room, while hiding it from the guest
*   Used for price adjust: if a discount/supplement is used for price adjustment it can not be removed by a user in WB

    <div data-with-frame="true"><figure><img src="../.gitbook/assets/alcpd.png" alt="Used for price adjust option"><figcaption></figcaption></figure></div>

The entities having this checkbox active will:

* support and always keep on the booking the price adjustment,
* if is included in the room price it also is invisible to the end customer
* by being manual it will allow for manual value setting in Office for each individual booking scenario because of the new checkbox, this supplement will not appear in the Web Booking Customer Center as an optional choice a user can drop/add.
* multiple such supplement/discounts can exist in the same time and the seller can choose which to use on the booking
* One way: choose if the disc/suppl is available for one way flights or charter
* Minimum required lenght: number of minimum days per trip for the disc/suppl to be available
* Maximum allowed lenght: number of maximum days per trip for the disc/suppl to be available
* Percent: doesn't work
* Gift card discount: set the discount to behave as a gift card
* Add one disc/room Web:
* Issue voucher: vouchers can be issued for the disc/suppl
* Available for first pass: only the first passenger in the booking will receive the discount/supplement
* Generic service: allows to change the name of the discount/supplement. This type of discount has to be General/Manual and it can be combined with a "Not Combine with disc." discount. Also, the name inserted when the discount is used on a booking will be shown on the ticket
* Linked to extras: allows the discount/supplement to be linked to a product; will be given only if the product is selected in a booking (not compatible with bonus code). This discount gives an entire extra price discount.
* Automatically select extras:
* On room list: will appear on the rooming list
* Only one book/person:
* Available for first passenger in room: only the first passenger in the room will receive the disc/suppl
* Don't display in Api:
*   Passengers no. to apply discount to: number of passengers in a booking that can benefit from the disc/suppl. If "Passengers no. to apply discount to" has a value, the discount applies to the first N passengers in the booking regardless of that checkbox.

    <figure><img src="../.gitbook/assets/03.09.2026_09.40.24_REC.png" alt=""><figcaption></figcaption></figure>
* Auto Select in Bkg Wnd:
* Not combine with disc: if checked, the disc/suppl will not allow any other disc/suppl in the booking
* Not combine with extra bed disc: if checked, the disc/suppl wil not allow the extra bed discount to be given, also this rule applies to child price(CH1 in pricelist). Discount will remove all extra beds from the booking even if it is applied to only one pax.
* Change Name Supplement: charges a fee when a customer changes a passenger name in the Customer Center. See [Charge a fee for passenger name changes](discounts-supplements.md#charge-a-fee-for-passenger-name-changes).

### Prices

Prices are defined for certain periods of time, periods that will consider the departure date of a booking. If defined here, this price will overrule the general price.

#### Navigation

`Extras Setup → Discounts / Supplements → Prices`

The price of a discount/supplement can be configured in 2 ways:

*   for all passengers

    <div data-with-frame="true"><figure><img src="../.gitbook/assets/image (808).png" alt="Price rule for all passengers"><figcaption></figcaption></figure></div>
*   for children/adults in the hotel

    <div data-with-frame="true"><figure><img src="../.gitbook/assets/image (809).png" alt="Price rule for children and adults from hotel"><figcaption></figcaption></figure></div>

{% hint style="warning" %}
You can never add a price for a discount/supplement for all passengers and for children/adults in the hotel at the same time.
{% endhint %}

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (810).png" alt="Discount/Supplement price rules"><figcaption></figcaption></figure></div>

#### Table overview

Each row defines a **price rule** for a discount or supplement, based on:

* Passenger type
* Age
* Travel dates
* Booking dates

#### Columns

**PASSENGER** - Defines which passenger type the rule applies to.

**Values:**

* **All** → Applies to all passengers (uses age interval)
* **Child age from hotel** → Applies only to children based on hotel age
  *   The child's age is set at the hotel: `Hotel Setup → Basic Setup → Additional settings`

      <div data-with-frame="true"><figure><img src="../.gitbook/assets/image (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt="Hotel additional settings for child age"><figcaption></figcaption></figure></div>
* **Adult age from hotel** → Applies only to adults based on hotel age

**Tooltip (Info Icon)**

> If a passenger type is specified, the discount/supplement applies only to that passenger type.\
> Child/Adult is determined using the hotel child price age (fallback: agency max child age).

***

**START AGE / END AGE -** Defines the age interval for the rule.

**Applies only when:** PASSENGER = **All**

**Ignored when:** PASSENGER = Child/Adult age from hotel

***

**DEPT. START DATE / DEPT. END DATE -** Defines the **departure (travel) period** when the rule is valid.

* DEPT. START DATE → First valid departure date
* DEPT. END DATE → Last valid departure date

***

**BKG. DATE FROM / BKG. DATE TO -** Defines the **booking period** when the rule can be applied.

* BKG. DATE FROM → First booking date. _Can be set up to 6 months in future. This allows you to plan Discounts/Supplements starting up to 6 months in the future._
* BKG. DATE TO → Last booking date

***

**PRICE** - Base selling price for the discount/supplement.

* Applied per rule
* Currency shown (e.g., EUR)

***

**PRICE L1 / L2 / L3 / L4 -** Prices for interval 1/2/3/4

Any value from these intervals will overwrite the general price. To avoid overwriting the price, just let the prices for intervals be empty (not 0).

***

**COST PRICE -** Internal cost value for the discount/supplement.

***

**COST L1 / L2 / L3 / L4 -** Cost per intervals

***

**PER DAY -** Defines if the price is applied **per day**.

**Values:**

* Enabled → Price applied for each stay day and will be placed as a total on the booking.
* Disabled → Price applied once

***

**DUD** (days until departure) – this will prevent the discount from being applied to a booking if the booking is created with the given number of days before the departure date.

***

**BP % (percent from basic price) -** sets the price as a percentage of the basic price. When BP% is selected, the price value cannot exceed 100.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (811).png" alt="Price rule fields"><figcaption></figcaption></figure></div>

***

**CD (created date) -** date when the price was created

***

**CONTRACT** - Defines which contract the price rule belongs to.

***

#### Actions

* ✏️ Edit → Modify price row
* 🗑 Delete → Remove price row

{% hint style="warning" %}
When the Per Day checkbox is selected, BP% is automatically unavailable. You cannot have both options selected at the same time because if they were selected, at some point, it is possible that the discount would be higher than the initial price, and the booking to which the discount is applied would have a negative price.
{% endhint %}

#### How it works

A price rule is applied only if **all conditions match**:

1. Passenger type matches (PASSENGER)
2. Age matches (if applicable)
3. Travel date is within DEPT range
4. Booking date is within the BKG range

#### Example

PASSENGER = All

* Age: 31–120
* Price: 4000 EUR
* Applies broadly using age filtering

***

#### Adult age from hotel

* Price: 50 DKK
* Applies only to:
  * Passengers classified as **Adult**
  * Based on the hotel child's age

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (10).png" alt="Adult age from hotel price rule"><figcaption></figcaption></figure></div>

***

#### Child age from hotel

* Price: 2000 EUR
* Applies only to:
  * Passengers classified as **Child**

### Apply discounts/supplements in bookings

1. **If the discount/supplement is set as Manual** and the Price is set for Adult in the hotel and Child from the hotel, the discount/supplement will be added manually to the booking like this

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (1) (1) (1) (1) (1) (1).png" alt="Manual discount or supplement on a booking"><figcaption></figcaption></figure></div>

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (2) (1) (1) (1) (1).png" alt="Booking with manual discount or supplement"><figcaption></figcaption></figure></div>

*   on the booking page, after assigning passengers, click on "Show/Hide all Disc/Suppl -> Add Disc/Suppl.

    <div data-with-frame="true"><figure><img src="../.gitbook/assets/image (3) (1) (1) (1) (1).png" alt="Show Hide all Disc Suppl control"><figcaption></figcaption></figure></div>
*   A new page opens where you can add all the discounts/supplements available for the booking.

    <div data-with-frame="true"><figure><img src="../.gitbook/assets/image (4) (1) (1) (1).png" alt="Add discount or supplement page"><figcaption></figcaption></figure></div>
*   Select the discount/supplement. If a discount has a defined price for both children in the hotel and adults in the hotel, the same discount will appear on this page, but twice, specific to each type of passenger (child/adult).

    <div data-with-frame="true"><figure><img src="../.gitbook/assets/image (5) (1) (1).png" alt="Available discounts and supplements"><figcaption></figcaption></figure></div>

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (6) (1).png" alt="Selected manual discount or supplement"><figcaption></figcaption></figure></div>

2. **If the discount/supplement is set to Automatic,** the discount/supplement will be added automatically to the booking, like this

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (1) (1) (1) (1).png" alt="Automatic discount or supplement on a booking"><figcaption></figcaption></figure></div>

*   on the booking page, after assigning passengers, click on "Show/Hide all Disc/Suppl and you will see that the discount/supplement is already added to the booking

    <div data-with-frame="true"><figure><img src="../.gitbook/assets/image (1) (1) (1) (1) (1).png" alt="Automatic discount or supplement in booking details"><figcaption></figcaption></figure></div>
*   All Automatic discounts will not appear selectable in the add discount/supplement window, as they are already assigned to the booking.

    <div data-with-frame="true"><figure><img src="../.gitbook/assets/image (8).png" alt="Add discount or supplement window"><figcaption></figcaption></figure></div>

{% hint style="warning" %}
When the discount/supplement is set to be applied automatically, and the Rounding rule is set on the category, the discount/supplement rounding rule will be applied. The discount will be rounded down, and the supplement will be rounded up.
{% endhint %}

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (2) (1) (1) (1).png" alt="Discount and supplement rounding rule"><figcaption></figcaption></figure></div>

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (9).png" alt="Discount and supplement booking values"><figcaption></figcaption></figure></div>

If, at some point, something changes in the booking that may influence the discount/supplement price (Ex, a passenger's age changes), for the price to be automatically updated in the booking, we must use (uncheck) the "Keep automatic discount prices" checkbox, and resave the passengers. After resaving, the system automatically recalculates the new discount/supplement price.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (3) (1) (1) (1).png" alt="Keep automatic discount prices option"><figcaption></figcaption></figure></div>

When a discount/supplement is part of a campaign, to apply it to a booking, insert the campaign code in the "Disc/Suppl Bonus Code" field when the booking is in Edit passenger. After entering the code, click Save Passengers, and the discount will be applied to the booking.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (4) (1) (1).png" alt="Disc Suppl Bonus Code field"><figcaption></figcaption></figure></div>

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (5) (1).png" alt="Save Passengers control"><figcaption></figcaption></figure></div>

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (6).png" alt="Campaign discount applied to booking"><figcaption></figcaption></figure></div>

### Charge a fee for passenger name changes

Use a Change Name Supplement to charge a fee when a customer changes a passenger name in the Customer Center.

* When the customer opens a passenger for editing, the Customer Center shows the fee.
* When the customer saves a changed first or last name, Tourpaq adds the supplement to that passenger with quantity 1. Each further name change for the same passenger adds 1 to the quantity.
* Tourpaq charges no fee for other changes, such as gender, for infants, or for name changes made in Tourpaq Office.
* The supplement doesn't appear in the list of supplements you can add to a booking.

The customer sees this message before changing the name:

<figure><img src="../.gitbook/assets/customer-center-name-change-alert.png" alt="Customer Center message, in Danish, saying that a name change costs an additional 500 DKK."><figcaption><p>The message with the fee in the Customer Center.</p></figcaption></figure>

After the customer saves the change, the fee shows on the passenger, and the totals update. With the code `CNS`, this happens right away, without a reload:

<figure><img src="../.gitbook/assets/customer-center-name-change-fee-on-booking (1).png" alt="Customer Center booking overview with a Name change supplement line of DKK 1,500 for the first passenger and DKK 500 for the second, the updated extras total of DKK 2,000, and the booking total of DKK 17,798."><figcaption><p>The name change fee per passenger and the updated totals in the Customer Center.</p></figcaption></figure>

The ticket lists the fee on each passenger who changed a name, as a **Name change** line. The amount is the fee multiplied by the number of name changes. An infant has no fee line.

<figure><img src="../.gitbook/assets/ticket-name-change-fee.png" alt="Ticket specification with a Name change line of 1,500 for the first passenger and 500 for the second. The infant has no Name change line."><figcaption><p>The Name change fee per passenger on the ticket.</p></figcaption></figure>

To set up the supplement:

1. Set **Discount or Suppl.** to **Supplement**, **General/Specified** to **General**, and **Fixed/Manual** to **Manual**. Tourpaq never charges a **Permanent** supplement.
2. In **Code**, enter `CNS` in capital letters. This ensures that the Customer Center shows the fee and the new total instantly after the customer saves the name change. If you use another code, the fee shows only after the customer reloads the page.
3. In **Settings**, tick **Change Name Supplement**.
4. In **Price**, enter the fee. Or add a price row on the **Prices** tab, with a departure period and a booking period that cover the booking, and ages that cover every passenger (for example, 0 to 120).
5. In **Brands**, set the brand to **Internet sale** or **For sale+Internet sale**. Tourpaq charges the fee only in the Customer Center.
6. Leave **One-way (only)** cleared for round trips. For one-way bookings, create a second supplement with this box ticked.
7. Leave **Price Type**, **Age**, **Period/Trip Length**, and the minimum and maximum trip length empty. If you set them, they must match the booking, or Tourpaq charges no fee.

<figure><img src="../.gitbook/assets/change-name-supplement-setting.png" alt="Settings panel of a supplement with Change Name Supplement ticked. Family Discount and Linked To Extras are locked."><figcaption><p>The Change Name Supplement setting in the Settings panel.</p></figcaption></figure>

If the code isn't `CNS`, Office saves the supplement and shows this warning:

<figure><img src="../.gitbook/assets/office-code-warning.png" alt="Edit Discount/Supplement page after saving a supplement with the code cns in lowercase. A warning says that Change Name Supplement is ticked and the correct Code is CNS."><figcaption><p>The warning in Office when the code isn't CNS.</p></figcaption></figure>

{% hint style="info" %}
The customer is charged only if the customer can change names. See [Name change rule](../transport/transport/transport-creation/name-change-rule.md).
{% endhint %}

***

### Stop Sale Intervals

Any discount/supplement can be removed from the sell by creating a stop-sale interval for it. To do that, just go to Stop sale interval tab.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (7) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (2).png" alt="Stop sale interval tab"><figcaption></figcaption></figure></div>

* Click new interval
* Set the start date and stop date for the interval in which the discount cannot be sold.
* Click on save.

The stop sale will run for each date and reduce the number of discounts/supplements available.

#### Filters

A discount/supplement could be universally available, or it could be available for certain destinations, resorts, hotels or room hotels. If at least on filter is chosen, it will be available only for the bookings that have the chosen destination, resort or hotel.

![!](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACQAAAAkCAYAAADhAJiYAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAAadEVYdFNvZnR3YXJlAFBhaW50Lk5FVCB2My41LjExR/NCNwAABUFJREFUWEe1WEtvW0UUvknaqkWlUEBdsa0EiAUSvwGxROIfwAoVAcqCPUhNHNsxdRALXqmglRAVoqgVlAYqBN0FNi1t7HttI7shrU1LHNtxkIgTH853zsz4+pmH8Uhf7tx758758p3HzNgjIu9+uUBXC2/QXPYJmkmPM7yRIro0RrGU9s/knqRvl1+jB+U/mQp53kq1QPPB0zTjT9A0D4iYgaMGbFl7U75HZzPPUImF8a7ceZ3ihkTMDB41YqlxijCJiPEG7qHYlZVT5CUyx5RI6lDXh/0Q8w/Tz39N0u9r83Szco5uVj+l29XP6VblLN2onqNfSm9TLFCjmFvARmdSB7rmiqYPOq8kM8fJw+RRebD72LldOU/NJnuc0aRN+N7dEzVom6831s8LiegSvhmnqcC4iElijqi54h0IAfHUEfLwYK+uqjXvKxkhpAAJ/os/8mCjuUrx9ISoInHChMQW3GUUAVyfCUaXJkCImTm2u0NlM89Gt9S4IdG0ZEwrN/IcI+YbGOOkQV+9ASJjIZUUiCMhhE6Y9U4o1BdUFm5NEOP+NunVPKbCxjWZFyoheOG6cCCDUGtOG9z7JHSr8hkT4NiBdWEAdUIK8TMEu4QCkzjN13iaFRG39bLVQWivuP73O9BDFQG06/po1x+8a8bDmBqEuzTIe8MRsox3q9LVe6+q4WZDjFtC1GSVDKnv777i4gZKwVXiMhM3vWy1uazz5SB8sfICGzVuUg7SV1Lav7D8ooyVWtSRWZ2wJIF9uezD3ElYNa1FpEWI6OPsSTNe3YVY6kdqaEKJ9CGXXSiE0rgQ2dTHNZE+bMaHCSGzzH0IQxMC/mkUjXHbjAu51beKxlUaP/Ybm/KdGJoQJihtLIoSLTc1WDWld2/jV1d7JKDFIMgwQsbD89n+vgn51a/ZtFFFeBhy3PzaVzJGqrJZOqL+2OhiCFhcTRjz6iY0JbTN7+KhseomKGWrdeudYmhCmPzH0qSYd7Jws8XyWnHS7SBEKVZH4okx3bZkKLoI7bUOYUP3ZfFltq1bDyHFsJl34e5LbtPXS5FODK0QMF94TnjYtiUxpO6bzz/fRWikhRGxkMw+wqY1oEUgk2F4Nsc7P1W9leYjJSS1hdepP9a/UzaGGJCr/9Dzm0EY3mVM5jRPkgwepp+Kb9Fvq7O0WH5P+rOZh3p+07kZC2N4hVDwsGBiIrOiwyWR9AHZN0t2wUViqHd1DmN4hbBhxyRm454MjtEcqxVeGtp3hEB/YkMTQi3BDjAZPOriCFmWq13i0+9jbcrYYI7wBr6fYm2E7LEWD5Gqg7IhDIzP1S4LGY1nrklchrL1y265cGM75oQdnDDkHRNECNgq7mGw3c2FP9oJs5mjUpntCtakf4UZjkOJ7BG3WwTEhoHciy1Wil3u7JpDZMhlfJjjl/aYMgjxpXE64x9lGpuqDv+RK9KfIZnW45RqCU0HfBLhviaAnu1xRTkRQuhANjtgJ8i4YIz89YtKAmykSG9TZv2ScVn3mmUBVexyBds2MxFjTiGJIxnUPxssENA42qAiB/VvmAbWtAYFtYtyPu8cb5WxkMKKKz/XPtvkfwKnW28uOCFFDnG0lxMsJpvyNXjxgwWKpDup7gAcHq0qUEv2Snw/lz1BHn6owgMnm/loEFwgmquct6CCf9C5QsaF+u3QHx+UiBZRFNqFO2+SVyqv0Ce5p2Si3cYQgBjBJHqv/6lVqD8RhbxnQvYetj/KPUvFSp7kJ72VtTwtLJ+i94PjPGl3dvzfQJaCfIRPLx/4j9MCe6m4tsxUyPsPEiJBxYwnODoAAAAASUVORK5CYII=) **!Please note!**

* giftcard codes combined with room filters on the discount will work if the booking contains **at least** one room type that is set as filter/resource on the discount. The discount will be given to the first passenger, regardless of the room he is accomodated is or not a resource for the discount.
* a booking will HOLD its optional supplements regardless of their eligibility status being changed meanwhile. A booking ubdate will not remove optional supplements by it's own. The automatic ones will get removed.

#### Resources

In the discount/supplement general window, go to Resources tab.

The tab has a box for each resource type: arrivals, resorts, hotels, transport modes, transport types, transports, rooms, real transports, and hotel categories. Click **Edit** next to a box to choose the values. Resources apply to both discounts and supplements.

<figure><img src="../.gitbook/assets/ds-resources-transport.png" alt="Resources tab of a discount/supplement with the Transport Modes and Transport Types boxes above Transports"><figcaption><p>The Transport Modes and Transport Types boxes on the Resources tab of a discount/supplement.</p></figcaption></figure>

Resources are used to limit the availability of discounts/supplements to the selected entities.

* Destinations will limit the availability of the discount/supplement to the selected destinations.
* Resorts will limit the availability of the discount/supplement to the selected resorts.
* Hotels will limit the availability of the discount/supplement to the selected hotels
* Transport Modes will limit the availability of the discount/supplement to the selected transport modes, such as **FLY** or **BUS**.
* Transport Types will limit the availability of the discount/supplement to the selected transport types:
  * **Charter Transports**
  * **Dynamic Transports**
  * **Sys-real Transports**
  * **System Transports**
* Transports will limit the availability of the discount/supplement to the selected transports.
* Rooms will limit the availability of the discount/supplement to the selected rooms from the selected hotels. There are two boxes: first containing the hotels and the second containing rooms. Rooms will not appear unless a hotel is selected.
* Real Transport will limit the availability of the discount/supplement to the selected transports.
* Hotel Categories will limit the availability of the discount/supplement to the selected hotel category

To give a discount on every transport of one type, select the type instead of listing each transport. For example, select **System Transports** to cover all system transports, regardless of destination. In each list, **Select all** selects every value.

Every resource has a **Use as Excluded** checkbox. When you select it, the discount/supplement is available for everything except the selected values. It works only when you select at least one value for the resource.

The limit number of resources that can be added is 100. If the number of resources of the same type exceeds this number, a warning message will appear at the bottom of the page.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1)  (27).png" alt="Resource limit warning message"><figcaption></figcaption></figure></div>

**Workarounds**

It is recommended to analyze whether the configuration can be optimized before applying the change. The following workarounds can help reduce the number of resources and improve performance:

* **Review unnecessary resources:** Check if some of the resources included in the filter are not actually needed. Remember that filtering is used to _restrict_ what matches.
  * If there are **no hotels** listed in the resources, then **all hotels match**, meaning there is effectively no limitation.
  * The same principle applies to other resource types (e.g., transports, resorts).
* **Use as Excluded:** Selecting this checkbox specifies that there is _no match_ for the listed resources. In some cases, it is more efficient to exclude a few items than to include many.
* **Filter on a higher level:** Sometimes filtering can be done more efficiently at another level. For example, specifying a **number of arrivals** can be simpler and faster than defining filters for many individual resorts.
* For RR discounts/supplements, the limitation has been removed.

A booking must match every resource that has selected values.

After all these are set, click on save resources.

#### Photos

On the Discount/Supplement General window, go to Photos tab:

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (17) (1) (1) (1).png" alt="Discount/Supplement Photos tab"><figcaption></figcaption></figure></div>

* Click on Add picture,
* Click on browse,
* Select which photo you want to add,
* Click open
* Insert the title for the picture you're adding,
* Click on save button.

We can add other pictures by repeating the previous process. We can add more pictures for the same product.

* Choose which of the added photos is the main photo, by clicking Main photo. Main photo is the photo that will be displayed for the discount/supplement. All the photos will be shown on the website.
* To remove images, just click delete.

#### Links

For a discount/supplement (set as Specified/Permanent) to be linked to a product, the extra will be chosen from this section. For this tab to be active, the "link to extras" checkbox must be selected in the general tab. This feature allows giving a product free of charge to the customers.

There are two scenarios to use this feature:

* First, if a discount is linked to a product, when the product is manually chosen for a certain passenger or automatically applied by the system (because of the option Automatically select extras (Web Booking), then a discount is automatically applied to that passenger. The value of the discount is the price of the product.
* Second, Tourpaq also supports giving a free product for a specific timeframe, without having it set as automatically to the customers. This can be obtained by having the discount permanent and linked to the product, but also set the discount as “Automatically select extras (in Web Booking)”. The product will be selected automatically in the offer even if the product is not set as automatically applicable.

Other destinations or booking dates outside the discount setting will not have the product auto selected or free of charge.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (18) (1) (1) (1).png" alt="Discount/Supplement Links tab"><figcaption></figcaption></figure></div>

Go to links tab.

* Click on categories dropdown. For example, the Golf type of products is chosen for the filter, the golf extras will be displayed
* Choose the extra to link the discount/supplement to
* Click on save products.

Click save to have the link between the product and the discount/supplement

#### Brands

In Discount/supplement general window, go to Brands tab and choose the brand that will sale the discount/supplement.

* Default setting is Not assigned. At this stage the discount/supplement cannot be sold.
* For sale allows the discount/supplement to be selected only in Tourpaq office environment by seller and admin users when making or editing a booking.
* Internet sale allows the discount/supplement to be selected when making a booking from the website and also when editing the booking in customer center.
* For sale and internet sale, combines both options.

#### Bonus code

A coded discount or bonus code discount is a discount given to guests during a campaign when they use a certain code during the booking process.

A bonus code is a text code that allows a visitor to book a trip with a certain discount as a campaign action. The text chosen for the bonus code has to be longer than 4 (including) characters and shorter than 20 (including) but NOT 12 characters. The 12 character lenght is reserved for giftcard codes that can be added in the Web Booking through the same field - this lenght rule is needed to differentiate between the two code types.

Tourpaq system allows multiple discounts to use the same bonus code. If all discounts are available they will all be applied by using the bonus code. The discounts can also be set as not combinable with other discounts, this would lead in applying only the most advantageous discount for the current booking (not per passenger but on the entire booking).

<div data-with-frame="true"><figure><img src="../.gitbook/assets/bonus code.png" alt="Bonus code discount settings"><figcaption></figcaption></figure></div>

To set a coded discount, first set the code name, name, list text and bonus code name. The text chosen for the bonus code has to be between 4 and 20 characters long

General settings for a bonus code discount to perform as required are:

* discount
* specificate
* manual.

Click insert.

Click on brands and assign the discount to a brand. and click save.

Back to general settings and click save again.
