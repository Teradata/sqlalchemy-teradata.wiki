🚧  This page is still under construction :construction:

This page curates examples of usage. These snippets are meant to help illustrate functionality. Feel free to add your own!

# Contents
* [Connections](#connections)
* [Data Definition Language](#data-definition-language)
* [Data Manipulation Language](#data-manipulation-language)

## Connections
  * [Create an Engine](#creating-an-engine)

### Creating an Engine
This example illustrates how to create a connection against a Teradata database using `engine`. You must be able to connect to a machine with Teradata installed. Currently, the connection to Teradata is done using the DBAPI implementation in the [teradata](https://github.com/Teradata/PyTd) library. This requires you install the Teradata ODBC driver appropriate for your OS. The driver is available for [Linux](http://downloads.teradata.com/download/connectivity/odbc-driver/linux), [Mac](https://downloads.teradata.com/download/connectivity/teradata-odbc-driver-for-mac-os-x), and [Windows](https://downloads.teradata.com/download/connectivity/odbc-driver/windows).

```python
from sqlalchemy import create_engine
td_engine = create_engine('teradata://dbuser:passw@host.com')
```

The engine is the interface to the database. It defers decisions to the `TeradataDialect` which provides access to [connection objects](https://www.python.org/dev/peps/pep-0249/#connection-objects) provided by the DBAPI implementation. The [database url](http://docs.sqlalchemy.org/en/latest/core/engines.html#database-urls) provided determines which database to connect against. 

The connect url in the example above takes the following:

* Dialect + DB combination: `teradata://` specifies the TeradataDialect as the Dialect to use with the [tdodbc](https://github.com/Teradata/PyTd/blob/master/teradata/tdodbc.py) module. 
* User: specified as `dbuser` above
* Password: specified as `passw` above
* Host: specified as `host.com` above

The url can take mutiple arguments that can be passed to the underlying tdodbc.OdbcConnection object's contructor in the teradata library:
```python

# single parameter
e = sqlalchemy.create_engine('teradata://user:pass@host/?dsn=mydsn')

# multiple parameters separated with &
e = sqlalchemy.create_engine('teradata://user:pass@host/?dsn=mydsn&driver=mydriver')
```

It is sometimes useful to mock the underlying database connection whenever the database isn't needed. For example, testing compiler SQL rendering. 

```python
def dump(sql, *multiparams, **params):
    print(sql.compile(dialect=mock_engine.dialect))

mock_engine = create_engine('teradata://', strategy='mock', executor=dump)
```

The engine doesn't actually connect to the database until it is needed. To test if the connection works you can `execute` a query.

```python
sql = 'select * from dbc.usersV'
result = td_engine.execute(sql)
```

This creates an engine that essentially passes execution of a SQL statement to the function passed to `executor`. This also happens when the engine is used indirectly (like in creating tables using `metadata.create_all()`).

```python
metadata.create_all(mock_engine, checkfirst=False)
```

The CREATE TABLE DDL gets passed to `dump` which will print the DDL to stdout instead of actually passing it to the database.

You can also specify the connection more formally as a URL:
```python
from sqlalchemy.engine import url as sqla_url

db_connect_url = sqla_url.URL(
            drivername='teradata',
            username=username,
            password=password,
            host=host,
            port=port,
            database=database),
)
create_engine(db_connect_url)
```
where the corresponding values in the URL are provided by the user.

## Data Definition Language
  * [Creating a Table](#creating-a-table)
  * [Delete a Table](#delete-a-table)

### Creating a Table
### Delete a Table

## Data Manipulation Language

SQLAlchemy provides a core expression language that programmatically generates SQL. Applications are typically built on top of the Core Expressions API. Functions such as ```select```, ```insert```, ```delete``` are used to generate the sql string. In fact, the SQLAlchemy ORM is one such "application". The ORM provides a Query object that can also be used to query the database.

  * [Select](#select) 
  * [Insert](#insert)
  * [Update](#update)
  * [Delete](#delete)

### Select
Select statements are the one of the most common SQL queries. We use the ```select``` function provided by SQLAlchemy to generate a select statement. The result of ```select``` is a [Select](http://docs.sqlalchemy.org/en/latest/core/selectable.html?highlight=select#sqlalchemy.sql.expression.Select) object that represents a select statement.

* [Simple ```select```](#simple-select)
* [The FROM clause] (#from-clause)
* [The WHERE clause](#where-clause)
* [LIMIT](#limit)
* [ORDER BY](#order-by)
* [GROUP BY](#group-by)
* [Scalar subqueries](scalar-subqueries)


#### Simple ```select```
```python
from sqlalchemy import select

# dept is a Table object
sel_stmt = select([dept])
```
The ```select``` function is given a list of table objects. In this case, just one is given.
Printing ```sel_stmt``` generates the following:
```
SELECT department.deptno, department.name, department.location 
FROM department
```
```department``` is the name of the Department table in the database. Notice that all the columns are printed so this is equivalent to a ```select * from ``` type of query.

Selecting certain columns is done as follows:
```python
# Access columns from the Department Table object
sel_stmt = select([Department.name, Department.deptno])
sel_stmt = select([dept.c.name, dept.c.deptno])
```

#### FROM clause
```python
s = select([users.c.fullname]).select_from(
            users.join(addresses, addresses.c.email_address.like(users.c.name + '%')))
```
#### WHERE clause
```python
s = select([(Users.name, Department.deptno)]).where(Users.uid == Department.c.user_id)
```

Using conjunctions can be done in multiple ways. You can use operators which are overloaded when used by SQLAlchemy objects or you can explicitly use the functions ```and_```, ```or_```, ```not_```, etc.
```python
from sqlalchemy import and_, or_

s = select([(users.c.fullname +
             ", " +
             self.addresses.c.email_address).label('titles')]).where(
             and_(
                  users.c.uid == self.addresses.c.user_id,
                  self.users.c.name.between('m', 'z'),
              or_(
                  addresses.c.email_address.like('%@aol.com'),
                  addresses.c.email_address.like('%@msn.com')
                 )
              )
           )
```
#### LIMIT
```python
stmt = select([users.c.name, addresses.c.email_address]).\
       select_from(users.join(addresses)).\
       limit(1)
```
#### ORDER BY
```
# order by asc
  stmt = select([users.c.name]).order_by(users.c.name)

# order by desc
  stmt = select([users.c.name]).order_by(users.c.name.desc())
```
#### GROUP BY
```python
# group by
stmt = select([users.c.name, func.count(addresses.c.id)]).\
       select_from(users.join(addresses)).\
       group_by(users.c.name)

# group by having
stmt = select([users.c.name, func.count(addresses.c.id)]).\
        select_from(users.join(addresses)).\
        group_by(users.c.name).\
        having(func.length(users.c.name) > 4)
```
#### DISTINCT
```python
stmt = select([users.c.name]).\
        where(addresses.c.email_address.contains(users.c.name)).distinct()
```
#### Scalar subqueries
```python

stmt = select([func.count(addresses.c.id)]).where(users.c.uid == addresses.c.user_id).as_scalar()
```
#### Join examples
Specifying a list of tables in a list for ```select``` will use the default join on the database

#### Insert
```python
# inserts
stmt =users.insert().values(name=bindparam('_name') + " .. name")
res =conn.execute(stmt, [{'uid': 4, '_name': 'name1'}, {'uid': 5, '_name': 'name2'}, {'uid': 6, '_name': 'name3'}, ])

```
#### Update
```python
# updates

#simple update
stmt =users.update().values(fullname="Fullname: " +users.c.name)

# update where
stmt =users.update().where(users.c.name == 'jack').values(name='ed')

# update many with bound params
stmt =users.update().where(users.c.name == bindparam('oldname')).\
            values(name=bindparam('newname'))

res = self.conn.execute(stmt, [
                   {'oldname': 'jack', 'newname': 'ed'},
                   {'oldname': 'wendy', 'newname': 'mary'},])
```
#### Delete
```python
# delete

# all rows in table
del_stmt = addresses.delete()
conn.execute(del_stmt)

#subset of rows in table
del_stmt = users.delete().where(users.c.name > 'm')
conn.execute(del_stmt)
```
