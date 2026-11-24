---
title: Push paid orders to Sage
tags: sage, accounting, invoice, orders, bookkeeping, oauth, push
page: admin/settings/sage
---

**Sage** connects your shop to your Sage account. A **Push to Sage** button on each paid order creates a sales invoice there. It creates a posted invoice.

## Set it up

1. In Sage, create an app for your shop and note its ****Client ID** and **Client Secret****.
2. Open **Sage Settings** and enter them. The **Redirect URI** shown must match the one on the Sage app exactly, including the protocol and trailing slash.
3. Choose the **Country**, which must match the country of your Sage business.
4. Choose the **Sales ledger account** from the list loaded from Sage.
5. Set the allowed business before connecting if your Sage login has more than one business.
6. Enter the **Allowed business**: the exact name of the Sage business that invoices may go to.
7. Press **Save Settings**, then connect. You are sent to Sage to approve the connection.

Pushes are refused until the allowed business matches the connected one exactly, so an order can never go to the wrong account.

## Push an order

Open a paid order and press **Push to Sage**. The invoice is posted in Sage. Only a paid order can be pushed, and it cannot be undone from here.
