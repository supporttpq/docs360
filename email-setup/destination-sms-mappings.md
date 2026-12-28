---
description: >-
  Write the messages that guides send from the Guide App, and the messages about
  extra orders at the destination.
---

# Destination SMS Mappings

**Email Setup › Destination SMS Mappings**

There are two kinds of messages: those that a guide sends to a group of customers, and those that Tourpaq sends about an extra order.

## Messages that guides send

A guide opens **SMS** in the Guide App and chooses who should get the message. The choice also decides which template is used:

| In the Guide App | Template For | The guide selects                                    | Who gets the SMS                                               |
| ---------------- | ------------ | ---------------------------------------------------- | -------------------------------------------------------------- |
| **Hotel**        | Hotel        | A hotel and a stay date                              | Customers who stay at the hotel on that date                   |
| **Excursions**   | Excursion    | An excursion and one or more hotels                  | Customers at these hotels who ordered the excursion            |
| **Arrival**      | Arrival      | An arrival date, a stay date, and a transport        | Customers who arrive with the transport                        |
| **Destination**  | Resort       | A period and a destination, and transports if needed | Customers who stay at the resort in the period                 |
| **Booking**      | Order        | A booking number                                     | The customer of the booking. The guide always writes the text. |
| **Homebound**    | Arrival      | A date and a transport                               | Customers with that transport who travel home on that date     |

Only customers in the guide team's own resorts can be selected, and only bookings of the brand that the guide works with.

### How a guide sends a message

{% stepper %}
{% step %}
### Open SMS in the menu

Choose **Hotel**, **Excursions**, **Arrival**, **Booking**, **Homebound**, or **Destination**.
{% endstep %}

{% step %}
### Select who gets it

Fill in the fields. Except for **Booking**, the app shows how many customers will get the SMS.
{% endstep %}

{% step %}
### Use the template, or write a text

Without **Custom**, the customers get the text of your template. With **Custom** selected, the guide writes the text, and it replaces the template.
{% endstep %}

{% step %}
### Tap SEND

Tap **YES** to confirm. The messages can't be called back.
{% endstep %}
{% endstepper %}

<figure><img src="../.gitbook/assets/guide-app-sms.png" alt="Three Guide App screens: the SMS menu with six choices, the Hotel form with Custom selected and a text, and the question Do you want to send this sms?"><figcaption><p>From left: the SMS menu, a message to a hotel with the guide's own text, and the confirmation.</p></figcaption></figure>

{% hint style="warning" %}
**Create the template, also if guides write their own text**

Without a template, the app can't send the message. For **Booking**, you need an **Order** template of the type SMS.
{% endhint %}

{% hint style="info" %}
**Homebound uses the Arrival text**

There is no template for the trip home. Tell guides to select **Custom** for **Homebound**, or customers who go home get your arrival message.
{% endhint %}

You find the sent messages in **Tickets › SMS Overview**, with the SMS type **Destination APP Sms**. For more about the app, see [SMS in the Guide App](../guest-app/guide-app/sms.md).

## Messages about extra orders

Tourpaq sends these by itself:

| Template For                 | Sent                                                                                              | Type                                      |
| ---------------------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| Order                        | When an extra order is paid                                                                       | SMS or email                              |
| Pending payment notification | When the payment of an extra order isn't confirmed yet. The customer also gets the Order message. | SMS or email                              |
| Cancel order                 | When Tourpaq cancels an extra order that the customer didn't finish                               | SMS and email, if you have both templates |

The list in **Template For** also has **Flight Change**. It isn't used: set up [Flight Changes SMS](e-mail-center/email-templates/flight-changes-email.md) in the Email Center.

## Create a template

{% stepper %}
{% step %}
### Select the brand

Select it in the header. Each brand has its own templates.
{% endstep %}

{% step %}
### Click Create

Enter a **Template Name**. Only your colleagues in Tourpaq see the name.
{% endstep %}

{% step %}
### Choose the message

Select it in **Template For**, and select **SMS** or **Email** in **Template Type**. Messages from the Guide App are always SMS. Create only one SMS template for each message: Tourpaq uses one, also if there are more.
{% endstep %}

{% step %}
### Write the text

SMS: write the whole message in **Subject**. Keep it within 160 characters, or the end can be cut off. Email: write the subject in **Subject** and the text in the editor. **Insert Variable** adds a [variable](e-mail-center/variables.md).
{% endstep %}

{% step %}
### Click Save

The template is in use at once.
{% endstep %}
{% endstepper %}

<figure><img src="../.gitbook/assets/image (107).png" alt="Destination SMS Templates list with the columns Template Name, Template Type, and Resort."><figcaption><p>The list of templates, with the resorts that an email template is for.</p></figcaption></figure>

## When you save the first template

{% hint style="warning" %}
**There is no Active checkbox**

When you save the first **Order** or **Cancel order** template of a brand, customers with an order from the last 7 days that wasn't notified get the message too. Older orders don't.
{% endhint %}

## One text for each resort

For **Order** and **Cancel order** emails, you can select resorts in **For Destinations**. Tourpaq uses the template that has the resort of the order.

If no template has the resort, Tourpaq uses another template of the brand for the same message. Make sure that every resort where you sell extras is covered.

## Fields

| Field                 | Description                                                                   |
| --------------------- | ----------------------------------------------------------------------------- |
| Template Name         | The name of the template in Tourpaq. It isn't shown in the Guide App.         |
| Template For          | The message that the template is for.                                         |
| Template Type         | SMS or email.                                                                 |
| From Name, From Email | The sender of an email.                                                       |
| For Destinations      | The resorts that the template is for. Only for Order and Cancel order emails. |
| Subject               | The subject of an email, or the whole text of an SMS.                         |

## Before you start

* Your company needs the **Use Destination** feature, and you need the **Destination Sms Mappings** user right.
* Guides can send SMS only if the login of their guide team has **Is destination admin**. See [Users](../users/users/).
* SMS messages need an SMS provider.

## Related pages

* [SMS in the Guide App](../guest-app/guide-app/sms.md)
* [Flight Changes Email](e-mail-center/email-templates/flight-changes-email.md)
* [Variables](e-mail-center/variables.md)
* [SMS Overview](../sms-overview.md)
