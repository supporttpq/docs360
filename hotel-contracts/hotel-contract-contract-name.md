# Hotel contract - Contract Name

### Overview

The **Contract Name** page is where you create and maintain a hotel contract. You define contract terms, validity periods, pricing rules, and any extra costs.

### What you configure here

Use this page to define:

* General hotel and contract information
* Room definitions (via the **Rooms** tab)
* Contract periods and seasonal pricing (via the **Periods** tab)
* Supplements and discounts
* Additional costs and services

### Preconditions

Before you create or edit a contract:

* The hotel and supplier already exist, or you create them during this flow.
* The user must have editing rights.
* You have key contract details ready (creditor, contract type, payment terms, and validity dates).

### Screenshot

<figure><img src="../.gitbook/assets/hotel-contract-general-tab.png" alt="The General tab of a hotel contract. The Hotel panel is on the left. The Contract panel on the right shows Name, Contract period with From and To dates, Contract type, Creditor, Automatic Billing, Payment terms set to 7 days from invoice, Discount (%), and the child age ranges."><figcaption><p>The General tab. The Contract panel has the Payment terms and Discount (%) fields.</p></figcaption></figure>

***

### Tabs available

* **General**: Hotel and contract information (default tab).
* **Rooms** and **Periods**: Define room types and contract periods.
* Other tabs (for example `Board Supplements`, `Extra Beds`, `Early Booking`, `Stay & Pay`) let you configure rules in detail.

***

### General tab

The General tab is split into a left panel (**Hotel**) and a right panel (**Contract**).

#### Hotel section (left panel)

* **Hotel**: Select an existing hotel, or choose _Create new_.
* **Name**: Internal hotel name.
* **Address**, **Phone**, **Email**: Hotel contact details.
* **Release Email**: Email address used for release-related communication.
* **Resort**: Resort/destination for the hotel.
* **Rating**: Hotel rating.
* **Supplier**: Supplier account linked to the hotel.
* **Code**: Internal hotel code.
* **Web**: Optional website link.

#### Contract section (right panel)

* **Name**: Contract name (often matches the hotel name).
* **Contract period**: The contract validity period, with a **From** date and a **To** date.
* **Contract type**: Contract type (for example allotment or guarantee).
* **Creditor**: Financial creditor for invoicing and settlement.
* **Automatic Billing**: Enable if automatic invoicing should apply.
* **Payment terms**: The number of days after the invoice that the travel agency can delay the payment: **60 days from invoice**, **30 days from invoice**, or **7 days from invoice**. Required.
* **Discount (%)**: The discount on the total invoice value with the selected payment terms.
* **Child price age**: Age range used for child pricing.
* **Child ages for extra beds**: Age range eligible for extra bed pricing/discounts.

You can't save a contract without **Payment terms**, also when the contract already exists. When you select a payment term, **Discount (%)** shows the default for that term: 0% for 60 days, 1% for 30 days, and 2% for 7 days. You can change the discount to a value from 0 to 100, with up to two decimals. If you select another payment term later, **Discount (%)** returns to the default of that term.

The payment terms print on the [Hotel Contract PDF](hotel-contract-pdf.md). To copy them to the creditor of the contract, select **Payment terms** when you import the contract. See [Actions - Hotel Contract Configurations](actions-hotel-contract-configurations.md).

{% hint style="info" %}
Unsure about **Contract Type** or **Creditor**? Check with finance first. These fields affect reporting and invoicing flows.
{% endhint %}

### Next steps

* Configure room types in [Rooms – Hotel Contract Configuration](rooms-hotel-contract-configuration.md).
* Configure periods, allotments, and costs in [Periods – Hotel Contract Configuration](periods-hotel-contract-configuration.md).
