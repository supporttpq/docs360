---
description: Configure PDF documents that Tourpaq adds to ticket emails and ticket PDFs.
---

# Ticket Attachments

Ticket attachments add PDF documents to customer tickets. They support standard travel documents and booking-specific information. The configuration works with [Print Tickets](../../tickets/print-tickets.md) and ticket email delivery.

### Overview

The **Ticket Attachments** module adds PDF documents to ticket emails. Depending on the delivery method, Tourpaq sends each PDF separately or appends it to the ticket PDF.

Settings apply per brand. Each brand can therefore use its own customer documents. This page is mainly for administrators who manage ticket emails and documents.

### Purpose

Use ticket attachments to distribute documents that customers need with their travel documents, including terms and conditions, baggage rules, and hotel information.

You can set different documents for different transport types.

Tourpaq evaluates the booking when it generates a ticket. It includes every attachment that matches the booking configuration.

### Requirements

* You need access to **Ticket Attachments** and the administrator, brand manager, or support role.
* The selected brand must be the brand that sends the ticket.
* Upload PDF files. The **Ticket Attachments** page doesn't check the file type or size.
* A facility attachment requires **Show on ticket** to be selected on its category.

{% hint style="warning" %}
Large attachments can make ticket emails too big for some mailboxes. Keep PDFs small and attach only required documents.
{% endhint %}

### Navigation

In Tourpaq Office, open **Email Setup → Ticket Attachments**.

{% hint style="warning" %}
Settings are brand-specific. Select the brand before you open or change an attachment configuration, and check it again before you upload or replace a document. Your changes apply only to that brand.
{% endhint %}

### Interface overview

The **Ticket Attachments** page contains these controls:

* The brand list at the top of Tourpaq Office selects the brand whose attachment configuration appears. This setting scopes every upload and replacement.
* Transport-type tabs define the attachment scope. See [Tabs by transport type](./#tabs-by-transport-type).
* Each tab has two upload fields, one for each delivery option. An uploaded document shows as its file name: click the name to download it, or click **Delete** to remove it.

### Words used on this page

Some labels match what you see in the system. The [Glossary](../../integration/glossary.md) explains more terms. Here is what these mean in plain language:

* **Transport**: how the customer travels, like a flight or transfer.
* **GDS**: an external flight booking system used by some suppliers.
* **Real transport**: a transport you manage directly in Tourpaq.
* **Transport Rule**: a rule that creates transports automatically.
* **Fix Quotas**: a fixed number of seats you control.
* **Dynamic itinerary**: an itinerary set up in Tourpaq whose legs use real transports or external suppliers.

### Tabs by transport type

The page includes up to **five tabs**, each corresponding to a transport type. **System Transports** and **Sys-real Transports** show only when the company feature **UseTransportRule** is on.

1. **All Transports**
   * Documents for **all** transport types. For each field, a document here is used instead of the same field on the other tabs.
2. **Charter Transports**
   * Charter flights that use **Fix Quotas**.
3. **Dynamic Transports**
   * Trips built from a dynamic itinerary.
   * These can use real transports or external suppliers like **GDS**.
4. **System Transports**
   * Created from a **Transport Rule**.
   * At least one trip part uses an external supplier like **GDS**.
5. **Sys-real Transports**
   * Created from a **Transport Rule**.
   * Both trip parts use **real transports**.

Each tab shows which documents are set up for that transport type:

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/image (302).png" alt="Ticket Attachments overview screen."><figcaption><p>Ticket Attachments overview for a brand.</p></figcaption></figure></div>

#### All Transports

For each field, Tourpaq uses the document in **All Transports** first. It uses the document of another tab only when that field is empty in **All Transports**.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/image (303).png" alt="All Transports tab with its tooltip."><figcaption><p>All Transports tab. Its documents are used for every transport type.</p></figcaption></figure></div>

### Delivery options

The field you upload a PDF into sets how Tourpaq delivers it. Each field holds one PDF:

* The field for a separate attachment sends the PDF as an additional file with the ticket email.
* The field for the end of the ticket appends the PDF pages to the ticket PDF. The customer receives one combined PDF.

Use the end-of-ticket field for documents that must remain with the ticket. Use the separate-attachment field when the document should remain a distinct file.

### Attachment sources

Tourpaq can include attachments from several booking levels:

* Documents on the **Ticket Attachments** page apply to all bookings of the brand, or of one transport type.
* **Resort**, **Hotel**, **Facility**, **Transport**, **Real Transport**, and **Extra** attachments apply when the booking contains that item.
* A PDF you add to a booking in [Comments](../../booking/new-booking/comments.md) as a ticket attachment applies to that booking only.

Facility documents support hotel facilities. The facility category must have **Show on ticket** selected. Tourpaq merges at most five facility documents per ticket.

### Configure ticket attachments

{% stepper %}
{% step %}
#### Select the brand

In **Email Setup → Ticket Attachments**, select the brand that sends the ticket.

Review the selected brand before uploading or replacing a document.
{% endstep %}

{% step %}
#### Set the shared documents

Open **All Transports**.

Upload the standard PDFs, each one in the field for its delivery option.
{% endstep %}

{% step %}
#### Add transport-specific documents

Open the required transport-type tab (**Charter Transports**, **Dynamic Transports**, **System Transports**, or **Sys-real Transports**).

Upload the PDF for that transport type. Tourpaq uses it only when the same field is empty in **All Transports**.
{% endstep %}

{% step %}
#### Review existing attachments

Check each tab for the expected documents. Download a document to confirm it is the right version.
{% endstep %}

{% step %}
#### Verify the result

In **Print Tickets**, enter the booking number of a test booking that matches the transport type. Select **Send E-Ticket**, leave **Print One Ticket** selected, and click **Print/Send**. The ticket PDF opens in a new tab, and Tourpaq sends the email to the customer email address of the booking. Use a test booking with your own email address.

Check the ticket PDF and the email attachments before you use the configuration for customer tickets.
{% endstep %}
{% endstepper %}

### Managing attachments

#### Upload an attachment

You can upload a PDF that is:

* Sent as a separate attachment, or
* Added to the end of the ticket PDF.

Select or drag the PDF into the field, and then click **Upload**. Each field holds one document. To replace a document, click **Delete**, and then upload the new one.

{% hint style="warning" %}
Give each document its own file name. Tourpaq stores all documents of a brand in one folder, so a file with the same name as an earlier upload replaces that file, also in other tabs and fields.
{% endhint %}

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/image (304).png" alt="Charter Transports tab with two uploaded PDF files and their Delete buttons."><figcaption><p>Uploaded conditions documents on a transport tab.</p></figcaption></figure></div>

#### Download an attachment

You can download existing documents for review or reuse. Click the file name to download it.

### System behavior

Tourpaq includes ticket attachments only in emails that contain a ticket PDF. Emails without a ticket PDF do not include them.

Changes do not alter emails that Tourpaq has already sent. Generate and send a ticket again to deliver updated documents.

If more than five facility documents match a booking, Tourpaq merges five of them and ignores the rest.

### Best practices

* Set shared documents in **All Transports**. Leave a field empty there when a transport type needs its own document in that field.
* Use clear file names. Include language and valid dates when relevant.
* Agree changes with the right owner before replacing official documents.
* After any change, generate a test ticket again.

### Examples

#### Standard terms and conditions

In **All Transports**, upload the terms and conditions in the field for the end of the ticket. Tourpaq appends the terms to every matching ticket PDF.

#### Charter baggage rules

Open **Charter Transports** and upload the charter baggage rules in the field for a separate attachment. Leave that field empty in **All Transports**. Tourpaq sends the document only with tickets for matching charter transport bookings.

#### Hotel facility rules

Upload a pool or spa rules PDF on the relevant facility. On the facility category, select **Show on ticket**. Tourpaq includes the document when the booked hotel has that facility.

### Related pages

* [Print Tickets](../../tickets/print-tickets.md) explains ticket generation and email delivery.
* [E-tickets Overview](../../e-tickets-overview.md) helps verify sent and failed ticket emails.
* [Comments](../../booking/new-booking/comments.md) explains the ticket attachments of one booking.
