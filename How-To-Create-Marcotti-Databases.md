In order to create a Marcotti-MLS database, we follow these steps:

* Complete the database configuration settings
* Create an empty database
* Create tables with the Marcotti-MLS schema


## Setting the Database Configuration

To create a database configuration file, copy `local.skel` to a Python file and populate it.  

For server-based backends (e.g. MS-SQL, MySQL, PostgreSQL, etc), all of the class attributes must be filled:

```python
from config import Config

class LocalConfig(Config):

    DIALECT = 'postgresql'  # dialect name in SQLAlchemy
    DBNAME = 'my-football-db'  # name of database on server
    
    DBUSER = 'dbuser'  # database user login
    DBPASSWD = 'dbpass' # database user password
    HOSTNAME = 'localhost' # database hostname
    PORT = 5432  # database port (check your specific backend)
    
    # Define start and end years in database.
    START_YEAR = 1994
    END_YEAR = 2020   
```

If you're using SQLite, which is serverless, only the `DIALECT` and `DBNAME` attributes are filled:

```python   
class LocalConfig(Config):
    DIALECT = 'sqlite'  # dialect name in SQLAlchemy
    DBNAME = '/path/to/football.db'  # name of database file
```

The dialect names are set by SQLAlchemy:

Dialect Name | Database Backend
-------------|------------------
firebird | Firebird
mssql | Microsoft SQL Server
mysql | MySQL
oracle | Oracle
postgresql | PostgreSQL
sybase | Sybase DB (SAP ASE)
sqlite | SQLite

Start and end years are defined in the configuration with the `START_YEAR` and `END_YEAR` variables; these are used to 
load a range of seasons in the database.

You can create multiple configuration settings by subclassing `Config` and populating the attributes.

## Create an Empty Database

In order to create the database tables, the database must exist first.  For example, a PostgreSQL database is created
by the following command-line statement:

    $ createdb my-football-db
        
The specific command will vary with the database backend, so consult your preferred database's documentation.

Creating an empty SQLite database is as simple as creating an empty file -- the `touch` command in Unix, or a New File 
selection in the file browser of your choice.

## Create Database Tables

The Marcotti-MLS package comes with an `interface` module that makes a connection to the database, creates tables in 
the database, and creates sessions that allows you to make insertions, queries, and other changes.

To create tables in the database, import the database configuration, the `BaseSchema` object from 
the `models` module, and the `Marcotti` class from the `interface` module to create tables with the schema:

```python
from local import LocalConfig
from marcotti.models import BaseSchema
from marcotti.interface import Marcotti


marcotti = Marcotti(LocalConfig())
marcotti.create_db()
```

Most of the entities with pre-defined values, such as Acquisitions, Confederations, Naming Order, and Positions, are 
defined as custom data types.  The **Countries** table can't be converted to enumerated types as easily, so it is 
implemented as lookup tables and loaded in the `create_db()` method.  The **Seasons** table is loaded with a range of
 years to represent calendar- and split-year seasons.

If the `interface` module is run from the command line, it will create the tables in the database and populate the 
remaining validation tables:

    $ python interface.py

For reference, the validation data is found in the `data` folder.

Data File            | Data Model
-------------------- | ----------
countries.[csv,json] | Countries

## Loading Data into Marcotti Database

Marcotti ships with Extract, Transform, and Load (ETL) tools to preprocess and load match data into the Marcotti 
databases. 

You'll need to set the following ETL-related variables in the local configuration class:

```python
class LocalConfig(Config):
    # Define CSV data files
    CSV_DATA_DIR = '/path/to/data'
    CSV_DATA = {
        'Clubs': None,
        'Competitions': 'Competitions.csv',
        'CompetitionSeasons': 'CompetitionSeasons.csv',
        'Players': ['players', 'Player_Master.csv'],
        'Acquisitions': ['players', 'Player_Master.csv'],
        'Salaries': ['salaries', 'Salaries.csv'],
        'Partials': None,
        'Minutes': None,
        'FieldStats': None,
        'GkStats': None,
        'LeaguePoints': None
    }
```

Data must be loaded into the table in order: first `Competitions` and `Clubs`, then `CompetitionSeasons`, followed by  
`Players`, and finally the financial and player/team performance tables.  

To run the loader, execute the following command line:

    $ python loader.py

More information can be found in the [ETL section][etl].

[etl]: https://github.com/soccermetrics/marcotti-mls/wiki/Marcotti-Data-ETL-Tool
