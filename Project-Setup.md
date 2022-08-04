# Initial Setup
This project relies on PHP's Slim framework for its backend and there's where most of the initial setup will take place if you want to deploy this solution to your own server. Here's the steps:

1. Create a MySQL/MariaDB Database for myfin with the same structure as [depicted here](https://github.com/aFaneca/myfin/blob/master/model/myfin_model.mwb).
2. Upload this project into your server
3. Setup your webserver to work with slim ([Apache](http://www.slimframework.com/docs/v4/start/web-servers.html#apache-configuration) or [Nginx](http://www.slimframework.com/docs/v4/start/web-servers.html#nginx-configuration))
4. Setup your webserver to correctly resolve your web app (set its root to %YOUR_SERVER%/%YOUR_DOMAINS_DIR%/myfin/web)

# Maintenance
## Updating MyFin
...