# WEB
...

# API

## Database
### Migrations - changes to DB Schema
Since `v1.8.0` ([#130](https://github.com/aFaneca/myfin/issues/130)), we started using [Phinx](https://phinx.org/) to manage database migrations, alongside [Phinx Migrations Generator](https://odan.github.io/phinx-migrations-generator/) to auto-generate the migration file after very change.  

Here's how to proceed after making a change to a schema of the DB:  
1. Run `vendor/bin/phinx-migrations generate`
2. Set migration name, when promped
3. Enter `y` when prompted if you wish to overwrite the schema file
3. Wait for generation. After completed, you'll be able to find the newly-created migration file in the db/migrations directory
4. Run `vendor/bin/phinx migrate`

_Note: Before merging the release PR into master, make sure to delete all old migration files. Only keep those relevant for this specific release._
 