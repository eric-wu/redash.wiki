Currently you can use PostgreSQL, MySQL or Graphite as data sources for re:dash.

Setting data source is being done by changing the `REDASH_CONNECTION_ADAPTER` and `REDASH_CONNECTION_STRING` env variables:

**PostgreSQL**:

```bash
REDASH_CONNECTION_ADAPTER=pg
REDASH_CONNECTION_STRING=user= password= host= port=5439 dbname=
```

**MySQL**:

```bash
REDASH_CONNECTION_ADAPTER=mysql
REDASH_CONNECTION_STRING="user= password= host= port=3306 dbname="
```

**Graphite**:

```bash
REDASH_CONNECTION_ADAPTER=graphite
REDASH_CONNECTION_STRING={'url': 'https://graphite.yourcompany.com', 'auth': ('user', 'password'), 'verify': True}
```

Temporary - link to issue.

