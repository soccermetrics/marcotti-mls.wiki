The Marcotti-MLS configuration settings are defined in the `local.py` file.  
 
## [LocalConfig class](#localconfig)
 
The `LocalConfig` class contains the configuration settings that define the database connection, the log file 
directory, and the location of CSV data to be ingested into the database.
 
You can create multiple configurations by subclassing the `LocalConfig` class and overwriting specific class 
variables.  All of the class variables are used within the code, so it is best not to change them.

Configuration Variable | Description
-----------------------|--------------
DIALECT | Database dialect name in SQLAlchemy
DBNAME | Name of database on server, or name of database file
DBUSER | Name of user on database server
DBPASSWD | Name of password on database server
PORT | Port number of database server
START_YEAR | Start year of season range in database
END_YEAR | End year of season range in database
LOG_DIR | Directory that contains Marcotti-MLS logfile
COMPETITION_NAME | Competition to which financial/performance data refers
SEASON_NAME | Season to which financial/performance data refers
CSV_DATA_DIR | Directory that contains CSV files to be ingested into database
CSV_DATA | Dictionary of database entities and locations of data files

The `CSV_DATA` dictionary looks something like this:

```python
class LocalConfig(Config):
    # ...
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

The keys of `CSV_DATA` are required.  The values can contain `None`, a string, or a list.

`None` values in `CSV_DATA` will cause the loader to skip data ingestion for that database entity.  If a string is 
present, data will be loaded from the data file whose filename is the string.  If a list is present, the file path 
will be generated relative to the `CSV_DATA_DIR`.  For example, in the example above the loader will attempt to load 
a file at  `/path/to/data/salaries/Salaries.csv` and load its data into the Salaries data model.
