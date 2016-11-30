Marcotti-MLS is written in Python and uses the [SQLAlchemy](http://www.sqlalchemy.org) library extensively.

While not required, [virtualenv](https://pypi.python.org/pypi/virtualenv) is strongly recommended and
[virtualenvwrapper](https://pypi.python.org/pypi/virtualenvwrapper) is very convenient.

Instructions:

1. Setup the virtual environment and use `pip` to install Marcotti-MLS:
    
    ```shell
    $ mkvirtualenv marcotti
    (marcotti) $ pip install git+https://github.com/soccermetrics/marcotti-mls.git[@{release tag}]
    ```
    
2. Make sure that the database already exists.  Either create a blank database file in SQLite or follow the instructions of the database backend to create an empty database.
    
3. Run the `dbsetup` tool and answer the setup questions to create configuration and data loading scripts.

    ```shell
    (marcotti) $ dbsetup
    #### Please answer the following questions to setup the folder ####
    Work folder (must exist): [.] /path/to/files
    Logging folder (must exist): [.] /path/to/logs
    Config file name: [local] foo
    Config class name: [LocalConfig] FooConfig
    Marcotti-MLS Database backend:
    [1] PostgreSQL
    [2] MySQL
    [3] SQL Server
    [4] Oracle
    [5] Firebird
    [6] SQLite
    1
    Database filename: marcotti-db
    [...]
    ```
    
After you've completed the questions, the tool will create the following scripts in the working folder:

* `local.py`: A user-defined database configuration file
* `logging.json`: Default logging configuration file
* `loader.py`: Data loading module
    
All of the setup questions are described in greater detail in the 
[Creating Databases](https://github.com/soccermetrics/marcotti-mls/wiki/How-To-Create-Marcotti-Databases) section.