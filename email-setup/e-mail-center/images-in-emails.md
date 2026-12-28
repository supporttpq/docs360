---
description: Upload an image once, and use it in as many emails as you like.
---

# Images in emails

**Email Setup › Email Center**

The steps are the same in the [Email Center](./) and the [Dynamic Email/SMS Center](../dynamic-e-mail-sms-center/).

## Add an image to an email

{% stepper %}
{% step %}
### Click the image icon in the editor

In **Body**, place the cursor where the image should be. Click the icon that shows a picture. The **Image Properties** dialog opens.
{% endstep %}

{% step %}
### Upload the file

On the **Upload** tab, click **Choose File** and select the image. Then click **Send it to the Server** and wait for **Success**. The file can be up to 500 KB.

<figure><img src="../../.gitbook/assets/image (383).png" alt="Upload tab of the Image Properties dialog, with a chosen file and the Send it to the Server button." width="380"><figcaption><p>The Upload tab. The file isn't uploaded until you click Send it to the Server.</p></figcaption></figure>
{% endstep %}

{% step %}
### Select the image

On the **Image Info** tab, click **Browse Server** and select the image.

<figure><img src="../../.gitbook/assets/up-browse-server-v2.png" alt="Image Info tab with the URL field, the Browse Server button, and the Alternative Text field." width="380"><figcaption><p>The Image Info tab. An uploaded image isn't in the email until you select it here.</p></figcaption></figure>
{% endstep %}

{% step %}
### Describe it

In **Alternative Text**, write what the image shows. Customers see this text if their mail program blocks images.
{% endstep %}

{% step %}
### Click OK

The image is in the email. Send a test to see it as the customer does.
{% endstep %}
{% endstepper %}

## Use an image again

Skip the upload: on the **Image Info** tab, click **Browse Server** and select the image.

For an image that is already online, paste its address in **URL**. Use the address of the image file, not of the web page.

## Replace or delete an image

{% hint style="warning" %}
**A change also affects emails that use the image**

* If you upload a file with the name of an existing file, it replaces that file in every email.
* If you delete a file in **Browse Server**, the emails that use it show a broken image.
{% endhint %}

## Make the image a link

Select the image, click the link icon, and follow the steps in [Links in emails](links-in-emails.md).

## Related pages

* [Links in emails](links-in-emails.md)
* [Set up a template](set-up-a-template.md)
* [Set up a dynamic message](../dynamic-e-mail-sms-center/set-up-a-dynamic-message.md)
