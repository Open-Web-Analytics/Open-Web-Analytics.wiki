Documentation for **Open Web Analytics Server** and the **JavaScript Tracker**.

Every page is listed in the sidebar. This page is a starting point for the most
common tasks.

- Tracking a _WordPress_ site: see the [WordPress plugin](https://github.com/Open-Web-Analytics/owa-wordpress-plugin).
- Tracking from _PHP_: see the [OWA PHP SDK](https://github.com/Open-Web-Analytics/owa-php-sdk).

## Install and upgrade

| | |
|---|---|
| [[Technical Requirements]] | What OWA needs to run. |
| [[Installation]] | Install from a release package. |
| [[Installing from Github\|Installing-from-Github]] | Install from source, which needs a build step. |
| [[Updating]] | Upgrade an existing installation, including version-specific notes. |
| [[Troubleshooting]] | When something does not work. |

## Track a website

| | |
|---|---|
| [[Javascript Tracker]] | The tracker, its methods and options. |
| [[Campaign Tracking]] | Attributing visits to campaigns. |
| [[Conversion Tracking]] | Goal events and funnels. |
| [[E-commerce Tracking\|Ecommerce-Tracking]] | Transactions and line items. |
| [[Action Tracking]] | Arbitrary events you define. |

## Analyze the data

| | |
|---|---|
| [[Reports]] | The reports OWA ships, and how to open one. |
| [[Custom Reports\|Custom-Reports]] | Building your own. |
| [[Metrics & Dimensions\|Metrics-&-Dimensions]] | Everything that can be measured and grouped by. |
| [[REST API]] | Reading data out over HTTP. |

## Run an installation

| | |
|---|---|
| [[Keeping an Install Healthy\|Keeping-An-Install-Healthy]] | What needs to keep happening, and how to check it. |
| [[Command Line Interface (CLI)]] | Every command, including `instance-info`. |
| [[Scheduled Jobs]] | The one cron entry, and the jobs it runs. |
| [[Organizations, Properties and Profiles\|Organizations-Properties-and-Profiles]] | How a tracked site is described. |
| [[User Permissions]] | Roles and capabilities. |
| [[Partitioning Fact Tables\|Partitioning-Fact-Tables]] | Retention and table size. |

## Extend OWA

| | |
|---|---|
| [[Framework Overview\|Framework-Overview]] | How the pieces fit together. |
| [[Creating A New Module\|Creating-A-New-Module]] | Module layout and registration. |
| [[Entities]] | Objects that persist to the database. |
| [[Metrics]] | Declaring what can be measured. |
| [[Report Definitions\|Report-Definitions]] | Reports as JSON. |
| [[Event Handlers]] · [[Filters]] | Hooking into the pipeline. |
| [[Schema Updater\|Schema-Updater]] | Changing a module's tables after release. |
| [[Testing]] | Running and writing the test suites. |
