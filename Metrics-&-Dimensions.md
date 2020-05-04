Below is the base list of Metrics and Dimensions supported by OWA. Not all metrics may be combined with all dimensions. See the Allowed Combinations for allowed combinations.

## Metrics

The most basic unit of measure; a single number, or percentage calculated by counting specific events such as a visit, click, or viewing of a web page. Metrics are often a whole number (Visits = 12,398), but not necessarily (Total Sales= $52,126.37). Some metrics can be summed across time (File Downloads) while others cannot (Average Time Spent per Visit).

Some metrics are calculated utilizing other metrics. These “Calculated Metrics” are usually expressed as a percentage or ratio (Click Through Rate = 0.15%., or Pages Per Visit = 1.34).


|Name            | Description                                                                 | Group           |
|----------------|-----------------------------------------------------------------------------|-----------------|
|`pageViews`       |The number of times a page (an analyst-definable unit of content) was rendered and supposedly viewed by a user.                                                                              | request, session |
|`visits`          |A visit is an interaction, by an individual user, with consisting of one or more requests for an analyst-definable unit of content (i.e. "page view"). Also commonly referred to as a "Session".|request, session | 
|`uniqueVisitors`  |The number of unique individual people with one or more visits.              |all facts | 
|`visitors`        |The number of unique individual people with one or more visits.              |request, session | 
|`newVisitors`     |The number of Unique Visitors with activity including a first-ever Visit.    |session |
|`repeatVisitors`  |The number of Unique Visitors with activity consisting of two or more Visits |session |
|`bounces`         |Visits that consist of one page view.                                        |session |
|`bounceRate`      |Single page view visits divided by entry pages.                              |session |
|`visitDuration`   |The length of time spent between the start and end of a visit. Calculated using the first and last timestamps of pageViews occurring during a visit window.                                                                      |session |
|`uniquePageViews` |The number of distinct pages viewed during a visit.            |request|               
|`pagesPerVisit`   |Page Views divided by Visits.                                                 |request, session |
|`actions`         |A generic analyst-defined event performed by a user.                          |action |
|`uniqueActions`   |The number of unique action types performed.            |action |
|`actionsValue`    |The total value of all actions.           |action |
|`feedRequests`    |            |feed_request |
|`feedreaders`     |            |feed_request |
|`feedSubscriptions`|           |feed_request |
|`goal{1-10}Completions`|The number of times a particular goal was completed.          |session |
|`goal{1-10}Starts`   |The number of times a particular goal was started.          |session |
|`goal{1-10}Value`    |The total value of a particular goal.            |session |
|`goalCompletionsAll` |The number of times all goals were completed.          |session |
|`goalStartsAll`   |The number of times all goals were started.           |session |
|`goalValueAll`    |The total value of all goals.            |session |
|`goalConversionRateAll`| The rate that all goals are completed as calculated by all completions divided by all starts.     |session |
|`goalAbandonRateAll`|The rate that all goals are abandoned.          |session |
|`transactions`    |The total number of e-commerce transactions.            |transaction, session |
|`transactionsRevenue`|The total revenue associated with all e-commerce transactions.         |transaction, session |
|`taxRevenue`      |The total tax revenue associated with all e-commerce transactions.            |transaction, session  |
|`shippingRevenue` |The shipping revenue associated with all e-commerce transactions.            |transaction, session  |
|`revenuePerTransaction`|The average revenue per transaction.       |transaction, session  |
|`revenuePerVisit` |The average revenue per visit.           |transaction, session  |
|`ecommerceConversionRate`|The rate that visits result in an e-commerce transaction.     |transaction, session  |
|`uniqueLineItems` |The total number of unique product line items associated with all transactions.            |trasaction, session |
|`lineItemRevenue` |The total revenue for all product line items in all transactions.            |transaction, session  |
|`lineItemQuantity`|The total quantity of product line items in all transactions            |transaction, session  |
|`domClicks`       |A dom click is a the act of "clicking" or touching a dom element on a web page or interface.                      |clicks |

## Dimensions 

Metrics are typically calculated by performing an aggregate count of all events of a particular type that occur on a website. However, metrics can also be calculated by only counting a subset of events generated by a particular group, or segment, of visitors (i.e., Repeat Visitors).

This is where dimensions come into play. Dimensions are data properties that are used to describe events. They are usually expressed as text (such as the URL of a web page, or day of the week) but can also sometimes also be expressed as numbers. 

|Name            | Description                                                                 | Group           |
|----------------|-----------------------------------------------------------------------------|-----------------|
|`date`          |A date string in YYYYMMDD format (e.g. 20200415)   |                 |
|`day`           |The day of the month (1-31) ||
|`month`         |The month of the year (1-12) ||
|`year`          |The year (e.g. 2020) ||
|`dayofweek`     |The day of the week (1-7) ||
|`dayofyear`     |The day of the year (1-365) ||
|`weekoftheyear` |The week of the year (1-52) ||
|`siteId`        |The id of the tracked website. ||
|`siteDomain`    |The domain of the tracked website. ||
|`siteName`      |The real name of the tracked website. ||
|`visitorId`     |The id of the visitor. ||
|`userName`      |A generic string used to store the user name of the visitor. ||
|`userEmail`     |A generic string used ot store the the email address of the visitor. ||
|`isRepeatVisitor` |A boolean indicating if the visitors has had to two or more visits. ||
|`isNewVisitor`  |A boolean indicating if the visitor has only had one visit. ||
|`sessionId`     |The id of the visit/session. ||
|`entryPageurl`  |The url of the page first viewed during a visit. ||
|`entryPagePath` |The path portion of the URL of the page first viewed during a visit. ||
|`entryPageTitle`|The title of the page first viewed during a visit. ||
|`entryPageType` |The page type of the page first viewed during a visit. ||
|`exitPageurl`   |The url of the page last viewed during a visit. ||
|`exitPagePath`  |The path of the page last viewed during a visit. ||
|`exitPageTitle` |The title of the page last viewed during a visit. ||
|`exitPageType`  |The page type of the page last viewed during a visit. ||
|`timeSinceLastVisit` | |session|
|`daysSinceFirstVisit` | | all fact|
|`priorVisitCount` | | all fact|
|`pagesViewsInVisit` ||
|`revenueInVisit` | |session|
|`itemRevenueInVisit` | |session|
|`shippingRevenueInVisit` | |session|
|`taxRevenueInVisit` | | session|
|`transactionsInVisit` | |session|
|`itemQuantityInVisit` | |session|
|`distinctItemsInVisit`| |session|
|`goalsInVisit`| |session|
|`goalStartsInVisit`|session|
|`goalValueInVisit` |session|
|`browserVersion` | ||
|`browserType`    | ||
|`osType`         | ||
|`language`       | ||
|`city`           | ||
|`country`        | ||
|`latitude`       | ||
|`longitude`      | ||
|`countryCode`    | ||
|`stateRegion`    | ||
|`ipAddress`      | ||
|`medium`       | ||
|`source`       | ||
|`campaign`       | ||
|`ad`       | ||
|`adType`       | ||
|`referralPageUrl`       | ||
|`referralPageTitle`       | ||
|`referralSearchTerms`       | ||
|`referralLinkText`       | ||
|`isSearchEngine`       | ||
|`referralWebSite`       | ||
|`latestAttributions`       | ||
|`priorPageUrl`       | ||
|`priorPageType`       | ||
|`pageUrl`       | ||
|`pagePath`       | ||
|`pageTitle`       | ||
|`actionName`       | ||
|`actionGroup`       | ||
|`actionLabel`       | ||
|`productName`       | ||
|`productSku`       | ||
|`productCategory`       | ||
|`transactionOriginator`       | ||
|`transactionId`       | ||
|`transactionGateway`       | ||
|`daysToTransaction`       | ||
|`visitsToTransaction`       | ||
|`timestamp`       | |transaction|
|`domElementId`       | |click|
|`domElementName`       | |click|
|`domElementTag`       | |click|
|`dom_element_class`       | |click|
|`feedType`       | |feeds|
|`customVarName{1-10}`       | |all facts|
|`customVarValue{1-10}`       | |all facts|

## Combinations

## Notes

