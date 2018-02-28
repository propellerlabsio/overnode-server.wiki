**Warning: the following steps will destroy the existing contents of whatever database you are working on.**

## Step 1: Backup your local database

Unless your local database is totally corrupted, you may wish to back it up before proceeding.  Run `pg_dump` with the appropriate parameters to make a back up.  E.g.:
```
pg_dump --format=c --dbname=overnode --username=overnode --password=overnode --file=overnode_local_dump.backup
```

## Step 2: Identify list of overnode tables

While logged in to the overnode database **with the overnode user** using `psql`, run the following statement:

```
SELECT table_name
  FROM information_schema.tables
 WHERE table_schema='public'
   AND table_type='BASE TABLE';
```

You should see a list of tables like the following:

```
      table_name
----------------------
 knex_migrations
 knex_migrations_lock
 peer
 block
 sync
 transaction
 output
 output_address
 input
(9 rows)
```

## Step 3: Drop all overnode tables

Use `psql` to drop the database tables you found in Step 2. Due to foreign keys / db constraints you may need to adjust the order you drop these but, at the time of writing, the following works:
```
drop table knex_migrations;
drop table knex_migrations_lock;
drop table peer;
drop table sync;
drop table output_address;
drop table output;
drop table input;
drop table transaction;
drop table block;
```

## Step 4: Restore from server backup file

Run pg_restore adjusting the parameters as appropriate, e.g.:
```
pg_restore --format=c --dbname=overnode --username=overnode --password=overnode --file=20180228071518.backup
```
Login to `psql` selecting the `overnode` database and as the `overnode` user and execute the backupfile with `\i '<path and filename>`.

This will probably take a very long time...