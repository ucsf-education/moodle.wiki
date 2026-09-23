In this example, we are going to create a new stable branch called `UCSFCLE_502_STABLE`, which shares the same base as Moodle 5.2, `MOODLE_502_STABLE`.

# Environment Setup
## Clone from this [repo](https://github.com/ucsf-education/moodle)
```
git clone https://github.com/ucsf-education/moodle.git
cd moodle
```

## Set up these remotes and upstreams
```
git remote add upstream https://github.com/moodle/moodle.git
git remote add kaltura https://github.com/kaltura/moodle_plugin.git
git remote add ucsf-kaltura https://github.com/ucsf-education/kaltura-moodle_plugin.git

git fetch --all
```
After that you environment should look like this: (run `git remote -vv`)
```
kaltura	https://github.com/kaltura/moodle_plugin.git (fetch)
kaltura	https://github.com/kaltura/moodle_plugin.git (push)
origin	https://github.com/ucsf-education/moodle.git (fetch)
origin	https://github.com/ucsf-education/moodle.git (push)
ucsf-kaltura    https://github.com/ucsf-education/kaltura-moodle_plugin (fetch)
ucsf-kaltura    https://github.com/ucsf-education/kaltura-moodle_plugin (push)
upstream	https://github.com/moodle/moodle.git (fetch)
upstream	https://github.com/moodle/moodle.git (push)
```

# Create `UCSFCLE_502_STABLE`
## Find out the latest tag on `MOODLE_502_STABLE`, e.g. v5.2.2
We do not want the + version (e.g v5.2.2+) because it appeared to be less stable from past experience.
## Find out the latest 5.2 version
```
git tag --list 'v5.2.*'
```
## Create `UCSFCLE_502_STABLE` with the latest tag (in this example, we find v5.2.2 is the latest release)
```
git checkout v5.2.2
git checkout -b UCSFCLE_502_STABLE
git push --set-upstream origin UCSFCLE_502_STABLE
```
> If you're working with git worktree, you can run: `git worktree add -b UCSFCLE_502_STABLE UCSFCLE_502_STABLE v5.2.2` 

## Update `.github/workflows/push.yml` and `.github.com/workflows/composed.yml`
- Add `UCSFCLE_[0-9]+_STABLE` to `on:push:branches-ignore:` so that it won't trigger another run when we merge a pull request (because it has already run with the pull request before the merge).
- Configure it to run on pull request on our UCSFCLE branches. Add: 
```diff
   on:
     push:
       branches-ignore:
         - main
         - MOODLE_[0-9]+_STABLE
+        - UCSFCLE_[0-9]+_STABLE
... ...
+    pull_request:
+      branches:
+        - UCSFCLE_[0-9]+_STABLE
```
- Change the PHP version to match what we will use in production, under `jobs:PHPUnit:strategy:matrix:include`.
- Also, comment out PostgreSQL testing.
- Enable submodule checkout in `name: Checking out code from ${{ env.GITHUB_REF_SLUG }}`
```diff
  PHPUnit:
    ... ...
    steps:
      - name: Checking out code from ${{ env.GITHUB_REF_SLUG }}
        uses: actions/checkout@v4
+       with:
+         submodules: true
```

The final should look like this:
```diff
on:
  push:
    branches-ignore:
      - main
      - MOODLE_[0-9]+_STABLE
+     - UCSFCLE_[0-9]+_STABLE
  workflow_dispatch:
  ... ...
+ pull_request:
+      branches:
+        - UCSFCLE_[0-9]+_STABLE
... ...
jobs:
  Grunt:
    runs-on: ubuntu-24.04
    steps:
      - name: Checking out code
        uses: actions/checkout@v4
+# Do not run Grunt on submodules for now, until we are ready to fix these submodules
+#        with:
+#          submodules: true
  ... ...
  PHPUnit:
    ... ...
     strategy:
      fail-fast: false
      matrix:
        include:
        # MySQL builds always run with the lowest PHP supported version.
          - os: ubuntu-24.04
+           # We are only testing with PHP 8.4 (the version on production) instead of minimum supported version, 8.3.
+           php: 8.4
            extensions:
            db: mysqli
+         # Disable testing with PostgreSQL for now since we are not using it.
+         # # PostgreSQL builds always run with the highest PHP supported version.
+         # - os: ubuntu-24.04
+         #   php: 8.4
+         #   db: pgsql
    ... ...
    steps:
      ... ...
      - name: Checking out code from ${{ env.GITHUB_REF_SLUG }}
        uses: actions/checkout@v4
+       with:
+         submodules: true

```

## Add Kaltura's Plugins
Are we using our mirror repo? If the Kaltura's repo does not create a clean build, then yes, and follow the [instructions](https://github.com/ucsf-education/kaltura-moodle_plugin/wiki#instructions-to-rebase-from-kaltura) to **create a new `UCSFCLE_*_STABLE` branch, e.g. `UCSFCLE_502_STABLE` on our [mirror repo](https://github.com/ucsf-education/kaltura-moodle_plugin)**. Once it is created, come back and run these commands to merge to this branch:

```sh
git fetch ucsf-kaltura
git merge --no-commit -X ours --allow-unrelated-histories ucsf-kaltura/UCSFCLE_502_STABLE
```

Check the merge status (make sure no conflicts): `git status`

Then remove any additional workflow files, e.g. `github/workflows/moodle-ci.yml` and commit:
```sh
git rm --force .github/workflows/moodle-ci.yml
git commit
```

> If we are using the Kaltura repo (**which we are not for Moodle 5.2**), find out the tag that we want to use and follow the instructions below.
> 
> ### Find out the latest Kaltura tag for Moodle 5.2
> Kaltura names its tags with kaltura's version number first, follows by a hyphen and then the Moodle version, e.g. 4.5.3-5.2
> 
> ```sh
> # Run this to find out the latest tag for Moodle 5.2
> git tag --list '*-5.2'
> ```
> We found `4.5.4-5.2` to be the latest tag. Merge this tag to `UCSFCLE_502_STABLE`.
> ```sh
> git merge -X ours --allow-unrelated-histories 4.5.4-5.2
> ```

## Apply Moodle 5.2 core fixes and patches

- Merge/Cherry-pick* [MDL-87086](https://moodle.atlassian.net/browse/MDL-87086) for Moodle 5.2 on [@ctam:moodle/MDL-87086-MOODLE_502_STABLE](https://github.com/ctam/moodle/tree/MDL-87086-MOODLE_502_STABLE)
```sh
git cherry-pick 6535f1e1e61
```

- Merge/Cherry-pick* [MDL-88682](https://moodle.atlassian.net/browse/MDL-88682) for Moodle 5.2 on [@PhMemmel:moodle/MDL-88682-MOODLE_502_STABLE](https://github.com/PhMemmel/moodle/tree/MDL-88682-MOODLE_502_STABLE)
```sh
git remote add patch
git fetch patch
git merge patch/MDL-88682-MOODLE_502_STABLE
```
> *Sometimes, the merge branch contains Moodle’s additional updates (e.g., 5.2.2+), and we are currently at version 5.2.2. In such cases, we should use `git cherry-pick` instead of `git merge`.

## Add workflow to keep Moodle updated (automatically create PR for minor, 5.2.*, updates)
- Add `merge-latest-upstream-tag.yml`, e.g. https://github.com/ucsf-education/moodle/blob/UCSFCLE_501_STABLE/.github/workflows/merge-latest-upstream-tag.yml
```sh
git cherry-pick 9c815b5a6a7
```

- Add `merge-latest-upstream-tag-scheduled.yml`, e.g. https://github.com/ucsf-education/moodle/blob/UCSFCLE_501_STABLE/.github/workflows/merge-latest-upstream-tag-scheduled.yml

**DO NOT just copy the file, EDIT it for the current Moodle version**

## Add `.tugboat/config.yml`
```yml
services:
  webserver:
    image: "tugboatqa/php:8.3.6-apache"
    default: true
    checkout_path: "/var/www/moodle"
    depends_on:
      - db
    commands:
      init:
        - echo "****** initializing webserver *****"
        - echo "****** installing required php extensions *****"
        - apt-get update && apt-get install -y libzip-dev libldap2-dev libmemcached-dev libmsgpack-dev libpspell-dev unzip git libxml2-dev libcurl4-openssl-dev libxslt-dev
        - pecl install redis solr
        - docker-php-ext-install mysqli zip soap intl exif ldap ffi ftp gettext pspell shmop sockets sysvmsg sysvsem sysvshm xsl
        - docker-php-ext-enable redis solr

        - echo "****** initializing the submodules *****"        
        - git submodule update --init

        - echo "****** Setting php config variables ******"
        - echo "max_input_vars = 5000" >> /usr/local/etc/php/conf.d/ucsfcle.ini
        - echo "post_max_size = 2G" >> /usr/local/etc/php/conf.d/ucsfcle.ini
        - echo "upload_max_filesize = 2G" >> /usr/local/etc/php/conf.d/ucsfcle.ini
                       
        # Link the document root to the expected path.
        - ln -snf "$TUGBOAT_ROOT" "${DOCROOT}"
        
        #make required dirs and set permissions.
        - mkdir /var/www/moodledata
        - chmod 0777 /var/www/moodledata

      update:
        - echo "****** updating webserver *****"
        - composer install --optimize-autoloader --ignore-platform-req=ext-zip --ignore-platform-req=ext-intl
        - service apache2 start
      
      build:      
        - echo "****** building webserver *****"
        - chown www-data $DOCROOT
        - |
          sudo -u www-data php admin/cli/install.php \
          --non-interactive --agree-license --lang=en \
          --wwwroot=https://${TUGBOAT_DEFAULT_SERVICE_URL_HOST} \
          --dataroot=/var/www/moodledata \
          --dbtype=${MOODLE_DBTYPE} --dbhost=db --dbname=${MOODLE_DBNAME} --dbuser=${MOODLE_DBUSER} --dbpass=${MOODLE_DBPASS} --prefix=m_ \
          --adminuser=${MOODLE_DBADMIN_NAME} --adminpass=${MOODLE_DBADMIN_PASS} \
          --fullname=${TUGBOAT_PREVIEW_NAME} --shortname=PREVIEW --adminemail=${MOODLE_ADMIN_EMAIL}
        - chown -R root $DOCROOT
      
      online:
        - php admin/tool/generator/cli/maketestsite.php --size=S --bypasscheck
        
  db:
    image: "tugboatqa/mariadb:11.4.5"
    commands:
      init:
        - echo "*** intializing database service ***"
        - mariadb -e "SET GLOBAL character_set_server=utf8mb4;
          SET GLOBAL collation_server=utf8mb4_bin;
          SET GLOBAL innodb_file_per_table=ON;
          SET GLOBAL wait_timeout=28800;
          SET GLOBAL max_allowed_packet=1073741824;
          SET GLOBAL net_buffer_length=1048576;
          SET GLOBAL innodb_buffer_pool_size=1073741824;"
        
        - echo "max_allowed_packet=1073741824" >> /etc/mysql/conf.d/tugboat.cnf

        - export MYSQL_ROOT_PASSWORD=${MOODLE_DBPASS}
        - export MYSQL_DATABASE=${MOODLE_DBNAME}
        - export MYSQL_USER=${MOODLE_DBUSER}
        - export MYSQL_PASSWORD=${MOODLE_DBPASS}

        - mariadb -e "CREATE DATABASE IF NOT EXISTS ${MOODLE_DBNAME};
          GRANT ALL PRIVILEGES ON ${MOODLE_DBNAME}.* TO '${MOODLE_DBNAME}'@'%' IDENTIFIED BY '${MOODLE_DBPASS}';
          FLUSH PRIVILEGES;"
```

## Add a submodule

## Enable Dependabot by adding `.github/dependabot.yml`
Make sure update `target-branch` to this new branch, e.g. `UCSFCLE_502_STABLE`.

e.g. https://github.com/ctam/moodle/blob/UCSFCLE_501_STABLE/.github/dependabot.yml
```yml
version: 2

updates:
  - package-ecosystem: "gitsubmodule"
    directory: "/"
    schedule:
      interval: "daily"
      time: "05:00"
      timezone: "America/Los_Angeles"
      
    # Default cooldown is 3 days and the minimum for cooldown is 1 day. 
    # Override default cooldown to 1 day so we can decide cooldown period after PR review
    cooldown:
      default-days: 1
      
    # The limit on the number of maximum number of pull requests for version updates open at any time.
    open-pull-requests-limit: 10

    # PRs will target this branch (the branch in your repo)
    target-branch: "UCSFCLE_502_STABLE"
```

## Add `dependabot-submodule-tag-alignment.yml` workflow
e.g. https://github.com/ctam/moodle/blob/UCSFCLE_501_STABLE/.github/workflows/dependabot-submodule-tag-alignment.yml


---
---


# When this branch is ready for UTA testing, enable the followings as needed.

## Enable Sandbox deployment
Add this code to the end of `.github/workflow/push.yml`.
```yml

  DispatchSandboxDeploy:
    if: >
      github.event_name == 'push' &&
      github.repository == 'ucsf-education/moodle' &&
      github.ref_name == vars.SANDBOX_VERSION
    name: Deploy to Sandbox
    runs-on: ubuntu-latest
    needs: [Grunt]
    steps:    
      - name: CLE DevOps Repository Dispatch
        uses: peter-evans/repository-dispatch@v2
        with:
          token: ${{ secrets.DEPLOYMENT_AUTOMATION_PAT }}
          repository: ucsf-education/cle-devops
          event-type: moodle-sandbox-deploy
          client-payload: '{ "deploy_ref":"${{ vars.SANDBOX_VERSION }}", "destination":"moodle-sandbox" }'
```

## Enable Staging deployment
Add this file, `.github/workflows/stage-deploy.yml`
```yml
name: UCSFCLE Moodle Staging Deployment

on:
  pull_request_target:
    types: [closed]
    branches:
      - 'UCSFCLE_[0-9]+_STABLE'

jobs:
  dispatch-staging-deployment:
    if: github.repository == 'ucsf-education/moodle' && github.event.pull_request.merged == true
    name: Dispatch Moodle Deploy to Staging Environment
    runs-on: ubuntu-latest
    
    steps:   
      - name: Send Repository Dispatch
        uses: peter-evans/repository-dispatch@v2
        with:
          token: ${{ secrets.DEPLOYMENT_AUTOMATION_PAT }}
          repository: ucsf-education/cle-devops
          event-type: moodle-stage-deploy
          client-payload: >            
            {       
                "deploy_ref": "${{ github.event.pull_request.base.ref }}",
                "destination": "${{ github.event.pull_request.base.ref == github.event.repository.default_branch && 'moodle-stage' || 'moodle-ng-stage' }}", 
                "merged_pr": "${{ github.event.pull_request.number }}", 
                "merged_by": "${{ github.event.pull_request.merged_by.login }}"
            }
```
