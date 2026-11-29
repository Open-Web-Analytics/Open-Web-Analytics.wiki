> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]].

The Currency Conversion module (`currency_conversion`) converts revenue recorded in other currencies into each Property's **Currency**, at the European Central Bank's daily euro reference rates. It ships with OWA and is off until activated. Without it, revenue in another currency is added as reported (see [[Ecommerce Tracking|v2-Ecommerce-Tracking#currency]]).

## Activating it

**Settings → Server configuration → Modules**, or

```bash
php cli.php cmd=activate module=currency_conversion
```

Activating creates the `owa_exchange_rate` table. The first run of the `fetch-exchange-rates` job loads every rate since January 1999. To load them straight away:

```bash
php cli.php cmd=fetch-exchange-rates
```

Deactivating the module stops the job and the conversion. The table and its rates are kept, and activating the module again uses them.

## The rates

The rates are the ECB's euro foreign exchange reference rates, fetched from `www.ecb.europa.eu` by the server that runs the scheduler (`full`, see [[Server Roles|v2-Server-Roles]]):

| File | Fetched |
|---|---|
| `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist.xml`, every day since 4 January 1999 | When `owa_exchange_rate` is empty, or with `--history` |
| `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml`, the last 90 days | Daily, by the `fetch-exchange-rates` job, at a time each installation derives |

Reading them needs PHP's `xmlreader` extension, which PHP enables by default. Every day and currency in the file is stored. A rate the ECB has corrected is rewritten; an unchanged one is not. The ECB publishes about 30 currencies, on working days, at around 16:00 CET.

```bash
php cli.php cmd=fetch-exchange-rates             # the last 90 days, or every day when the table is empty
php cli.php cmd=fetch-exchange-rates --history   # every day since 1999
```

A failed fetch is logged at notice and retried as the job's retry policy says (see [[Scheduled Jobs|v2-Scheduled-Jobs]]). **System health** shows the job's last run under **Recurring jobs**, and the latest day with rates under **Exchange rates**.

`owa_exchange_rate` holds one row per day and currency:

| Column | |
|---|---|
| `currency` | ISO 4217 code |
| `day` | `yyyymmdd`, the day the ECB published the rate for |
| `rate` | The currency's units to one euro: `1.0817` for USD means €1 = $1.0817 |
| `source` | `ecb` |
| `fetched_at` | When the row's rate was written, in Unix seconds |

## What is converted

Every metric whose data type is currency: **Revenue**, **Tax**, **Shipping**, **Refund Amount** and **Goal Value**, and the metrics calculated from them, such as **Net Revenue** and **Average Order Value**.

Each event's amount is converted from its own currency to the Property's at the rates of the day before the event's day. Over a weekend or holiday, that is the last earlier day the ECB published:

```
amount in the Property's currency = amount × rate(Property's currency) ÷ rate(event's currency)
```

The euro's rate is 1. ¥1000 on a USD Property, with EUR/USD at 1.0817 and EUR/JPY at 160.12, adds 1000 × 1.0817 ÷ 160.12 = $6.76. Each event's amount is rounded once, to a whole cent (or the Property currency's minor unit).

Reports convert when they are run, so a rate fetched later applies to the events before it as well.

## What is added as reported

An amount is added as reported, with its decimals corrected to the Property's currency, when:

- the Property's **Currency** is not one the ECB publishes;
- the event's currency is not one the ECB publishes;
- there is no rate for the currency on any day before the event's day.

¥1000 added as reported on a USD Property is $1000.00. An amount with no currency, or in the Property's currency, is added as it is.

The Property's Details screen says under **Currency** which applies: "Conversion is on: revenue in other currencies is converted at the European Central Bank's daily reference rate.", or that the currency is not one the ECB publishes. A currency counts as published when it is the euro or has a rate in `owa_exchange_rate`.
