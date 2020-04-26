```
$ rails new rails_react_recipebook -T -d postgresql -T --webpack=react --skip-coffee
      create
      create  README.md
      create  Rakefile
.
.

├─ react@16.13.1
└─ scheduler@0.19.1
Done in 5.46s.
```

### Heroku Setup

```
$ heroku login
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
heroku: Press any key to open up the browser to login or q to exit:
Opening browser to https://cli-auth.heroku.com/auth/cli/browser/c9913028-9f64-4578-9382-c2eea28fd1d1
heroku: Waiting for login...
Logging in... done
.
.

$ heroku create react-rails-recipebook
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
Creating react-rails-recipebook... done
https://react-rails-recipebook.herokuapp.com/ | https://git.heroku.com/react-rails-recipebook.git


$ git push heroku feature:master
Enumerating objects: 248, done.
Counting objects: 100% (248/248), done.
Delta compression using up to 8 threads
Compressing objects: 100% (219/219), done.
Writing objects: 100% (248/248), 282.17 KiB | 3.13 MiB/s, done.
Total 248 (delta 79), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
.
.
```

### Other useful heroku commands

```
$ heroku apps:destroy
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
 !    WARNING: This will delete react-calculate including all add-ons.
 !    To proceed, type react-calculate or re-run this command with --confirm
 !    myapp

> myapp
Destroying react-rails-recipebook (including all add-ons)... done

$ sudo apt-get update && sudo apt-get upgrade heroku
[sudo] password for xxxx:
Hit:1 http://archive.ubuntu.com/ubuntu xenial InRelease
Get:2 http://security.ubuntu.com/ubuntu xenial-security InRelease [109 kB]
Get:3 https://cli-assets.heroku.com/apt ./ InRelease [2,879 B]
Hit:4 https://deb.nodesource.com/node_8.x xenial InRelease
Get:5 http://archive.ubuntu.com/ubuntu xenial-updates InRelease [109 kB]
Get:6 https://dl.yarnpkg.com/debian stable InRelease [17.1 kB]
.
.
.

$ heroku apps:rename react-rails-recipebook --app protected-coast-99868
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
Renaming protected-coast-99868 to react-calculate... done
https://react-calculate.herokuapp.com/ | https://git.heroku.com/react-calculate.git
Git remote heroku updated
 !    Don't forget to update git remotes for all other local checkouts of the
 !    app.
```

### DB migration on Heroku

```
$ heroku run rails db:migrate

Running rails db:migrate on react-rails-recipebook... starting, run.1143 (Free)
Running rails db:migrate on react-rails-recipebook... connecting, run.1143 (Free)
Running rails db:migrate on react-rails-recipebook... up, run.1143 (Free)
D, [2020-04-26T16:19:17.602395 #4] DEBUG -- :    (23.0ms)  CREATE TABLE "schema_migrations" ("version" character varying NOT NULL PRIMARY KEY)
D, [2020-04-26T16:19:17.618859 #4] DEBUG -- :    (12.2ms)  CREATE TABLE "ar_internal_metadata" ("key" character varying NOT NULL PRIMARY KEY, "value" character varying, "created_at" timestamp(6) NOT NULL, "updated_at" timestamp(6) NOT NULL)
D, [2020-04-26T16:19:17.629707 #4] DEBUG -- :    (2.0ms)  SELECT pg_try_advisory_lock(8060784764612748840)
D, [2020-04-26T16:19:17.662292 #4] DEBUG -- :    (1.0ms)  SELECT "schema_migrations"."version" FROM "schema_migrations" ORDER BY "schema_migrations"."version" ASC
I, [2020-04-26T16:19:17.665204 #4]  INFO -- : Migrating to CreateRecipes (20200425194512)
== 20200425194512 CreateRecipes: migrating ====================================
-- create_table(:recipes)
D, [2020-04-26T16:19:17.671822 #4] DEBUG -- :    (0.7ms)  BEGIN
D, [2020-04-26T16:19:17.684430 #4] DEBUG -- :    (10.9ms)  CREATE TABLE "recipes" ("id" bigserial primary key, "name" character varying NOT NULL, "ingredients" text NOT NULL, "instruction" text NOT NULL, "image" character varying DEFAULT 'https://raw.githubusercontent.com/do-community/react_rails_recipe/master/app/assets/images/Sammy_Meal.jpg', "created_at" timestamp(6) NOT NULL, "updated_at" timestamp(6) NOT NULL)
   -> 0.0143s
== 20200425194512 CreateRecipes: migrated (0.0146s) ===========================

D, [2020-04-26T16:19:17.694583 #4] DEBUG -- :   primary::SchemaMigration Create (0.9ms)  INSERT INTO "schema_migrations" ("version") VALUES ($1) RETURNING "version"  [["version", "20200425194512"]]
D, [2020-04-26T16:19:17.696340 #4] DEBUG -- :    (1.4ms)  COMMIT
D, [2020-04-26T16:19:17.716013 #4] DEBUG -- :   ActiveRecord::InternalMetadata Load (4.9ms)  SELECT "ar_internal_metadata".* FROM "ar_internal_metadata" WHERE "ar_internal_metadata"."key" = $1 LIMIT $2  [["key", "environment"], ["LIMIT", 1]]
D, [2020-04-26T16:19:17.733900 #4] DEBUG -- :    (0.7ms)  BEGIN
D, [2020-04-26T16:19:17.735600 #4] DEBUG -- :   ActiveRecord::InternalMetadata Create (1.0ms)  INSERT INTO "ar_internal_metadata" ("key", "value", "created_at", "updated_at") VALUES ($1, $2, $3, $4) RETURNING "key"  [["key", "environment"], ["value", "production"], ["created_at", "2020-04-26 16:19:17.725799"], ["updated_at", "2020-04-26 16:19:17.725799"]]
D, [2020-04-26T16:19:17.742174 #4] DEBUG -- :    (2.3ms)  COMMIT
D, [2020-04-26T16:19:17.744291 #4] DEBUG -- :    (1.3ms)  SELECT pg_advisory_unlock(8060784764612748840)

```

### DB seed on Heroku

```
$ heroku run rails db:seed

Running rails db:seed on react-rails-recipebook... starting, run.8075 (Free)
Running rails db:seed on react-rails-recipebook... connecting, run.8075 (Free)
Running rails db:seed on react-rails-recipebook... up, run.8075 (Free)
D, [2020-04-26T16:20:07.077894 #4] DEBUG -- :    (1.5ms)  SELECT "schema_migrations"."version" FROM "schema_migrations" ORDER BY "schema_migrations"."version" ASC
.
.
```

### Update Heroku

```
$ heroku update
heroku: Updating CLI...
heroku: Updating CLI from 7.35.0 to 7.39.5...
```