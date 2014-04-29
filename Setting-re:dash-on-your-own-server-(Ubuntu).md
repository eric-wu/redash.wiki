# This instructions became outdated and will be updated soon. In the meantime, if you need help setting up re:dash, please feel free to contact Arik (@arikfr) directly.

This guide assumes you're running on Ubuntu 12.04 or newer. 

Also note that for production usage, you might want to tweak it a little:
1. Create a different non root user for running re:dash. 
2. Enforce HTTPS.
If you need help with how to do it, feel free to reach out.

1. Install Redis, PostgreSQL, pip and dev packages:

  ```bash
  $ sudo apt-get install python-pip redis-server postgresql postgresql-server-dev-9.1 python-dev nginx
  ```

2. Download latest re:dash [release](https://github.com/everythingme/redash/releases).

  ```bash
  $ wget https://github.com/EverythingMe/redash/releases/download/v0.3.2%2Bb126/redash.0.3.2.b126.tar.gz
  ```

3. Create `/opt/redash` folder and extract the tarball:

  ```bash
  $ sudo mkdir /opt/redash
  $ sudo chown ubuntu:ubuntu /opt/redash
  $ tar -C /opt/redash -xvf redash.0.3.2.b126.tar.gz
  ```

4. Install Python requirements:

  ```bash
  $ cd /opt/redash
  $ sudo pip install -r requirements.txt
  ```

6. Create database:

  ```bash
  $ sudo -u postgres createuser ubuntu --no-superuser --no-createdb --no-createrole
  $ sudo -u postgres createdb ubuntu --owner=ubuntu
  ```

5. Download example `.env` (configuration) file:

  ```bash
  $ wget https://gist.githubusercontent.com/arikfr/9175395/raw/0681b944cf3e996a823f62756e9d1bf78a277e94/.env
  ```

6. Edit the `.env` file with your favorite editor:
   * `REDASH_REDIS_URL`: the URL to the Redis instance, if you followed this guide, leave as is.
   * `REDASH_CONNECTION_ADAPTER`, `REDASH_CONNECTION_STRING`: data source connection settings (see: [re:dash    connection adapter options](https://github.com/EverythingMe/redash/wiki/re:dash-connection-adapter-options) for details).
   * `REDASH_GOOGLE_APPS_DOMAIN`: Google Apps domain you want to authenticate with. _**If you leave this empty, anyone will be able to access your re:dash instance**_.
   * `REDASH_ADMINS`: comma separated list of users (email addresses) you want to be admins in the system.
   * `REDASH_COOKIE_SECRET`: some random secret string to sign your cookies with.
   * `REDASH_DATABASE_URL`: database URL to the metadata database for re:dash to use. If you followed this guide, leave as is.
   * `REDASH_STATIC_ASSETS_PATH`: leave as is.
   * `REDASH_WORKERS_COUNT`: leave as is. Tweak it if necessary (the more workers, the more queries run in parallel).
7. Source the `.env` file (for convenience, you might want to add this to the `.bashrc` file of your user):

  ```bash
  $ source .env
  ```

6. Create tables: 

  ```bash
  ./manage.py database create_tables
  ```

9. Install `gunicorn`:

  ```bash
  $ sudo pip install gunicorn
  ```

8. Get upstart configuration files:

  ```bash
  $ sudo wget -O /etc/init/redash_web.conf https://gist.githubusercontent.com/arikfr/9175395/raw/7d04680446d06da15829b942d8a4b81586ade166/redash_web.conf
  $ sudo wget -O /etc/init/redash_updater.conf https://gist.githubusercontent.com/arikfr/9175395/raw/555bffd9e5f2e613d7ee9bf95b9e086b0679f212/redash_updater.conf
  ```

9. Start services:

  ```bash
  $ sudo start redash_updater
  $ sudo start redash_web
  ```

10. Setup nginx site:

  ```bash
  $ sudo rm /etc/nginx/sites-enabled/default
  $ sudo wget -O /etc/nginx/sites-available/redash https://gist.githubusercontent.com/arikfr/9175395/raw/3ee7ee8cefd1e36eacc37422c88f1927af730f99/redash
  $ sudo ln -nfs /etc/nginx/sites-available/redash /etc/nginx/sites-enabled/redash
  $ sudo service nginx restart
  ```

  **The example nginx settings file is good for simple deployments. For production deployment you should add SSL and maybe some other tweaks**.

10. Curl `http://localhost/ping`. If you got `PONG` as a response, everything is working.
11. Open `http://localhost/` and query away.

###Help

Something not working? Ask on IRC (#redash on [Freenode](http://www.freenode.net/)) or send an email to the [mailing list (Google Group)](https://groups.google.com/forum/#!forum/redash-users).