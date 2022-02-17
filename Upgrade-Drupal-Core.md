1. SSH to libphp-prod
1. On the machine
```
sudo su drupal
cd /var/www/apps/byzantine
drush upc
```
4. Unstage any changes to the .htaccess file. Since the site runs at library.princeton.edu/byzantine a rewrite rule with that path is needed in .htacess. 
5. Bring site up in browser. If it works commit the changes and push to git. 



