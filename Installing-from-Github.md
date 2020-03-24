# Installing OWA from a Github Branch

You can install OWA directly from a branch on Github. Here are the steps:

1. Clone the repository: `git clone https://github.com/Open-Web-Analytics/Open-Web-Analytics.git`
2. Choose a branch or tag: `git checkout the-branch-name`
3. Run Composer to fetch all dependencies: `composer install` or if you are installing into a production environment `composer install --no-dev --optimize-autoloader --prefer-dist --no-interaction`

# Installing releases from a Binary Distribution

Each release page in Github has binaries for that release which can be downloaded and installed by hand. There are two type of binaries:
1. Source Code - this is the source code of the release without any 3rd party dependancies. Once you install the source code you must then also run composer (see above) in the OWA directory to fetch necessary dependencies.  
2. Packaged - this distribution includes all the 3rd party dependancies required by the release. Use this binary if you do not want to deal with composer and just want a fully packaged distribution. 

Note: Releases prior to 1.6.6 did not require packaging so the Source Code binary is the only one available.