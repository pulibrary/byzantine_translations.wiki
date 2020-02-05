# Create Lando Drupal 8 site for conversion
  1. `mkdir byzantine8`
  1. `cd byzantine8`
  1. `lando init   --source remote   --remote-url https://www.drupal.org/download-latest/tar.gz   --remote-options="--strip-components 1"   --recipe drupal8   --webroot .   --name byzantine8`
  1. `lando start`
  1. `lando composer require "drush/drush:^9.7.1"`
  1. update sites.php to have the database info `vi sites/default/settings.php`
     ```
     $databases = array (
       'default' =>
       array (
         'default' =>
         array (
           'database' => 'drupal8',
           'username' => 'drupal8',
           'password' => 'drupal8',
           'host' => 'database',
           'port' => '3306',
           'driver' => 'mysql',
           'prefix' => '',
         ),
       ),
     );

     ```
  1. create minimal site for import
     ```
      lando drush --yes site-install minimal --site-name='byzantine 8' --site-mail='hello@example.com' --account-name='admin' --account-mail='admin@example.com' --account-pass='admin'
     ```
  1. Update lando config to have the legacy database `vi .lando.yml`
     ```
     name: byzantine8
     recipe: drupal8
     services:
       legacy:
         type: mysql
     config:
       webroot: .
     ```
   1. rebuild machine
      ```
      lando destroy
      lando start
      ```
   1. load the legacy database into the machine
      ```
      lando db-import --host legacy dump.sql
      ```
   1. install the migration package into composer
      ```
      chmod +w sites/default
      chmod +w sites/default/*
      lando composer require "drupal/migrate_plus"
      lando composer require "drupal/migrate_tools"
      lando drush --yes en migrate_plus migrate_tools migrate_upgrade
      ```
     