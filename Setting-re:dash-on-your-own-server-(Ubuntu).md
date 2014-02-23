This guide assumes you're running on Ubuntu 12.04 or newer.


1. Install Redis, PostgreSQL, pip and dev packages:

  ```bash
  $ sudo apt-get install python-pip redis-server postgresql postgresql-server-dev-9.1 python-dev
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

5. Create configuration/env file:

5. Create database: `./manage.py database create_tables`.
6. Start the web server: `./manage.py runserver`.
7. Start the worker: `./manage.py runworker`.
8. Open `http://localhost:5000/` and query away.

###Help

Something not working? Ask on IRC (#redash on [Freenode](http://www.freenode.net/)) or send an email to the [mailing list (Google Group)](https://groups.google.com/forum/#!forum/redash-users).