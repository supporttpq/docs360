---
description: Send targeted emails or SMS messages to selected bookings using filters.
---

# Dynamic Email/SMS Center

### Overview

Use the **Dynamic Email/SMS Center** to send emails or SMS messages to bookings. You choose who receives the message using filters. This helps you send the right message at the right time.

### Access

Open **Email Setup → Dynamic Email/SMS Center**.

Before you start, check the following:

* You have the Administrator, Brand Manager, or Support role, you have the **Dynamic Email Sms Center** user right, and your company has the **Dynamic Email/SMS Center** feature.
* The list shows only the templates of the brand selected in the page header.
* The brand has its [SMTP settings](../brands/how-to-set-smtp-settings "relative-link") (server, user name, password, and port). Without them, Tourpaq sends no email for the brand. Tourpaq skips an SMS for a booking that has no phone number.

### Purpose

Use this feature to:

* Send important reminders, like departure reminders.
* Send a message on the day of departure.
* Follow up after the trip.
* Share optional add-ons or upgrades.

### Template list columns

<div data-with-frame="true"><figure><img src="https://1539646852-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FZCqO8EQ5P5Mioq1zbQAc%2Fuploads%2FqWAAfMIx2sJ4jARxXH30%2Fdynamic-center-list.png?alt=media&#x26;token=646b2572-5fc3-413c-ad08-2c38ff24870b" alt="Dynamic Email/SMS Center list with template name, brand, type, last update, and Active columns."><figcaption><p>Template list with status and last update.</p></figcaption></figure></div>

* **Template Name**: a short name you recognize later.
* **Brand**: which brand or agency the template belongs to.
* **Type**: email or SMS.
* **Last Update**: when the template was last changed.
* **Updated By**: who last changed it.
* **Active**: whether the template can be used.
* Delete icon: removes the template for good after you confirm.

{% hint style="warning" %}
You can't undo a delete. Tourpaq doesn't delete a template that already sent a message to a booking. To stop sending, clear **Active** instead.
{% endhint %}

{% hint style="info" %}
You use filters to pick the bookings you want to contact. For example, you can filter by departure date.
{% endhint %}

### Email vs SMS

* **Email**
  * Has a subject and a message body.
  * Works well for longer messages.
* **SMS**
  * Has one **Body** field for the full message.
  * There is no subject.
  * Works best for short reminders.

### What you can do on this page

You can:

* Create email or SMS templates.
* Send a template automatically to the bookings that match its rules and filters.
* Apply filters to define the target audience.
* Send a test message with **Test** before you activate the template. Save the template first, because the test sends the saved version. Enter a booking number of the selected brand.
* See when a template was last updated.
* See what Tourpaq sent in [Email/SMS Center Statistics](../e-mail-sms-center-statistics.md).

{% hint style="danger" %}
**Important**

* Once an email or SMS template is sent to a booking, it **cannot be resent**.
* Avoid editing a template after sending it. One booking can only receive it once.
* Double-check the text and filters before sending.
{% endhint %}

### Typical steps

{% stepper %}
{% step %}
#### Create a template

Click **Create**. In **Email Type**, select **Dynamic Email / SMS**. Then select **Email** or **SMS** in **Template Type**. Give the template a clear name.
{% endstep %}

{% step %}
#### Write the message

For an email, write the subject and the message body. For an SMS, write the message in **Body**. To add an image or a link to an email, see [Dynamic Email - Upload Image](dynamic-email-upload-image.md) and [Dynamic Email - Link Dialog](dynamic-email-link-dialog.md).
{% endstep %}

{% step %}
#### Choose who should receive it

Under **When to send**, add at least one rule. Then set the filters on the other tabs for the bookings you want to reach. For all rules and filters, see [Setup for Dynamic Email/SMS Center](setup-for-dynamic-e-mail-sms-center.md).
{% endstep %}

{% step %}
#### Activate the template

Review the message and the filters. Select **Active**, and then click **Save**. Tourpaq sends the message to each matching booking.
{% endstep %}
{% endstepper %}

### Example

* Create an SMS template for a departure reminder.
* Under **When to send**, add the rule **Departure date**, **Before**, `1`.
* Select **Active**, and then click **Save**. Tourpaq sends it to all matching bookings.
