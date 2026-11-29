> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Ecommerce Tracking|Ecommerce-Tracking]].

OWA records orders as `purchase` events and refunds as `refund` events, in `owa_event_raw` beside every other event. The **Ecommerce** reports add them up per Property.

## Turning on the Ecommerce reports

On the Property's **Details** screen (**Settings** > **Property** > **Details**):

| Setting | What it does | Default |
|---|---|---|
| **e-commerce Reporting** (`enableEcommerceReporting`) | Shows the **Ecommerce** section in the report navigation and adds e-commerce metrics to reports | Off |
| **Currency** (`currencyISO3`) | The ISO 4217 code revenue is recorded and reported in. A purchase that names no currency is recorded in this one | `USD` |

Purchases are recorded whether the reports are on or not. Reading the Ecommerce reports needs `view_reports`, as any report does.

## Recording a purchase

Queue `trackPurchase` on the order confirmation page:

```javascript
owa_cmds.push( [ 'trackPurchase', {
    transaction_id: 'T-1001',
    value:    59.98,
    currency: 'USD',
    tax:      4.90,
    shipping: 5.99,
    coupon:   'SPRING',
    affiliation: 'Web store',
    items: [
        { item_id: 'SKU-1', item_name: 'Blue mug', item_category: 'Kitchen', price: 19.99, quantity: 2 },
        { item_id: 'SKU-2', item_name: 'Tea towel', price: 20.00, quantity: 1 }
    ]
} ] );
```

| Key | Meaning |
|---|---|
| `transaction_id` | **Required.** The order's id from your store. Without it the tracker sends nothing |
| `value` | The order's value **excluding** tax and shipping |
| `currency` | ISO 4217 code. Overrides `setCurrency` and the Property's **Currency** |
| `tax` | The tax on the order |
| `shipping` | The shipping charge |
| `coupon` | A coupon applied to the whole order |
| `affiliation` | The store or source the order came from |
| `items` | The order's line items (below) |

Amounts are in major units, as a price is written: `59.98`, not `5998`.

Each item takes `item_id`, `item_name`, `item_category`, `item_brand`, `item_variant`, `coupon`, `price`, `quantity` and `discount`. Other keys are dropped. An item with neither `item_id` nor `item_name` is dropped.

### addTransaction, addTransactionLineItem and trackTransaction

These commands send the same `purchase` event:

```javascript
owa_cmds.push( [ 'addTransaction', 'T-1001', 'Web store', 70.87, 4.90, 5.99, 'card' ] );
owa_cmds.push( [ 'addTransactionLineItem', 'T-1001', 'SKU-1', 'Blue mug', 'Kitchen', 19.99, 2 ] );
owa_cmds.push( [ 'addTransactionLineItem', 'T-1001', 'SKU-2', 'Tea towel', 'Kitchen', 20.00, 1 ] );
owa_cmds.push( [ 'trackTransaction' ] );
```

| | `trackPurchase` | `addTransaction` |
|---|---|---|
| The amount sent | `value`: tax and shipping excluded | `total`: tax and shipping included. Revenue is the total less tax and shipping |
| Gateway | — | The sixth argument, stored as `gateway` |
| City, state, country | — | Accepted and discarded. Location comes from the visitor's IP address |
| Line items | `items` | `addTransactionLineItem( order_id, sku, product_name, category, unit_price, quantity )`, stored as `item_id`, `item_name`, `item_category`, `price` and `quantity` |

`addTransactionLineItem` before `addTransaction` does nothing, and so does one with neither a `sku` nor a `product_name`. An argument left out of `addTransaction` is not sent.

## Recording a refund

```javascript
owa_cmds.push( [ 'trackRefund', { transaction_id: 'T-1001' } ] );                // the whole order
owa_cmds.push( [ 'trackRefund', { transaction_id: 'T-1001', value: 19.99 } ] );  // an amount
owa_cmds.push( [ 'trackRefund', { transaction_id: 'T-1001',
    items: [ { item_id: 'SKU-1', price: 19.99, quantity: 1 } ] } ] );            // items
```

`transaction_id` is required. The amount refunded is the first of:

1. `value`, when given;
2. each item's `price` times its `quantity`;
3. the revenue of the purchase with that transaction id on the same Profile.

`tax` and `shipping` are taken as on a purchase. A refund's currency is the first of: its own `currency` or the page's `setCurrency`, the currency of the purchase with that transaction id, the Property's **Currency**.

## Currency

The currency of a purchase or refund is the first of: its own `currency`, the page's `setCurrency`, the Property's **Currency**.

```javascript
owa_cmds.push( [ 'setCurrency', 'EUR' ] );
```

OWA converts each amount into the currency's minor units as it arrives (cents for USD, none for JPY) and stores whole numbers. An amount that is not a number, such as `49,17`, is stored as empty: a purchase whose total is not a number has no revenue. Events other than purchases, refunds and goal events store no currency.

Reports show revenue in the Property's **Currency**. Revenue in another currency is added as reported, without conversion: ¥1000 on a USD Property adds $1000.00, and €19.99 adds $19.99. With the Currency Conversion module active, it is converted at the European Central Bank's daily reference rates instead (see [[Currency Conversion|v2-Currency-Conversion]]). An amount with no currency is in the Property's. Group a report by the **Currency** dimension (`currencyCode`) to see how much of the total each currency added. The Property's Details screen says under **Currency** how revenue in other currencies is added.

## Each order is recorded once

A purchase whose transaction id the Profile already has is not stored again. A reloaded receipt page is counted once. The check is per Profile, and only for a purchase that has a transaction id. Transaction ids are compared case-sensitively: `AB12` and `ab12` are two orders. A transaction id sent as the text `undefined` or `null`, as an older tracker's `addTransaction` did for an omitted id, is no transaction id. Two copies that arrive at the same moment can both be stored.

## What is stored

| Value | Where, in `owa_event_raw` |
|---|---|
| The transaction id | column `transaction_id` |
| Revenue: the value, or the total less tax and shipping | column `revenue`, minor units |
| Tax, shipping | columns `tax`, `shipping`, minor units |
| Currency | column `currency` |
| Line items | `params.items`, a JSON list |
| Coupon, affiliation, gateway | `params.coupon`, `params.order_source`, `params.gateway` |

Every property, with its wire key, is on [[Event Properties|v2-Event-Properties]].

## Goals on purchases

A goal event definition triggered by `purchase` with no value of its own takes each purchase's revenue as its value. See [[Goals|v2-Goals#value]].

## Reports

The **Ecommerce**, **Revenue**, **Transactions**, **Average Order Value** and **Conversion Rate** reports are listed on [[Reports|v2-Reports#ecommerce]]. They credit revenue by attributed channel and source, as described on [[Channels and Attribution|v2-Channels-and-Attribution]]. Their metrics are on [[Metrics and Dimensions|v2-Metrics-and-Dimensions#ecommerce]].

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| `ecommerce.transaction` events, in `owa_commerce_transaction_fact` and `owa_commerce_line_item_fact` | `purchase` events in `owa_event_raw`, with their items in `params.items`. 1.x transactions are migrated: see [[Upgrading from 1.x\|Upgrading-from-1.x]] |
| Revenue was the order total as sent | Revenue excludes tax and shipping: the `value`, or `addTransaction`'s total less tax and shipping. A purchase migrated from 1.x keeps 1.x's total as its revenue |
| Amounts stored times 100, whatever the currency | Amounts stored in the currency's minor units, with the currency beside them |
| **e-commerce Reporting** per Profile | Per Property. The upgrade turns it on for each Property where any Profile had it on |
| **Products**, **Product SKUs**, **Product Categories**, **Visits To Purchase** and **Days To Purchase** reports | No 2.0 equivalent |
