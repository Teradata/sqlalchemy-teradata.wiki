
# Installation instructions for the Teradata dialect
The Teradata dialect currently uses the `tdodbc` DBAPI implementation which needs Teradata ODBC. The following instructions should get you up and running using this DBAPI + Dialect combination.
 
## Mac
Instructions for installation are also outlined in [this tutorial] (https://developer.teradata.com/tools/articles/teradata-sqlalchemy-introduction). For installation on a Mac you will need:

- Some kind of ODBC manager (such as iODBC)
- TeradataODBC. The driver is available for [Linux](http://downloads.teradata.com/download/connectivity/odbc-driver/linux), [Mac OSX](https://downloads.teradata.com/download/connectivity/teradata-odbc-driver-for-mac-os-x), and [Windows](https://downloads.teradata.com/download/connectivity/odbc-driver/windows)
- Python 2.7/3.5+ (recommend [Anaconda](https://www.continuum.io/why-anaconda))
- the Teradata dialect! `pip install sqlalchemy-teradata`
