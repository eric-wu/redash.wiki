###Requirements:

* Redis
* PostgreSQL
* Python 2.7 & pip

###Steps:

1. Download the [latest release](https://github.com/everythingme/redash/releases).
2. Extract the tar ball.
3. Install Python requirements: `pip install -r requirements.txt`.
4. Create configuration file. 
5. Create database: `./manage.py database create_tables`.
6. Start the web server: `./manage.py runserver`.
7. Start the worker: `./manage.py runworker`.
8. Open `http://localhost:5000/` and query away.

###Help

Something not working? Ask on IRC (#redash on [Freenode](http://www.freenode.net/)) or send an email to the [mailing list (Google Group)](https://groups.google.com/forum/#!forum/redash-users).