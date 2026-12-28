---
description: >-
  Send an email with a link that puts an extra on the customer's booking. The
  customer only has to save.
---

# Links that add a product

**Email Setup › Dynamic Email/SMS Center › Resource Filters**

## Add the link

{% stepper %}
{% step %}
### Select the product

Open the template. On the **Resource Filters** tab, select a category in **Categories** and the products in **Extras**.

<figure><img src="../../.gitbook/assets/dynamic-setup-resource-filters.png" alt="Resource Filters tab with the category Golf and the extra Golf1 selected." width="460"><figcaption><p>The Resource Filters tab with a category and an extra.</p></figcaption></figure>
{% endstep %}

{% step %}
### Find the variable

On the **General** tab, open the **Variable** list in the editor. It has one extra entry for each category, for example `[AUTOBOOK - Transfer]`.

<figure><img src="../../.gitbook/assets/dynamic-setup-autobook-variable.png" alt="Variable list of the editor with the AUTOBOOK entry for the category Transfer." width="560"><figcaption><p>The Variable list, with the entry for the selected category at the end.</p></figcaption></figure>
{% endstep %}

{% step %}
### Put the variable behind a text or an image

Write the words, for example: Add airport transfer. Then follow the steps in [Links in emails](../e-mail-center/links-in-emails.md), and enter the variable in **URL**.
{% endstep %}

{% step %}
### Save and test

Click the link in the test email, and check that the right product is added.
{% endstep %}
{% endstepper %}

## What the customer sees

The link opens the Customer Center with a message that the product is added. It's added for every passenger who can have it, and the customer can remove it again. The customer must save the booking to confirm it. If they close the page, nothing changes.

## Rules

* There is one link for each category.
* A product that the passenger can't have or already has isn't added.
* Several products in a category where the customer can choose more than one: the link adds all of them.
* Several products in a category with a single choice: the link adds the cheapest.
* If the email has several product links, only the link that the customer clicks is used.
* The link works in the body of an email, not in the subject or in an SMS.

## Related pages

* [Links in emails](../e-mail-center/links-in-emails.md)
* [Set up a dynamic message](set-up-a-dynamic-message.md)
