**This guide works with re:dash versions 0.4 with ubuntu 14.04.1 LTS**


***

**Important: Google disabled OpenID for new domains, which we were using for authentication until now. Watch [#223](https://github.com/EverythingMe/redash/issues/223) to get an update once we move to OAuth.**

***

This guide was tested with Ubuntu 14.04.1 LTS. 

The following steps should be executed on your re:dash instance:

1. Download the provisioning script:

  ```bash
  $ wget -O ./provision.sh https://gist.github.com/knktc/828a248b70f488728b73/raw/93fac58ec0ebffb818bed4b5bb3cb3a241c3d2fd/provision.sh
  ```

2. Review and execute it, you can find the latest version [here](https://github.com/EverythingMe/redash/releases):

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
  
  Again, replace `name` and `email` with relevant values. (read [this wiki page](https://github.com/EverythingMe/redash/wiki/Users-management) for more user management options)
6. Open re:dash in your browser, login and enjoy.

If this is a production setup, you should enforce HTTPS and make sure you set the cookie secret.

###Help

Something not working? Ask on IRC (#redash on [Freenode](http://www.freenode.net/)) or send an email to the [mailing list (Google Group)](https://groups.google.com/forum/#!forum/redash-users).