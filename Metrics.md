Metrics are specialized objects within the OWA framework that are used to encapsulate the logic for producing analytic metrics like _page views_, _visits_, or _unique visitors_. Metrics can be used by developers to produce data that will show in reports or that is accessible via the data export API.

## Creating a New Metric

To create a new metric you'll need to create a new `owa_metric` class.

For example, the following class implements the pageViews metric on OWA's main _request_ table/entity:

```php
class owa_pageViews extends owa_metric {

	function __construct() {

		$this->setName('pageViews');
		$this->setLabel('Page Views');
		$this->setEntity('base.request');
		$this->setColumn('id');
		$this->setSelect(sprintf("count(distinct %s)", $this->getColumn()));
		$this->setDataType('integer');
		return parent::__construct();
	}
}
```

## Metric / Entity Relationship

Metrics are tied to a single entity (and thus database table) within OWA so that metric calculations do not inadvertently create joins across OWA's fact tables. Therefore it is necessary to implement and register multiple implementations of a metric if you want OWA to calculate the metric from different database tables.

This is typically used to achieve different metric combinations as well as when creating result sets from specialized summary tables.

## Location of Metric Classes

Metric classes must be housed in their own files located within the _metrics_ subdirectory of the module that registers them. For example:

```
/path/to/owa/modules/yourmodule/metrics/yourmetric.php
```

## Registering a New Metric

Metric implementations are registered in module class constructors using the `registerMetric` module method. For example:

```php
$this->registerMetric('pageViews', 'base.pageViews');
```

This example will register an implementation of the _pageViews_ metric. The second function argument is OWA file-location shorthand for using a metric class found in the base module's metric subdirectory in a file called _pageViews.php_.
