## Install Python's MySQLdb Library
Download package from http://sourceforge.net/projects/mysql-python and run:
```
$ gunzip MySQL-python-1.2.3.tar.gz
$ tar -xvf MySQL-python-1.2.3.tar
$ cd MySQL-python-1.2.3
$ python setup.py build
$ python setup.py install
```
## Configure Re:dash to query your MySQL

On _settings.py_:

1. change CONNECTION_ADAPTER to be "mysql".
2. change CONNECTION_STRING to point to your MySQL. Use this template:
`CONNECTION_STRING = "Server=localhost;User=;Pwd=;Database=" `