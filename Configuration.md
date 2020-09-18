OWA can be configured in a variety of ways to meet the needs of your application(s).

## Configuration File

_owa-config.php_ is OWA's main configuration file. This file can be created manually prior to an installation by simply copying <code>owa-config-dist.php</code> to <code>owa-config.php</code> in the same directory.

This configuration file is where OWA gets information about the database that it should connect to as well as a few other global configuration settings.

### Configuration Constants

The following convenience constants are included in your config file and should be used to setup certain aspects of your OWA instance. 

_OWA_PUBLIC_URL
This is the web URL of OWA's base directory. This value must always end with a "/" (e.g. http://yourdomain/path/to/owa/).

_OWA_ERROR_HANDLER_
This setting controls which of OWA's [[error handlers]] should be used. This value defaults to "production". Set this to "development" if you are trying to [[Debugging|debug]] OWA.

_OWA_LOG_PHP_ERRORS_
This will log all of PHP's errors/notices to OWA's <code>errors.txt</code> log file. This is handy for [[Debugging|debugging OWA]].

_OWA_CACHE_OBJECTS_
This settings turns on and off OWA's object caching system.

### Changing other Settings

Instance wide configuration values can be set via the configuration file. To set a value use the <code>$this->set()</code> method and pass it the following arguments: 

* name of the module that houses the setting your wish to change
* the key (or name) of the setting
* the value you wish to change it to. 

For example:

```php
$this->set('base, 'mailer-from', 'owa@myinstance.com');
```

## Base Module Configuration Settings

The default values for the base modules configuration settings are located in the following file: ...modules/base/classes/settings.php

## Settings Management Screen

Many of OWA's settings can be controlled via the Settings Management user interface. This screen is accessed from within the OWA user interface and allows Administrators to customize many of OWA's default settings and behavior.

## Changing Settings from within PHP Code

All of OWA's settings can be accessed and changed using the API methods <code>owa_coreAPI::getSetting()</code> and <code>owa_coreAPI::setSetting()</code> methods.
```php
owa_coreAPI::setSetting('modulename', 'somesetting', 'somevalue');
```

If you need to persist a setting to the database use the <code>owa_coreAPI::persistSetting()</code> method like so:

```php
owa_coreAPI::setSetting('modulename', 'somesetting', 'somevaluetobestored');
```

In addition to the these convenience methods, you can also access settings via OWA's global configuration object like so:

```php
// fetch the global config object
$config = owa_coreAPI::configSingleton();
// get a setting
$setting = $config->get('somemodule', 'somesetting');
// change a setting (just for the current PHP process)
$config->set('somemodule', 'somesetting', 'newvalue');
// change a setting and store it to the database
$config->persistSetting('somemodule', 'somesetting', 'newvalue');
$config->save();
```

## Enabling an Alternative SMTP Gateway 

OWA makes use of the popular [PHPMailer](https://github.com/PHPMailer/PHPMailer) library to send mail. PHPmailer will use the default Mail transfer Agent (MTA) defined in your php.ini file unless you specify an alternate. You can tell phphmailer to use a different MTA by adding the following config values can be added to owa-config.php file. 

```php
$this->set( 'base', 'mailer-host', 'your host');   
$this->set( 'base', 'mailer-port', 'your port');   
$this->set( 'base', 'mailer-use-smtp', true);   
$this->set( 'base', 'mailer-smtpAuth', true);   
$this->set( 'base', 'mailer-username', 'your user name');   
$this->set( 'base', 'mailer-password', 'your password');  
``` 

**Note:** see the [PHPMailer](https://github.com/PHPMailer/PHPMailer) documentation for what these config values mean.