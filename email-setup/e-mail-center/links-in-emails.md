---
description: >-
  Give the customer a link to the booking, the extras, or the vouchers. Each
  customer gets their own link and needs no login.
---

# Links in emails

**Email Setup › Email Center**

The steps are the same in the [Email Center](./) and the [Dynamic Email/SMS Center](../dynamic-e-mail-sms-center/).

## Add a link to an email

A link has two parts: the words that the customer clicks, and a link variable behind them. You connect the two in the **Link** dialog.

{% stepper %}
{% step %}
### Write the words and select them

In **Body**, write what the customer should click, for example: Open my booking. Then select the words with the mouse.
{% endstep %}

{% step %}
### Click the link icon in the editor

It shows a chain. The **Link** dialog opens.
{% endstep %}

{% step %}
### Fill in the Link Info tab

* **Link Type**: URL
* **Protocol**: \<other>
* **URL**: `[Hash-key-link]`

Type the variable in **URL**, with the square brackets. `[Hash-key-link]` opens the booking. For the other links, see **What each link does**, later on this page.

Set **Protocol** to **\<other>**. With any other choice, the editor puts `http://` in front of the variable, and the link doesn't work.

<figure><img src="../../.gitbook/assets/image (347).png" alt="The email editor with the link icon marked, and the Link dialog with Protocol other and the variable Hash-key-link in URL."><figcaption><p>The link icon in the editor, and the Link dialog with a link variable.</p></figcaption></figure>
{% endstep %}

{% step %}
### Save the template and send a test

Click the link in the test email. Wait at least 30 seconds after sending: earlier clicks don't count as a confirmation.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
**Don't add a link from the Variable list**

The **Variable** list puts the code in the text as it is. The customer then sees a long web address instead of your words.
{% endhint %}

| Added with the Link dialog                        | Added from the Variable list                                                          |
| ------------------------------------------------- | ------------------------------------------------------------------------------------- |
| See all details of your trip: **Open my booking** | See all details of your trip: `https://yourbrand.example/booking?id=8f2c41d9e07b4a6c` |

## What each link does

There are five link variables. They look alike, but take the customer to different places.

| Link variable              | Opens                                                                    | What Tourpaq registers    |
| -------------------------- | ------------------------------------------------------------------------ | ------------------------- |
| `[Hash-key-link]`          | **Customer Center**. The booking: details, payment, passengers           | Email marked as confirmed |
| `[Hash-key-link-options]`  | **Customer Center, extras**. The page where the customer adds extras     | Email marked as confirmed |
| `[Hash-key-link-vouchers]` | **Customer Center, vouchers**. The page with the vouchers of the booking | Email marked as confirmed |
| `[ConfirmationLink]`       | **Thank-you message**. Or your own page. Doesn't open the booking        | Email marked as confirmed |
| `[HotelAgencySiteURL]`     | **Your website**. The page of the hotel                                  | Nothing is registered     |

The first three open the booking and confirm the email in one click.

## Choose the right link

| You want the customer to                         | Use                                                                |
| ------------------------------------------------ | ------------------------------------------------------------------ |
| See the booking, pay, or fill in missing details | `[Hash-key-link]`                                                  |
| Add extras, such as a transfer or baggage        | `[Hash-key-link-options]`                                          |
| Open or print their vouchers                     | `[Hash-key-link-vouchers]`                                         |
| Only confirm that they read the email            | `[ConfirmationLink]`                                               |
| Accept a flight change                           | `[ConfirmationLink]`, or `[Hash-key-link]` to show the booking too |
| Read about the hotel on your website             | `[HotelAgencySiteURL]`                                             |

## Hash-key-link or ConfirmationLink?

These two are mixed up most often. Both register that the customer confirmed the email. The difference is what the customer sees next:

* `[Hash-key-link]` opens the **Customer Center** on the customer's own booking. No login is needed.
* `[ConfirmationLink]` stops at a short thank-you message. The customer can't see or pay anything there.

You don't need both in one email. If the email has `[Hash-key-link]`, a click already confirms it.

{% hint style="info" %}
**Your own thank-you page**

To show a page on your website instead of the standard message, enter its address in **Confirmation link** on the brand, under **Other Settings**. It applies to `[ConfirmationLink]` only.
{% endhint %}

## Link to a website, an email address, or a file

Use the same dialog. Only step 3 differs:

| Link to                             | Link Info tab                                                                                                     |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| A website                           | **Link Type** URL, **Protocol** https://, and the address in **URL**                                              |
| An email address                    | **Link Type** E-mail, and the address                                                                             |
| A file, such as a PDF               | First upload it on the **Upload** tab with **Send it to the Server**. Then click **Browse Server** and select it. |
| A product that the customer can add | See [Links that add a product](../dynamic-e-mail-sms-center/links-that-add-a-product.md). Dynamic emails only.    |

## Fix a link that doesn't work

| What the customer sees                     | Cause                                                      | What to do                                                       |
| ------------------------------------------ | ---------------------------------------------------------- | ---------------------------------------------------------------- |
| A long web address in the text             | The variable was added from the **Variable** list          | Delete it and add it with the **Link** dialog                    |
| A link that opens an error page            | `http://` stands in front of the variable                  | Open the link in the editor and set **Protocol** to **\<other>** |
| A thank-you message instead of the booking | The link uses `[ConfirmationLink]`                         | Use `[Hash-key-link]`                                            |
| Another customer's booking                 | The address was copied from an email that was already sent | Use the variable, never a copied address                         |
| The code `[Hash-key-link]` itself          | A typing error, or an email type without this variable     | Check the spelling and the page of the template                  |

{% hint style="warning" %}
**The link opens the booking without a login**

Anyone who has the link can open the booking. Don't forward a customer's email or copy its link to someone else.
{% endhint %}

## Where you see the confirmation

In **E-tickets Overview**, the email is marked as confirmed after the first click on any of the four links. Tourpaq counts every visit to the link, so a confirmation shows that the link was opened, not who opened it.

## Emails where the links work differently

### Flight change emails

A click on `[ConfirmationLink]` or `[Hash-key-link]` also confirms the flight change, and the reminders stop. An address that you typed yourself with `[MessageID]` confirms only the email, not the flight change. Replace it with `[ConfirmationLink]`.

### Emails to one passenger

In **Individual Payment Email**, **Deposit received per passenger**, and **Full Individual Payment Received**, `[Hash-key-link]` is personal: it opens the booking for that passenger.

### Time share emails

The links open the page of the time share owner, not a booking.

## Register that an email was opened

`[ConfirmationImage]` isn't a link. It's an invisible image that tells Tourpaq that the customer opened the email, without a click. Add it from the **Variable** list, at the end of the body. You see the result in **Opened** in **E-tickets Overview**.

Many mail programs block images, so an email can be read without being registered.

`[MessageID]` isn't a link either. It's the number of the email.

## Related pages

* [Variables](variables.md)
* [Images in emails](images-in-emails.md)
* [Links that add a product](../dynamic-e-mail-sms-center/links-that-add-a-product.md)
