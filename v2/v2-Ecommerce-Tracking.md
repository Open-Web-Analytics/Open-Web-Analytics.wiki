> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Ecommerce Tracking|Ecommerce-Tracking]].

OWA records a site's orders and refunds, and the **Ecommerce** reports add up their revenue for each Property, by the channel and source that brought the sale.

## Turning On the Ecommerce Reports

The settings are on **Settings → Property → Details**.

![The e-commerce Reporting and Currency settings on a Property's Details screen, with e-commerce Reporting overridden to On](images/v2/ecommerce-tracking/property-settings.png)

| Control | What it does |
|---|---|
| **e-commerce Reporting** | Shows the **Ecommerce** section in the report navigation, and an **Ecommerce** tab of revenue metrics on reports such as **Channels**. Off by default |
| **Currency** | The ISO 4217 code revenue is reported in, such as USD or EUR. A purchase that names no currency is recorded in this one. `USD` by default. The line under it says how revenue in other currencies is added |
| **Override** | Sets the value for this Property. Off, the Property follows the installation's value. See [[Settings\|v2-Settings#how-a-value-is-inherited]] |

Purchases are recorded whether the reports are on or not.

## What Your Site Must Send

The order confirmation page sends each purchase with the tracker's `trackPurchase` command, and a refund is sent with `trackRefund`. See [[Javascript Tracker|v2-Javascript-Tracker#trackpurchase]] for the calls.

| A purchase carries | |
|---|---|
| A transaction id | **Required.** The order's id from your store. Without it, nothing is sent |
| A value | The order's value **without** tax and shipping. This is its revenue |
| Tax and shipping | Optional, each on its own |
| A currency | Optional. Without it, the page's `setCurrency`, else the Property's **Currency** |
| Items | Optional. The products ordered, each with its id or name, price and quantity |

Amounts are written as a price is, `59.98`, not `5998`.

A purchase whose transaction id the Profile already has is not recorded again. Transaction ids are compared case-sensitively: `AB12` and `ab12` are two orders.

## Currency

Reports show revenue in the Property's **Currency**. Revenue recorded in another currency is added as it was reported, without conversion: €19.99 on a USD Property adds $19.99. With the [[Currency Conversion|v2-Currency-Conversion]] module active, it is converted at the European Central Bank's daily rates instead. To see how much of a total each currency added, add the **Currency** dimension to a report's table.

## The Ecommerce Reports

![The Ecommerce overview report](images/v2/ecommerce-tracking/ecommerce-report.png)

| Report | What it shows |
|---|---|
| **Overview** | A trend of **Sessions**, **Transactions**, **Revenue**, **Ecommerce Conversion Rate**, **Revenue Per Session** and **Average Order Value**, charting transactions first; Revenue by Channel, Top Orders and Revenue by Source |
| **Revenue** | Revenue by day, and by attributed channel |
| **Transactions** | Each order by its transaction ID, with its revenue, tax and shipping; refunds and net revenue |
| **Average Order Value** | Revenue per transaction, by day and by attributed channel |
| **Conversion Rate** | The share of sessions with a transaction, by day and by attributed channel |

Revenue is credited to the session's attributed channel and source. See [[Channels and Attribution|v2-Channels-and-Attribution#three-ways-to-credit-a-visit]]. **Traffic → Model Comparison** shows the same revenue by the channel that first acquired each user. The metrics are listed on [[Metrics and Dimensions|v2-Metrics-and-Dimensions#ecommerce]].

A goal event definition triggered by purchases takes each purchase's revenue as its value when it has none of its own. See [[Goals|v2-Goals#value]].

## Roles and Permissions

| To | Who |
|---|---|
| Read the Ecommerce reports | Anyone who can view reports on the Property |
| Turn on **e-commerce Reporting**, or set the Property's **Currency** | Administrators |

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| Revenue was the order total as sent | Revenue excludes tax and shipping. A purchase migrated from 1.x keeps its 1.x total as its revenue |
| **e-commerce Reporting** per Profile | Per Property. The upgrade turns it on for each Property where any Profile had it on |
| **Products**, **Product SKUs**, **Product Categories**, **Visits To Purchase** and **Days To Purchase** reports | Removed |
| `addTransaction`, `addTransactionLineItem` and `trackTransaction` | Still work. `addTransaction`'s total includes tax and shipping, and its revenue is the total less both |
