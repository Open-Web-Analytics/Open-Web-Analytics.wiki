> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Ecommerce Tracking|Ecommerce-Tracking]].

OWA records orders as `purchase` events and refunds as `refund` events, in `owa_event_raw` beside every other event. The **Ecommerce** reports add them up per Property.

## Turning on the Ecommerce reports

On the Property's **Details** screen (**Settings** > **Property** > **Details**):

| Setting | What it does | Default |
|---|---|---|
| **e-commerce Reporting** (`enableEcommerceReporting`) | Shows the **Ecommerce** section in the report navigation and adds e-commerce metrics to reports | Off |
| **Currency** (`currencyISO3`) | The ISO 4217 code revenue is recorded and reported in. A purchase that names no currency is recorded in this one | `USD` |

Purchases are recorded whether the reports are on or not. Reading the Ecommerce reports needs the `view_reports_ecommerce` capability.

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

The 1.x commands still work, and send the same `purchase` event:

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

`addTransactionLineItem` before `addTransaction` does nothing.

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

`tax`, `shipping` and `currency` are taken as on a purchase.

## Currency

The currency of a purchase or refund is the first of: its own `currency`, the page's `setCurrency`, the Property's **Currency**.

```javascript
owa_cmds.push( [ 'setCurrency', 'EUR' ] );
```

OWA converts each amount into the currency's minor units as it arrives (cents for USD, none for JPY) and stores whole numbers.

## Each order is recorded once

A purchase whose transaction id the Profile already has is not stored again, so a reloaded receipt page does not count twice. The check is per Profile, and only for a purchase that has a transaction id. Two copies that arrive at the same moment can both be stored.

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

## Purchases sent from your server

A purchase or refund can be sent to `log.php` from your server, for example from a payment provider's webhook. See [[Invocation|v2-Invocation#sending-events-to-logphp]] for the request format. A server-side purchase or refund must carry:

| Key | Value |
|---|---|
| `e_t` | `purchase` or `refund` |
| `site` | The Profile ID |
| `v_id`, `s_id` | The visitor id and session id of the visit the order belongs to. An event without both is dropped |
| `o_id` | The transaction id |
| `o_val`, `o_tax`, `o_shp`, `o_cur` | Value, tax, shipping and currency, in major units |
| `o_items` | The line items as JSON text, such as `[{"item_id":"SKU-1","price":19.99,"quantity":2}]`, or as bracketed keys: `o_items[0][item_id]=SKU-1&o_items[0][price]=19.99` |

```
https://analytics.example.com/log.php?e_t=purchase&site=REPLACE_WITH_YOUR_SITE_ID&v_id=5193824766512093847&s_id=7340012938475610234&o_id=T-1001&o_val=59.98&o_tax=4.90&o_shp=5.99&o_cur=USD&o_items=%5B%7B%22item_id%22%3A%22SKU-1%22%2C%22price%22%3A19.99%2C%22quantity%22%3A2%7D%5D
```

- **The ids.** Read them from the visitor's cookies while the visitor is on your site: `vid` in the `owa_v` cookie and `sid` in the `owa_s_<site id>` cookie, both JSON. Store them with the order.
- **The time.** OWA stamps the event with the time it arrives. A purchase sent the next day is counted on the next day.
- **No session lookup.** 1.x's `original_session_id` is not read. The purchase is stored with the session id it carries, and copies nothing from that session.
- **Spam detection.** Under **Strict**, a server request that forwards a current browser's user agent without the browser's `Sec-Fetch-*` headers scores 5.0, and the default threshold blocks it. See [[Invocation|v2-Invocation#spam-detection]].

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
| — | `trackRefund`, and the **Refunds**, **Refund Amount** and **Net Revenue** metrics |
| A reloaded receipt page could record the order twice | One purchase per transaction id per Profile |
| Billing city, state and country | Discarded |
| `owa_original_session_id` for a delayed transaction | Not read. Send the visit's visitor id and session id |
| **Products**, **Product SKUs**, **Product Categories**, **Visits To Purchase** and **Days To Purchase** reports | No 2.0 equivalent |
