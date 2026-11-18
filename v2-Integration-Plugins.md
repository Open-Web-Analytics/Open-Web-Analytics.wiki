> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Integration Plugins|Integration-Plugins]].

## WordPress

The [OWA WordPress integration plugin](https://wordpress.org/plugins/open-web-analytics/) adds OWA tracking to a WordPress site or multisite network. Its setup and options are documented in the [plugin's GitHub repository](https://github.com/Open-Web-Analytics/owa-wordpress-plugin/). Its **OWA server version** setting chooses between **1.x** and **2.x (beta)**.

### What a 2.0 server provides to a plugin

| A plugin needs | 2.0 provides |
|---|---|
| The tag | The Profile's tracking bundle, the file `public/tracker/<Profile ID>.js`. OWA's own tag loads it from OWA's address, or from `OWA_ASSETS_URL` when that is set. A Profile ID of letters, digits, `_` and `-`, up to 64 characters, has a bundle. The tag is on the Profile's **Tracking tag** screen. See [[Tracking Tag\|v2-Tracking-Tag]] |
| Commands queued before the bundle | Every 2.0 command. The 1.x commands `setPageType` and `setUserName` still work: they set the content group and the `user_name` user property. See [[Javascript Tracker\|v2-Javascript-Tracker#deprecated-commands]] |
| Tracker settings | Made in OWA, on the Profile's **Tracking tag** screen (`index.php?owa_do=base.sitesInvocation&owa_siteId=<Profile ID>`), and carried by the bundle. A plugin does not need to set them in the tag |
| A list of Profiles to choose from | `GET /base/v1/sites` on the REST API. It needs the `view_site_list` capability |
| Credentials for the REST API | An [[application password\|v2-Application-Passwords]], sent in the `Authorization` header. A read-only one is enough for `GET`. The 1.x API key and request signature are refused with a 401 |
| The generic tracker | `public/base/dist/owa.tracker.js`, for tags in the 1.x style. Such a tag does not read the Profile's tag settings |

### Excluding signed-in users

A tag can queue `pause` before the bundle. The tracker still applies the page's commands and sends nothing until `restart`. See [[Javascript Tracker|v2-Javascript-Tracker#pause]].

## MediaWiki

OWA does not ship a MediaWiki plugin. Add the Profile's tag to the wiki's pages (see [[Tracking Tag|v2-Tracking-Tag]]), or send events from PHP: see [[Invocation|v2-Invocation]], which lists what the OWA PHP SDK can record on 2.0.
