## Server Operating System

OWA should run fine under both UNIX and most Windows operating systems. However, more extensive testing has been done on UNIX operating systems.

## Web Server

**Apache HTTP Server 2.x** is supported. OWA can run under nginix, however you may need to convert the rules contained in OWA's `.htaccess` file into nginx location config rules.

## PHP

**PHP 8.2 or later** is required. OWA is tested against PHP 8.2, 8.3, and 8.4.

### Required PHP Extensions

* `mysqli` for database access.

## Databases

* **MySQL 5.7 or later** is supported. OWA should run fine under any MySQL compatible storage engine such as MariaDB or AWS Aurora.

At this time, OWA requires that MySQL's `strict mode` be disabled.

## Web Browsers

**All modern web browsers** are supported. This includes Safari, Firefox, and Chrome.

## Development Requirements 

The following requirements are only necessary if you plan to [[checkout and install OWA from Github|Installing from GitHub]].

### Composer

OWA uses Composer to manage package dependancies.

### npm / webpack

Node package manager (npm) and the webpack package (>5.0.0) is used to package OWA's JavaScript libraries.