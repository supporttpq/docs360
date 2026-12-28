---
description: >-
  Create the template, test it on a booking, and activate it when the email
  looks right.
---

# Set up a template

**Email Setup › Email Center › Create**

## Create and test

{% stepper %}
{% step %}
### Select the brand

Select it in the header. For a [company email](how-automatic-emails-work.md), select the first brand: templates on other brands are ignored.
{% endstep %}

{% step %}
### Create the template

Click **Create** and select the **Email Type**. If the brand already has a template of that type, it opens.
{% endstep %}

{% step %}
### Fill in the sender

Enter **From Email** and **From Name**. Use a name that customers recognize.
{% endstep %}

{% step %}
### Write the subject and the body

Add [variables](variables.md) for the booking details, [images](images-in-emails.md), and a [link](links-in-emails.md) if the customer should be able to open the booking.
{% endstep %}

{% step %}
### Save with Activate cleared

Leave **Activate** cleared while you test, and click **Save**. Tourpaq returns to the list.
{% endstep %}

{% step %}
### Send a test

Open the template again. Enter your own address in **Email** and a booking number of the brand in **Test booking**, and click **Test**.

The test uses the saved template and the data of that booking. It can miss some attachments and variables.
{% endstep %}

{% step %}
### Check the email

Look for square brackets in the text: they show a variable that is misspelled or that this email type doesn't have. Click every link.
{% endstep %}

{% step %}
### Activate

Read **When you activate the template** on the [page of the template](email-templates/) first: emails can be waiting. Then select **Activate** and save.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
**Saved changes apply at once**

A brand has one template for each email type. If you edit an active template, the next customer gets the changed text.
{% endhint %}

## Fields

| Field               | Description                                                                                                                                               | Required         |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| Email Type          | The email that the template is for. The list depends on the features of your company.                                                                     | Yes              |
| From Email          | The sender address.                                                                                                                                       | Yes              |
| From Name           | The sender name in the customer's inbox.                                                                                                                  | Yes              |
| Reply To            | The address for replies, if it differs from **From Email**.                                                                                               | No               |
| BCC                 | Addresses that get a blind copy of every email. Put a semicolon (;) between them.                                                                         | No               |
| Activate            | Selected: Tourpaq sends the email.                                                                                                                        | No               |
| Hidden              | Leaves the template out of the list, unless **Show Hidden** is selected. It doesn't stop the email.                                                       | No               |
| Delay Minutes       | The wait after the last change to a booking. Not all types use it: see [How automatic emails work](how-automatic-emails-work.md).                         | No               |
| When to Send        | The number of days before or after the due date or the return day. Only for the three payment reminders, **Welcome home**, and **Welcome Home Reminder**. | Yes, where shown |
| Subject             | The subject line. **Insert Variable** adds a variable at the end of the subject.                                                                          | Yes              |
| Body                | The text of the email. The **Variable** list adds a variable at the cursor.                                                                               | Yes              |
| Email, Test booking | The recipient and the booking for a test.                                                                                                                 | For a test       |

## Related pages

* [Links in emails](links-in-emails.md)
* [Images in emails](images-in-emails.md)
* [Variables](variables.md)
* [All templates](email-templates/)
