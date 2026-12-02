> **This page documents OWA 1.x. It has been superseded by the 2.0 documentation: see [[Home|Home]].**

Documentation for **Open Web Analytics Server** and the **JavaScript Tracker**.

Every page is listed in the sidebar. This page is a starting point for the most
common tasks.

- Tracking a _WordPress_ site: see the [WordPress plugin](https://github.com/Open-Web-Analytics/owa-wordpress-plugin).
- Tracking from _PHP_: see the [OWA PHP SDK](https://github.com/Open-Web-Analytics/owa-php-sdk).

## Install and upgrade

| | |
|---|---|
| [[Technical Requirements\|v1-Technical-Requirements]] | What OWA needs to run. |
| [[Installation\|v1-Installation]] | Install from a release package. |
| [[Installing from Github\|v1-Installing-from-Github]] | Install from source, which needs a build step. |
| [[Updating\|v1-Updating]] | Upgrade an existing installation, including version-specific notes. |
| [[Troubleshooting\|v1-Troubleshooting]] | When something does not work. |

## Track a website

| | |
|---|---|
| [[Javascript Tracker\|v1-Javascript-Tracker]] | The tracker, its methods and options. |
| [[Campaign Tracking\|v1-Campaign-Tracking]] | Attributing visits to campaigns. |
| [[Conversion Tracking\|v1-Conversion-Tracking]] | Goal events and funnels. |
| [[E-commerce Tracking\|v1-Ecommerce-Tracking]] | Transactions and line items. |
| [[Action Tracking\|v1-Action-Tracking]] | Arbitrary events you define. |

## Analyze the data

| | |
|---|---|
| [[Reports\|v1-Reports]] | The reports OWA ships, and how to open one. |
| [[Custom Reports\|v1-Custom-Reports]] | Building your own. |
| [[Metrics & Dimensions\|v1-Metrics-&-Dimensions]] | Everything that can be measured and grouped by. |
| [[REST API\|v1-REST-API]] | Reading data out over HTTP. |

## Run an installation

| | |
|---|---|
| [[Keeping an Install Healthy\|v1-Keeping-An-Install-Healthy]] | What needs to keep happening, and how to check it. |
| [[Command Line Interface (CLI)\|v1-Command-Line-Interface-(CLI)]] | Every command, including `instance-info`. |
| [[Scheduled Jobs\|v1-Scheduled-Jobs]] | The one cron entry, and the jobs it runs. |
| [[Organizations, Properties and Profiles\|v1-Organizations-Properties-and-Profiles]] | How a tracked site is described. |
| [[User Permissions\|v1-User-Permissions]] | Roles and capabilities. |
| [[Partitioning Fact Tables\|v1-Partitioning-Fact-Tables]] | Retention and table size. |

## Extend OWA

| | |
|---|---|
| [[Framework Overview\|v1-Framework-Overview]] | How the pieces fit together. |
| [[Creating A New Module\|v1-Creating-A-New-Module]] | Module layout and registration. |
| [[Entities\|v1-Entities]] | Objects that persist to the database. |
| [[Metrics\|v1-Metrics]] | Declaring what can be measured. |
| [[Report Definitions\|v1-Report-Definitions]] | Reports as JSON. |
| [[Event Handlers\|v1-Event-Handlers]] · [[Filters\|v1-Filters]] | Hooking into the pipeline. |
| [[Schema Updater\|v1-Schema-Updater]] | Changing a module's tables after release. |
| [[Testing\|v1-Testing]] | Running and writing the test suites. |
