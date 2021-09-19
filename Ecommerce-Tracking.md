OWA can track e-commerce transactions that visitors make on your web sit or via third party payment systems such as PayPal.

## Overview

To track e-commerce transactions you must use OWA's commerce tracking methods as outlined below. These methods exist in both the [[Tracker|javascript Tracker]] and OWA's <code>owa_client</code> PHP class.

1. _Describe the E-commerce Transaction_ - using the <code>addTransaction</code> method to tell OWA about the overall e-commerce transaction including it's unique order id, the total amount, total tax, and total shipping.

2. _Add Line Items to the Transaction_ - using the <code>addTransactionLineItem</code> method, tell OWA about the line items that make up this transaction. A good way to think of line items is as the rows on a paper invoice that describe the products being purchased, their unit prices and the quantities being ordered. Like offline transactions that might occur at a grocery store, a single e-commerce transaction can contain multiple products each of which is represented in OWA as it's own transaction line item. Line items are stored in OWA associated with their parent transaction using the ''order id'' supplied when you described the transaction.

3. _Track the Transaction_ - using the <code>trackTransaction</code> method, will send the transaction and it's line items to OWA for processing.

4. _Turn on E-commerce reporting for your site_ - you need to turn on e-commerce reporting for each site that you want to see the reports and metrics. This is a site setting and can be accessed by visiting  ''Administration -> Tracked Sites -> your site -> settings'' in OWA's interface.

## Example

```javascript
<!-- Start Open Web Analytics Tracker -->
<script type="text/javascript">
//<![CDATA[
var owa_baseUrl = 'http://your.domain.com/path/to/owa/';
var owa_cmds = owa_cmds || [];
owa_cmds.push(['setSiteId', '67b3053d792527f6b62e55b20453ad2c']);
owa_cmds.push(['trackPageView']);
owa_cmds.push(['trackClicks']);
owa_cmds.push(['trackDomStream']);
owa_cmds.push(['addTransaction', 
           'order123', // the id of the order, comes from your ecommerce system -required
           'test-app',  // the source or store name that originated the transaction
           '100.50', // the total amount of revenue - required
           '1.25', // amount of tax
           '3.50',  // amount of shipping
           'paypal', // transaction gateway name
           'United States', // country
           'CA', //state
           'Palo Alto' //city
]);
owa_cmds.push(['addTransactionLineItem', 'order123', 'SKU123', 'widget', 'things', 10.00, 5]);
owa_cmds.push(['addTransactionLineItem', 'order123', 'SKU456', 'widget', 'things', 10.10, 5]);
owa_cmds.push(['trackTransaction']);

(function() {
	var _owa = document.createElement('script'); _owa.type = 'text/javascript'; _owa.async = true;
	_owa.src = owa_baseUrl + 'modules/base/js/owa.tracker-combined-min.js';
	var _owa_s = document.getElementsByTagName('script')[0]; _owa_s.parentNode.insertBefore(_owa, _owa_s);
}());
//]]>
</script>
<!-- End Open Web Analytics Code -->		
```


## Tracking Delayed E-commerce Transactions

The PHP version of <code>addTransaction</code> method contains two additional arguments that allow you to record transactions that happened in prior sessions. Use the <code>$page_id</code> and <code>$original_session_id</code> parameters when playing e-commerce transactions into OWA that could not be fully authorized during the user's web request. This sometimes happens when a credit card provider has non-real-time card authorization (such as PayPal IPN). 

To record relayed transactions you must store the user's OWA ''session id'' and the full URL of the "success" or "thank you" page that the user saw at the time that they perform the transaction so that they can be passed  into <code>addTransaction</code> at a later time. You can retrieve the user's session_id from their session cookie using PHP:

```php
$session_id = owa_coreAPI::getStateParam('s', sid');
```

or using the OWA javascript method <code>getState</code> like so:

```javascript
var session_id = OWA.util.getState('s', 'sid');
```

== Tracking E-commerce Event via the log.php REST Interface ==

You can use OWA's REST based logging interface to record ecommerce transactions by posting them to <code>log.php</code>. The following example shows the name value pairs necessary to use that interface for tracking an ecommerce transaction and a single line item:

```
http://domain/path/to/owa/log.php?
		owa_event_type=ecommerce.transaction&
		owa_ct_order_id=foo&
		owa_ct_order_source=foo&
		owa_ct_total=100.23&
		owa_ct_tax=10.21&
		owa_ct_shipping=20.11&
		owa_ct_gateway=paypal&
		owa_page_url=some_encoded_url&
		owa_ct_line_items[0][li_order_id]=foo&
		owa_ct_line_items[0][li_sku]=foo&
		owa_ct_line_items[0][li_product_name]=foo&
		owa_ct_line_items[0][li_category]=foo&
		owa_ct_line_items[0][li_unit_price]=10.34&
		owa_ct_line_items[0][li_quantity]=10&
		owa_original_session_id=some_session_id&
                owa_siteId=yoursiteid
```