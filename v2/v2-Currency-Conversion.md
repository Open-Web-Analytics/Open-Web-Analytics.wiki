> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]].

The Currency Conversion module converts revenue recorded in other currencies into each Property's **Currency**, at the European Central Bank's daily euro reference rates. It ships with OWA and is off until activated. Without it, revenue in another currency is added as reported (see [[Ecommerce Tracking|v2-Ecommerce-Tracking#currency]]).

## Turning it on

Select **Activate** beside **Currency Conversion** on **Settings → Server configuration → Modules**, or run:

```bash
php cli.php cmd=activate module=currency_conversion
```

The first run of the daily `fetch-exchange-rates` job loads every rate since January 1999. To load them straight away, run `php cli.php cmd=fetch-exchange-rates`.

Deactivating the module stops the job and the conversion. The rates are kept, and activating it again uses them.

## The Property's currency

The **Currency** setting on **Settings → Property → Details** is the currency the Property's revenue is reported in. The line under it says whether revenue in other currencies is converted, or added as reported because the module is off or the ECB does not publish that currency.

![The Property's Currency setting, with conversion on](images/v2/currency-conversion/property-currency.png)

## On System health

**Settings → Server configuration → System health** shows the latest day with rates under **Exchange rates**, and the job's last run under **Recurring jobs**. A failed fetch is retried as the job's retry policy says; see [[Scheduled Jobs|v2-Scheduled-Jobs#retries]].

![The Exchange rates section of System health](images/v2/currency-conversion/system-health.png)

## What is converted

Every currency metric: **Revenue**, **Tax**, **Shipping**, **Refund Amount** and **Goal Value**, and the metrics calculated from them, such as **Net Revenue** and **Average Order Value**.

Each event's amount is converted from its own currency to the Property's at the rates of the day before the event's day. Over a weekend or holiday, that is the last earlier day the ECB published:

```
amount in the Property's currency = amount × rate(Property's currency) ÷ rate(event's currency)
```

The rates are euro rates, and the euro's rate is 1. ¥1000 on a USD Property, with EUR/USD at 1.0817 and EUR/JPY at 160.12, adds 1000 × 1.0817 ÷ 160.12 = $6.76. Each amount is rounded once, to a whole cent (or the Property currency's minor unit).

Reports convert when they are run, so a rate fetched later applies to earlier events too.

An amount is added as reported, with its decimals corrected to the Property's currency, when the Property's currency or the event's is not one the ECB publishes, or there is no rate for it on any day before the event's day. ¥1000 added as reported on a USD Property is $1000.00. An amount with no currency, or in the Property's currency, is added as it is.

## The rates

The ECB publishes about 30 currencies, on working days, at around 16:00 CET. The server that runs the scheduler fetches them from `www.ecb.europa.eu` (see [[Server Roles|v2-Server-Roles]]):

| File | Fetched |
|---|---|
| `eurofxref-hist.xml`, every day since 4 January 1999 | When no rates are stored yet, or with `--history` |
| `eurofxref-hist-90d.xml`, the last 90 days | Daily, by the `fetch-exchange-rates` job |

```bash
php cli.php cmd=fetch-exchange-rates             # the last 90 days, or every day when none are stored
php cli.php cmd=fetch-exchange-rates --history   # every day since 1999
```

Reading them needs PHP's `xmlreader` extension, which PHP enables by default. A rate the ECB has corrected is rewritten.

## Roles and Permissions

Activating a module, and the Property's **Details** screen, are for administrators. See [[User Permissions|v2-User-Permissions]].
