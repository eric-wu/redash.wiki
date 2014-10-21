re:dash supports several types of data sources (see below the full list) and their management is done with the CLI (`manage.py`):

### Create new data source

```bash
$ bin/run ./manage.py ds new {name} {type} {options}
```

Where `{name}` is the name of the new data source, `{type}` is one of the supported types and `{options}` is the connection string. For example:

```bash
$ bin/run ./manage.py ds new "Postgres" "pg" "dbname=database"
```

See below for the different supported data sources types and the relevant options string format.

### Listing existing data sources
```bash
$ bin/run ./manage.py ds list
```

### Import from settings (environment variables)

If you have a data source already defined in your environment variables, and haven't upgraded from an old version, you can use this command to import it into the data sources list.

```bash
$ bin/run ./manage.py ds import_from_settings
```
(it accept options `--name` argument to set the name, otherwise it will be named "Default")

## Supported data sources

### PostgreSQL / Redshift

* **Type**: pg
* **Options string format**: "user= password= host= port=5439 dbname="

### MySQL

* **Type**: mysql
* **Options string format**: "Server=localhost;User=;Pwd=;Database="

Note that you need to install the MySQLDb package as it is not included in the `requirements.txt` file.

### Graphite

* **Type**: graphite
* **Options string format**: '{"url": "https://graphite.yourcompany.com", "auth": ["user", "password"], "verify": true}'

### Google BigQuery

* **Type**: bigquery
* **Options string format**: {"serviceAccount" : "43242343247-fjdfakljr3r2@developer.gserviceaccount.com", "privateKey" : "/somewhere/23fjkfjdsfj21312-privatekey.p12", "projectId" : "myproject-123" }

Notes:

1. To obtain BigQuery credentials follow the guidelines at: https://developers.google.com/bigquery/authorization#service-accounts
2. You need to install the `google-api-python-client`, `oauth2client` and `pyopenssl` packages (PyOpenSSL requires `libffi-dev` and `libssl-dev` packages), as they are not included in the `requirements.txt` file.

### MongoDB

* **Type**: mongo
* **Options string format**: { "connectionString" : "mongodb://user:password@localhost:27017/mydb", "dbName" : "mydb" }

For ReplicaSet databases use the following connection string:
* **Options string format**: { "connectionString" : "mongodb://user:pasword@server1:27017,server2:27017/mydb", "dbName" : "mydb", "replicaSetName" : "myreplicaSet" }

Notes:

1. You need to install `pymongo`, as it is not included in the `requirements.txt` file.