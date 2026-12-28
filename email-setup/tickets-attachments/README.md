---
description: >-
  Add your own PDF documents to the tickets of a brand, such as terms and
  conditions or baggage rules.
---

# Ticket Attachments

**Email Setup › Ticket Attachments**

## Add a document

{% stepper %}
{% step %}
### Select the brand

Select it in the header. Each brand has its own documents.
{% endstep %}

{% step %}
### Open the tab for the transport type

Use **All Transports** for a document that all customers should get.
{% endstep %}

{% step %}
### Upload the PDF

Drag the file to one of the two fields, and click **Upload**. The field decides how the customer gets the document.
{% endstep %}

{% step %}
### Test

In [Print Tickets](../../tickets/print-tickets.md), enter the number of a test booking with that transport type and your own email address. Select **Send E-Ticket**, leave **Print One Ticket** selected, and click **Print/Send**. Check both the ticket and the email.
{% endstep %}
{% endstepper %}

<figure><img src="../../.gitbook/assets/image (303).png" alt="Ticket Attachments with five tabs and two upload fields on the All Transports tab." width="640"><figcaption><p>The All Transports tab, with one field for each way of sending.</p></figcaption></figure>

## Separate file or part of the ticket

Each field holds one PDF:

| Field                                                   | The customer gets                          | Use it for                               |
| ------------------------------------------------------- | ------------------------------------------ | ---------------------------------------- |
| Sent together with the ticket, as a separate attachment | Two files: the ticket and your document    | Documents to read before the trip        |
| Added to end of the ticket in the same file             | One file, with your pages after the ticket | Documents that must stay with the ticket |

## Which document is used

For each field, a document in **All Transports** wins over the other tabs. To use a different document for one transport type, leave that field empty in **All Transports**.

| Tab                 | Used for                                                                                          |
| ------------------- | ------------------------------------------------------------------------------------------------- |
| All Transports      | All bookings of the brand                                                                         |
| Charter Transports  | Charter flights with fixed quotas                                                                 |
| Dynamic Transports  | Trips built from a dynamic itinerary                                                              |
| System Transports   | Transports from a transport rule, where at least one flight comes from an external provider (GDS) |
| Sys-real Transports | Transports from a transport rule, where both flights are real transports                          |

The last two tabs appear only if your company uses transport rules.

{% hint style="info" %}
**Example**

Charter customers need special baggage rules. Upload them on **Charter Transports** as a separate attachment, and leave that field empty in **All Transports**. Upload your terms on **All Transports**, at the end of the ticket. Charter customers get both.
{% endhint %}

## Documents from other pages

The ticket can also include documents that belong to what the customer booked:

* A resort, hotel, transport, real transport, or extra on the booking.
* A facility of the hotel, such as rules for the pool, if **Show on ticket** is selected on the facility category. A ticket includes up to five facility documents.
* A PDF that you add to one booking, on its [Comments](../../booking/new-booking/comments.md) tab.

## Replace a document

Click **Delete** next to the file name, and upload the new file. To check a document first, click its name to download it.

{% hint style="warning" %}
**Give each document its own file name**

A file with the same name as an earlier upload replaces that file, also on other tabs.
{% endhint %}

## Good to know

* The documents are sent only with emails that have a ticket. [All templates](../e-mail-center/email-templates/) shows which ones do.
* Emails that were already sent don't change. To send the updated document, send the ticket again.
* Upload only PDF files, and keep them small. Tourpaq doesn't check the type or the size, and some mailboxes reject large emails.

## Related pages

* [All templates](../e-mail-center/email-templates/)
* [How automatic emails work](../e-mail-center/how-automatic-emails-work.md)
* [Print Tickets](../../tickets/print-tickets.md)
