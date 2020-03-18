Steps to release a new version of OWA:

1. Create new release branch `git checkout -b release-1.x.x`

2. Check out he master branch `git checkout master`

3. Merge master into the release branch: `git merge release-1.x.x`

4. Check the release branch: 

5. `composer install --no-dev --optimize-autoloader --prefer-dist --no-interaction`

6. Update version in owa_env.php (can this be automated??)

7. Commit changes and vendor/ to release branch: `git add... git commit...`

8. Push local changes: `git push`

9. Create new tag in Github interface using the release branch


Steps to build a new owa.tracker:

Steps to build a new owa.reporting:

