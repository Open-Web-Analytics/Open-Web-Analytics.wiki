Maxmind GeoIP is a module that will perform geo-location lookups of a visitor's Ip address using the Maxmind GeoLite2 City database or the Maxmind GeoIP City/Isp/Org Web Service.

The module requires explicit activation in order to include geolocation data in tracking requests.

## Installation

This module can be activated from either the CLI or Administrative interface.

GeoLite2 City Database Configuration

The Maxmind GeoLite2 City databse file must be downloaded from the Maxmind web (https://dev.maxmind.com/geoip/geoip2/geolite2/) and placed in a Maxmind data directory that you create within OWA's data directory (e.g. /pathto/owa/owa-data/maxmind/GeoLite2-City.mmdb).

Alternatively, if you already have this database installed on your server, you may specify an alternate path for OWA to use by setting the `OWA_MAXMIND_DATA_DIR` constant in your owa-config.php. For example:

`define( 'OWA_MAXMIND_DATA_DIR', '/path/to/maxmind/data/dir/');`

## Maxmind GeoIP City/Isp/Org Web Service Configuration

The module may be configured to use the Maxmind City/Isp/Org Web Service instead of a local database. To use this web service you must first purchase a web service license key from Maxmind at http://www.maxmind.com/app/web_services.

Once you have obtained a key, you will need to set two settings by adding the following to your owa-config.php configuration file:

`$this->set('maxmind_geoip', 'lookup_method', 'geoip_city_isp_org_web_service');`
`$this->set('maxmind_geoip', 'ws_license_key', 'YOUR_LICENSE_KEY');`