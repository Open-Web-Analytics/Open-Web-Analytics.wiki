Steps to release a new version of OWA:

1. merge master into the Release Branch

2. `composer install --no-dev --optimize-autoloader --prefer-dist --no-interaction`

3. Update version in owa_env.php (can this be automated??)

3. Create new tag in Github


Steps to build a new owa.tracker:

Steps to build a new owa.reporting:

