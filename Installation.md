Marcotti-MLS is written in Python and uses the [SQLAlchemy](http://www.sqlalchemy.org) library extensively.

While not required, [virtualenv](https://pypi.python.org/pypi/virtualenv) is strongly recommended and
[virtualenvwrapper](https://pypi.python.org/pypi/virtualenvwrapper) is very convenient.

Instructions:

1. Grab latest repo or previous release, setup the virtual environment, and install the dependent packages into it:

        $ git clone git://github.com/soccermetrics/marcotti-mls.git
        $ cd marcotti-mls
        $ mkvirtualenv marcotti
        (marcotti) $ pip install -r requirements.txt
    
2. Copy `local.skel` to `local.py` and populate it.  Alternative configuration
   settings can be created by subclassing `LocalConfig` and overwriting the attributes.
    
   ```python
   class LocalConfig(Config):
        # At a minimum, these variables must be defined.
        DIALECT = ''  # postgresql, mysql, sqlite, oracle, etc. 
        DBNAME = ''   # name of database (file if sqlite)
        
        # For all other non-SQLite databases, these variables must be set.
        DBUSER = ''   # database user login
        DBPASSWD = '' # database user password
        HOSTNAME = '' # database hostname
        PORT = 5432   # database port (default for PostgreSQL, check your specific backend)
        
        # Define initial start and end years in database.
        START_YEAR = 1994
        END_YEAR = 2020
        
        # Logging configuration variables
        LOG_DIR = r'/path/to/log/files'
   ```

3. The database `DBNAME` must exist first.  To do so, create a blank database file in SQLite or follow the 
   instructions of the database backend in order to create an empty database. 