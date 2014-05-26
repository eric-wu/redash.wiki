**This guide works with re:dash versions up to 0.3.7. Version 0.4 switched to using Celery, and this guide doesn't support it yet.**


***

**Important: Google disabled OpenID for new domains, which we were using for authentication until now. Watch [#223](https://github.com/EverythingMe/redash/issues/223) to get an update once we move to OAuth.**

***

This guide was tested with Ubuntu 12.04 on EC2 and Vagrant. 

The following steps should be executed on your re:dash instance:

1. Download the provisioning script:

  ```bash
  $ wget -O ./provision.sh https://gist.githubusercontent.com/arikfr/633d67fc248a83b8eeb2/raw/cb61122989d9f51298123c868aff1877b1fb62a2/provision.sh
  ```

2. Review and execute it:

  ```bash
  $ bash provision.sh
  ```

3. Edit the `.env` (`/opt/redash/.env`) file with your favorite editor:
   * `REDASH_GOOGLE_APPS_DOMAIN`: Google Apps domain you want to authenticate with. _**If you leave this empty, anyone will be able to access your re:dash instance**_.
   * `REDASH_COOKIE_SECRET`: some random secret string to sign your cookies with.

4. Create new data source (see [this wiki page](https://github.com/EverythingMe/redash/wiki/Managing-data-sources) for options):

  ```bash
  $ cd /opt/redash/current
  $ bin/run ./manage.py ds new "name" "type" "options"
  ```

  (of course replace `name`, `type` and `options` with relevant values)

5. As long as you use Google Auth login, users will be created automatically, but for your user to be an admin it needs to be created before your first login:

  ```bash
  $ cd /opt/redash/current
  $ bin/run ./manage.py users create "name" "email" --google --admin
  ```
  
  Again, replace `name` and `email` with relevant values. 

6. Open re:dash in your browser, login and enjoy.

If this is a production setup, you should enforce HTTPS and make sure you set the cookie secret.

###Help

Something not working? Ask on IRC (#redash on [Freenode](http://www.freenode.net/)) or send an email to the [mailing list (Google Group)](https://groups.google.com/forum/#!forum/redash-users).