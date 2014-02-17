Prerequisites:
1. Heroku account
2. Heroku toolbelt

Steps:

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
```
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

##Limitations 

Redis - 5MB
Postgres - 10K rows.