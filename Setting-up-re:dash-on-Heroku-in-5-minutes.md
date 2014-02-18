###Prerequisites:

1. Heroku account
2. [Heroku toolbelt](https://toolbelt.heroku.com/)

###Steps:

1. Install necessary Heroku cli plugins:

   ```bash
   $ heroku plugins:install git://github.com/ddollar/heroku-config.git
   Installing heroku-config... done

   $ heroku plugins:install https://github.com/ddollar/heroku-push
   Installing heroku-push... done
   ```

2. Create new Heroku application:

   ```bash
   $ heroku create [APPNAME]
   Creating ancient-springs-2474... done, stack is cedar
   http://rd-demo.herokuapp.com/ | git@heroku.com:rd-demo.git
   ```

3. Either export app name (in this case `rd-demo`) as HEROKU_APP or add to each heroku command `--app [APPNAME]`.

   ```bash
   $ export HEROKU_APP=rd-demo
   ```

4. Install necessary addons:

   ```bash
   $ heroku addons:add redistogo:nano
   Adding redistogo:nano on ancient-springs-2474... done, v3 (free)
   Use `heroku addons:docs redistogo` to view documentation.
   $ heroku addons:add heroku-postgresql:dev
   Adding heroku-postgresql:dev on ancient-springs-2474... done, v4 (free)
   Attached as HEROKU_POSTGRESQL_CRIMSON_URL
   Database has been created and is available
    ! This database is empty. If upgrading, you can transfer
    ! data from another database with pgbackups:restore.
   Use `heroku addons:docs heroku-postgresql` to view documentation.
   ```
   (see below for limitations)

5. Create .env configuration file. Use the following as a template:

   ```
   REDASH_REDIS_URL=
   REDASH_CONNECTION_ADAPTER=pg
   REDASH_CONNECTION_STRING=user= password host= port= dbname=
   REDASH_GOOGLE_APPS_DOMAIN=
   REDASH_ADMINS=
   REDASH_COOKIE_SECRET=
   REDASH_DATABASE_URL=postgres://
   REDASH_STATIC_ASSETS_PATH=/app/rd_ui/dist/
   REDASH_WORKERS_COUNT=2
   ```   
   * `REDASH_REDIS_URL`: copy the `REDISTOGO_URL` value (type `heroku config` to get it).
   * `REDASH_CONNECTION_ADAPTER`, `REDASH_CONNECTION_STRING`: data source connection settings (see: [[re:dash    connection adapter options]] for details).
   * `REDASH_GOOGLE_APPS_DOMAIN`: Google Apps domain you want to authenticate with. *If you leave this empty,    anyone will be able to access your re:dash instance*.
   * `REDASH_ADMINS`: comma separated lists of users (email addresses) you want to be admins in the system.
   * `REDASH_COOKIE_SECRET`: some random secret string to sign your cookies with.
   * `REDASH_DATABASE_URL`: copy the value of Heroku postgres database you created before (type `heroku    config` to get it).
   * `REDASH_STATIC_ASSETS_PATH`: leave as in the example.
   * `REDASH_WORKERS_COUNT`: leave as is. Tweak it if necessary (the more workers, the more queries run in parallel).


6. Push the config to Heroku:

   ```bash
   $ heroku config:push
   Config in .env written to rd-demo
   ```

7. Find the URL to the latest release of re:dash from the [releases page](https://github.com/EverythingMe/redash/releases) and push it to your Heroku instance:

   ```bash
   $ heroku push https://github.com/EverythingMe/redash/releases/download/v0.3.2%2Bb126/redash.0.3.2.b126.tar.gz
   Launching build process... done
   Preparing app for compilation... done
   Fetching buildpack... done
   Detecting buildpack... done, Buildkit+Python
   Fetching cache... empty
   Compiling app...
     Compiling for Python
   
     [...]
   
   Putting cache... done
   Creating slug... done
   Uploading slug... done
   Success, slug is https://api.anvilworks.org/slugs/...
   Releasing to rd-demo... ........done, v7
   ```

8. Create the metadata database:

   ```bash
   $ heroku run "./manage.py database create_tables"
   ```

9. Verify that your app is running:

   ```bash
   $ heroku ps
   === web (1X): `honcho start -f Procfile.heroku -p $PORT`
   web.1: up 2014/02/17 22:18:53 (~ 6s ago)
   ```

10. Open the app: `heroku open`. Login and start querying!

###Limitations 
* Redis - 5MB
* Postgres - 10K rows.

###Help

Something not working? Ask on IRC (#redash on Freenode) or send email to the mailing list.