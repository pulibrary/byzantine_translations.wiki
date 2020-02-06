## Set the directory
1. Add lando file `vi .lando.yml`

   ```
   name: <site you are migrating>
   recipe: drupal8
   services:
     appserver:
       run:
         - composer install
         - drush --yes site-install minimal --site-name='Byzantine 8 upgrade' --site-mail='hello@example.com' --account-name='admin' --account-mail='admin@example.com' --account-pass='admin'
     legacy:
       type: mysql
   config:
     webroot: .
   tooling:
     setup:
       service: appserver
       description: sets up the machine for migration
       cmd:
         - composer require "drush/drush:^9.7.1"
         - composer require "drupal/migrate_plus"
         - composer require "drupal/migrate_tools"
         - drush --yes en migrate migrate_drupal migrate_drupal_ui
   ```
1. Add composer file `wget -O composer.json https://gist.githubusercontent.com/carolyncole/8c8db274ca9e19a1549467cb8ca1e554/raw/0ed504985b1bac6f29ed216b93f1e1097e854c9b/composer.json`
1. Add a settings.php
   ```
   mkdir sites
   mkdir sites/default
   wget -O sites/default/settings.php2 https://gist.githubusercontent.com/carolyncole/a01dff9c0bb337c8532e4fa181a4eab9/raw/b1109841743dffb157997ee61171593dcc9cb62b/settings.php
   ```
1. start lando `lando start`
1. Update file permissions
   ```
   chmod +w sites/default
   chmod +w sites/default/*
   ```
1. Setup the site `lando setup`
1. get login link `lando drush uli` and got to it in the web browser substites `http://<site you are upgrading>.lndo.site` for `http://default`
1. get dump of legacy database
1. import the legacy database to lando `lando db-import --host legacy dump.sql`
1. run migration ui test by opening http://<site you are upgrading>.lndo.site/upgrade
   * database host `legacy`
   * database user `mysql`
   * database password `mysql`
