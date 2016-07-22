This page curates examples of usage. These snippets are meant to help illustrate functionality. Feel free to add your own!

## Contents
* [Creating an engine](https://github.com/Teradata/sqlalchemy-teradata/wiki/Examples#create-an-engine)

### Create an Engine

This example illustrates how to create an engine against a Teradata database. You will need to have access to a machine with Teradata installed. Currently, the connection to Teradata is done using the DBAPI implementation in the [teradata](https://github.com/Teradata/PyTd) library. This requires you install the Teradata ODBC driver. The driver is available for [Linux](http://downloads.teradata.com/download/connectivity/odbc-driver/linux), [Mac](https://downloads.teradata.com/download/connectivity/teradata-odbc-driver-for-mac-os-x), and [Windows](https://downloads.teradata.com/download/connectivity/odbc-driver/windows).

```python
from sqlalchemy import create_engine
td_engine = create_engine('teradata://dbuser:passw@host.com')
```

The engine is the interface to the database. It defers decisions to the `TeradataDialect` which provides access to [connection objects](https://www.python.org/dev/peps/pep-0249/#connection-objects) provided by the DBAPI implementation. The [database url](http://docs.sqlalchemy.org/en/latest/core/engines.html#database-urls) provided determines which database to connect against.  
