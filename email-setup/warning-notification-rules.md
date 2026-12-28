---
description: >-
  Get an email or an SMS when something fails in Tourpaq, for example when a
  hotel list can't be sent.
---

# Warning Notification Rules

**Email Setup › Warning Notification Rules**

The warnings go to your own team, not to customers. They cover the whole company, not one brand.

## Set up warnings

{% stepper %}
{% step %}
### Add the people

On the **Warning Contacts** tab, click **Create**. Enter a name, and an email address or a phone number.
{% endstep %}

{% step %}
### Test the email address

In the list, click the **Test notification** icon next to the contact. The test sends an email, not an SMS.
{% endstep %}

{% step %}
### Choose the warnings

On the **Warning notification rules** tab, click **Create** next to the contact. Select the **Warning Type**, and **Email** or **SMS** in **Preferred Provider**. Add one rule for each warning.
{% endstep %}

{% step %}
### Set the sender

On the **Warning Send From Email** tab, enter the sender address for warnings about Tourpaq's services.
{% endstep %}
{% endstepper %}

<figure><img src="../.gitbook/assets/warning-rules-list.png" alt="Warning notification rules tab, with the rules grouped by contact. Each group has a Create button."><figcaption><p>The rules, grouped by contact.</p></figcaption></figure>

## Which warnings to choose

If you aren't sure, start with the first three groups. The names in the **Warning Type** list are technical, so here is what they are about:

| Group              | Tells you that                                                                                                             | Names in the list                                                                                          |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Emails             | An email to a customer wasn't sent                                                                                         | **Mailer Helper - Error**                                                                                  |
| Lists to partners  | A list to a hotel, a supplier, or a transport company wasn't sent                                                          | Start with **HotelReporting**, **ExtrasReporting**, **ExtrasSupplierReporting**, or **TransportReporting** |
| Bookings           | A booking has an error or wasn't sent to the provider                                                                      | **Bookings In Error Status**, **Unable to submit reservation To Provider**                                 |
| Flights            | A reservation (PNR) in the flight booking system (GDS) can't be checked or changed, or there are fewer flights than before | Contain **GDS**, **PNR**, or **Time Changes**                                                              |
| Hotels and prices  | A hotel connection reports an error, or prices can't be created                                                            | **Connected Hotels Error**, **Unable To Generate Price List Per Day**                                      |
| Tourpaq's services | A background service doesn't run as it should                                                                              | **Services watcher - Warning**                                                                             |

**Smtp Error** in a name means that the email failed. **Ftp Error** means that the file transfer failed. Names that start with **Success** confirm that something went well.

## How often a warning is sent

Tourpaq sends the same warning, with the same text, once a day to each contact. If the problem is still there the next day, the warning comes again.

## Which sender the warning shows

* **Services watcher - Warning** and **No Running Gds Flights Service**: the address on the **Warning Send From Email** tab.
* Other warnings: the contact email of the brand. For a warning that isn't about one brand, Tourpaq uses the [first brand](e-mail-center/how-automatic-emails-work.md).

## Before you start

* You need the **Warning Notification Rules** user right.
* SMS warnings need an SMS provider.

## Related pages

* [How automatic emails work](e-mail-center/how-automatic-emails-work.md)
* [Notifications](../notifications/notification.md)
* [SMS Overview](../sms-overview.md)
