---
description: Sends a contract to the hotel's supplier, with a link to approve or reject it.
---

# Hotel Contract

| Key facts        |                                                |
| ---------------- | ---------------------------------------------- |
| Sent to          | The addresses you enter in the dialog          |
| How often        | Each time you send it                          |
| Wait             | None. Delay Minutes has no effect              |
| Attached         | The contract                                   |
| If sending fails | Up to five attempts within 7 days              |
| Template used    | The brand you have selected in the header      |
| Sender           | The contact email of the brand, not From Email |

## When it's sent

You send the email yourself:

1. Open the hotel contract, and click **Send Email**.
2. In **Email Type**, select **Supplier**, or **Another** to enter a different address.
3. Click **Send**. Without an active template, Tourpaq shows an error.

## When you activate the template

{% hint style="info" %}
**No emails are waiting**

Nothing is sent when you activate the template. The next email goes out when you send it.
{% endhint %}

## Variables

| Group    | Variables                                 |
| -------- | ----------------------------------------- |
| Contract | `[HotelName]` `[RoomCode]` `[ResortName]` |
| Email    | `[CurrentDate]`                           |
| Links    | `[HotelContractConfirmation]`             |

`[RoomCode]` lists all rooms of the contract. For what each one becomes, see [Variables](../variables.md).

## The link to use

Use `[HotelContractConfirmation]` with a text such as "Approve or reject the contract". Without this link, the supplier can't answer in Tourpaq.

## Example

| You write                                                                                                                                                                                                                                                                                                                     | The supplier gets                                                                                                                                                                                                               |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Contract for</strong> <code>[HotelName]</code><br><br>Dear partner,<br><br>Attached is our contract for <code>[HotelName]</code> in <code>[ResortName]</code>. Let us know whether you approve it.<br><br><strong>Approve or reject the contract</strong><br>links to <code>[HotelContractConfirmation]</code></p> | <p><strong>Contract for Hotel Sunrise</strong><br><br>Dear partner,<br><br>Attached is our contract for Hotel Sunrise in Alanya. Let us know whether you approve it.<br><br><strong>Approve or reject the contract</strong></p> |

## Related pages

{% include "../../../.gitbook/includes/email-templates-related-pages.md" %}
