## Server Operating System

OWA should run fine under both UNIX and most Windows operating systems. However, more extensive testing has been done on UNIX operating systems.

## PHP

We **strongly** recommend that you use PHP 7.2 or later. OWA v1.7.3 requires a minimum of PHP 7.2.

### Required php.ini Directives
Certain PHP configuration settings create problems for OWA installations. The following is a list of INI settings that should be avoided:
* ''safe mode'' directive must be set to "off'.

### Required PHP Extensions

* The appropriate database extensions (''mysql'', ''mysqli'', etc.) are required so that PHP can access the OWA database.

## Composer

OWA uses Composer to manage package dependancies. Composer is needed if you plan [[checkout and install from Github|Installing from GitHub]].

## npm / webpack

Node package manager (npm) and the webpack package is used to package OWA's JavaScript libraries. This is only required if you plan on doing JavaScript development.

## Database

OWA requires MySQL 4.1 or later.

At this time, OWA requires that MySQL's "strict mode" be disabled.

## Web Browsers

OWA supports all major versions of most web browsers including Opera, Safari, Firefox, Chrome and Internet Explorer. Certain OWA visualizations require Firefox 3.5 or later.

## WordPress

OWA's WordPress plugin requires WordPress version 2.8 or later.

## MediaWiki

OWA's MediaWiki plugin requires MediaWiki v1.15.x or later.
