# Installing OWA from a Github Branch

You can install OWA directly from a branch on Github. Here are the steps:

1. Clone the repository: `git clone https://github.com/Open-Web-Analytics/Open-Web-Analytics.git`
2. Choose a branch or tag: `git checkout the-branch-name`
3. Run Composer to fetch all dependencies: `composer install` or if you are installing into a production environment `composer install --no-dev --optimize-autoloader --prefer-dist --no-interaction`
4. Run `npm run build` to build the javascript packages from source. See OWA's npm build process documentation for more info.

`npm run build` is **required, not optional**. The built assets live in `public/`,
which is not committed to the repository — a fresh clone has no JavaScript or CSS
at all, and the install wizard will render unstyled and inert without it. A binary
release, by contrast, ships `public/` already built.

Then follow the [[Installation]] steps from the install wizard onwards, including
[[the cron entry|Scheduled-Jobs]] that OWA's periodic maintenance runs from. Note
that PHP 8.2 or later is required; see [[Technical Requirements|Technical-Requirements]].

For more information on installing composer in your environment see: [[Composer install docs|https://getcomposer.org/doc/00-intro.md]]

For more information about how the OWA Git repository is structured see: [[OWA Git and Github|OWA-Git-Github]] 

# Installing releases from a Binary Distribution

Binary distributions for each release can be found on the [[Releases|https://github.com/Open-Web-Analytics/Open-Web-Analytics/releases]] page. The binary distribution is includes all the 3rd party dependancies required by the release. Use this binary if you do not want to deal with composer and just want a fully packaged distribution.