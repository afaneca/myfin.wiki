# Initial Setup
This project relies on PHP's Slim framework for its backend and there's where most of the initial setup will take place if you want to deploy this solution to your own server. Here's the steps:

1. Upload this project into your server (using `git clone` is the recommended path)
2. Setup your webserver to work with slim ([Apache](http://www.slimframework.com/docs/v4/start/web-servers.html#apache-configuration) or [Nginx](http://www.slimframework.com/docs/v4/start/web-servers.html#nginx-configuration))
3. Setup your webserver to correctly resolve your web app (set its root to %YOUR_SERVER%/%YOUR_DOMAINS_DIR%/myfin/web)
4. Create `.env` file in `[PROJECT_DIR]/api/public/` with the following structure: 
~~~
DB_TABLE="[DB_NAME]"
DB_USER="[DB_USER]"
DB_PW="[DB_PASSWORD]"
DB_PORT="[MYSQL_PORT]"
~~~
5. Install dependencies:  
5.1. `cd` into project root directory  
5.2 Run `cd [PROJECT_DIR]/myfin/api`  
5.3 Run `composer install`  
6. Generate initial DB schema:  
6.1 Run `cd [PROJECT_DIR]/myfin/api/public`  
6.2 Run `../vendor/bin/phinx migrate`  

# Maintenance
## Updating MyFin
1. `cd` into project root directory
2. Run `git add ./`
3. Run `git stash`
4. Run `git pull`
5. Run `git stash apply`
6. Run `cd [PROJECT_DIR]/myfin/api`
7. Run `composer install`
8. Run `cd public/`
9. Run `../vendor/bin/phinx migrate`