# This instructions became outdated and will be updated soon. In the meantime, if you need help setting up re:dash, please feel free to contact Arik (@arikfr) directly.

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

2. Create a new Heroku application:

   ```bash
   $ heroku create [APPNAME]
   Creating ancient-springs-2474... done, stack is cedar
   http://rd-demo.herokuapp.com/ | git@heroku.com:rd-demo.git
   ```

3. Either export app name (in this case `rd-demo`) as HEROKU_APP, or add `--app [APPNAME]` to every heroku command.

   ```bash
   $ export HEROKU_APP=rd-demo
   ```

4. Install necessary addons:

   ```bash
   $ heroku addons:add redistogo:nano
   Adding redistogo:nano on ancient-springs-2474... done, v3 (free)

   $ heroku addons:add heroku-postgresql:dev
   Adding heroku-postgresql:dev on ancient-springs-2474... done, v4 (free)
   ```
   (see [limitations](#limitations))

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
   * `REDASH_CONNECTION_ADAPTER`, `REDASH_CONNECTION_STRING`: data source connection settings (see: [re:dash    connection adapter options](https://github.com/EverythingMe/redash/wiki/re:dash-connection-adapter-options) for details).
   * `REDASH_GOOGLE_APPS_DOMAIN`: Google Apps domain you want to authenticate with. _**If you leave this empty, anyone will be able to access your re:dash instance**_.
   * `REDASH_ADMINS`: comma separated list of users (email addresses) you want to be admins in the system.
   * `REDASH_COOKIE_SECRET`: some random secret string to sign your cookies with.
   * `REDASH_DATABASE_URL`: copy the value of Heroku postgres database you created before (type `heroku    config` to get it).
   * `REDASH_STATIC_ASSETS_PATH`: leave as in the example.
   * `REDASH_WORKERS_COUNT`: leave as is. Tweak it if necessary (the more workers, the more queries run in parallel).


6. Push the config to Heroku:

   ```bash
   $ heroku config:push
   Config in .env written to rd-demo
   ```

7. Find the URL to the latest re:dash release from the [releases page](https://github.com/EverythingMe/redash/releases) and push it to your Heroku instance:

   ```bash
   $ heroku push https://github.com/EverythingMe/redash/releases/download/v0.3.6%2Bb352/redash.0.3.6.b352.tar.gz
     [...]
   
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

11. When you have only one dyno (like in this case), Heroku kills your dyno when it is inactive (doesn't receive external traffic) for over an hour. To avoid this, setup (a free) account on [UptimeRobot](http://uptimerobot.com/) and set it to ping your instance.

###Limitations 
* The RedisToGo nano instance has only 5MB. This should be enough, but we currently don't evict old keys so the Redis memory usage will keep growing. To be notified when this will be resolved, watch [issue #106](https://github.com/EverythingMe/redash/issues/106).
* The Heroku Postgres free plan is limited to 10K rows. This should be enough for small usage, but eventually you will probably grow beyond this (every query you make is a row, every query result cached is a row, ...). Also at the moment we re:dash stores all query results it ever had, but in the UI you can only access the latest. Cleanup mechanism is in planning; to be notified when it will be ready, watch [issue #107](https://github.com/EverythingMe/redash/issues/107).

  If you would like to grow beyond this limitation, you can either switch to one of the other plans Heroku offers or use Amazon RDS service.

###Help

Something not working? Ask on IRC (#redash on [Freenode](http://www.freenode.net/)) or send an email to the [mailing list (Google Group)](https://groups.google.com/forum/#!forum/redash-users).