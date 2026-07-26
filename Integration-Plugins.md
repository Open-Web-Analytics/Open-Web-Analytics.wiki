## WordPress

If you are using OWA in connection with WordPress, install the [OWA WordPress integration plugin](https://wordpress.org/plugins/open-web-analytics/) from the WordPress's plugin repository. Documentation and instructions can be found in the [plugin's Github repository](https://github.com/Open-Web-Analytics/owa-wordpress-plugin/).

## MediaWiki

**NOTE:** The OWA MediaWiki plugin will disable all of mediawiki's content caching features. This is needed to track mediawiki pages at this time.

- [Download](https://github.com/Open-Web-Analytics/Open-Web-Analytics/releases) the latest OWA distribution or check it out of the Git repository.
- Move the entire OWA folder into MediaWiki's extensions folder.
- Add the following line of PHP to the bottom of MediaWiki's `LocalSettings.php` file:

  ```php
  require_once('extensions/owa/mw_plugin.php');
  ```

- Navigate to MediaWiki's list of Special pages
- Click on the Open Web Analytics Special page
- Follow on-screen instructions to install OWA.