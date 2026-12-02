## WordPress

The [OWA WordPress integration plugin](https://wordpress.org/plugins/open-web-analytics/) adds OWA tracking to a WordPress site or multisite network. Its setup and options are documented in the [plugin's wiki](https://github.com/Open-Web-Analytics/owa-wordpress-plugin/wiki). From version 2.5.0 the plugin detects whether the server runs 1.x or 2.0 and shows only that version's settings. With 2.0 it asks for an [[application password|Application-Passwords]].

### What a 2.0 server provides to a plugin

| A plugin needs | 2.0 provides |
|---|---|
| Telling 2.0 from 1.x | `GET base/v2/profiles` without credentials. 2.0 answers with its [JSON envelope](REST-API#responses), `data` and `error`, and with a 401 also sends `WWW-Authenticate: Bearer realm="OWA"`. 1.x has no v2 routes, and answers an unknown route with its own envelope (`requestId`, `httpResponse`) or an empty body |
| The tag | The Profile's tracking bundle, the file `public/tracker/<Profile ID>.js`. OWA's own tag loads it from OWA's address, or from `OWA_ASSETS_URL` when that is set. Only a Profile ID of up to 64 letters, digits, `_` and `-` has a bundle. The tag is on the Profile's **[[Tracking tag\|Tracking-Tag]]** screen |
| Commands queued before the bundle | Every command on [[Javascript Tracker\|Javascript-Tracker#commands]] |
| Tracker settings | Made in OWA, on the Profile's **Tracking tag** screen (`index.php?owa_do=base.sitesInvocation&owa_siteId=<Profile ID>`), and carried by the bundle. A plugin does not need to set them in the tag |
| A list of Profiles to choose from | [`GET base/v2/profiles`](REST-API#get-basev2profiles) on the REST API. It needs the `view_site_list` capability. `GET base/v1/sites` answers as it did in 1.x |
| Credentials for the REST API | An [[application password\|Application-Passwords]], sent in the `Authorization` header |
| The generic tracker | `public/base/dist/owa.tracker.js`, for the [[classic tag\|Tracking-Tag#the-classic-tag]]. Such a tag does not read the Profile's tag settings |

### Excluding signed-in users

A tag can queue [`pause`](Javascript-Tracker#pause) before the bundle. The tracker still applies the page's commands and sends nothing until `restart`.

## MediaWiki

OWA does not ship a MediaWiki plugin. Add the Profile's [[tag|Tracking-Tag]] to the wiki's pages, or send events from PHP: [[Sending Events|Sending-Events]] lists what the OWA PHP SDK can record on 2.0.

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| The plugin's **OWA server version** set to **1.x** | Set it to **2.x (beta)** |
| `setPageType( type )` | `setContentGroup( type )` |
| `setUserName( name )` | `setUserProperty( 'user_name', name )` |
| The REST API key and request signature | An application password. The key and signature are refused with a 401 |
| Tags in the 1.x style | Keep working with the [[generic tracker\|Tracking-Tag#changes-from-1x]] |
