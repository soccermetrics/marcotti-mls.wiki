In order to create a Marcotti-MLS database, we follow these steps:

* Create an empty database
* Create configuration and data loading scripts with `dbsetup` tool
* Run the data loading script to populate the database

You can create multiple configuration files in a working folder with the `dbsetup` tool.
The data loading script is unchanged except for the import statement for different configurations,
but you can define different names for each loader.  Successive executions of `dbsetup` will
overwrite the `logging.json` settings.


## Database Setup Questionnaire

When you run the `dbsetup` tool, you will be asked a number of questions.

### Filesystem Questions

* **Log folder**: Folder where log files are to be located.  Folder must exist.  _Default_: working directory
* **Loader file name**: Name of data loading script, without Python extensions.  _Default_: `loader`
* **Config file name**: Name of database configuration module, without Python extension.  _Default_: `local`
* **Config class name**: Name of database configuration class.  _Default_: `LocalConfig`

### Database Configuration Questions

* **Marcotti-MLS Database backend**: Name of database backend that stores the data models.  From the following options:

  (1) PostgreSQL
  (2) MySQL
  (3) SQL Server
  (4) Oracle
  (5) Firebird
  (6) SQLite

If SQLite:

* **Database filename**: Path of database file, which must exist.

If server-based database (Postgres, MySQL, SQL Server, Oracle, etc):

* **Database name**: Name of database on server.  Make sure it exists before loader script is run!
* **Database user**: Name of database user on server.
* **Database hostname**: Name of database server hostname.  _Default_: `localhost` (your local machine)
* **Database port**: Port number of database server.  _Default_: varies for each backend, a list is below:

    | Backend    | Default Port |
    |:-----------|:-------------|
    | PostgreSQL | 5432         |
    | MySQL      | 3306         |
    | SQL Server | 1433         |
    | Oracle     | 1521         |
    | Firebird   | 3050         |

The password of the database user is **NOT** queried here for security reasons.  If you do need to
supply it, open the settings module after setup and add it to the `DBPASSWD` field.

### Season Questions

* **Start season year**: Earliest year of season range.  _Default_: `1990`
* **End season year**: Latest year of season range.  _Default_: `2020`

### Source Data File Questions

* **Directory containing CSV data files**: Path of folder that will contain CSV data files.  This path must exist.  _Default_: current working directory

The remaining questions ask for the relative paths of the CSV files that
contain the relevant data. You can enter a path to a specific name (e.g.
`relative/path/to/Clubs.csv`) or a wildcard path (e.g. `relative/path/to/Salaries*.csv`).
If you prefer not to insert specific types of data, you can bypass them by
pressing Enter.

* **Clubs**: Names of football clubs
* **Competitions**: Names of domestic/international competitions
* **CompetitionSeasons**: Competition format in season -- start/end dates, matchdays, etc
* **Players**: Player demographic data
* **Player Acquisitions**: Initial acquisition path for each player in MLS
* **Salaries**: Base and guaranteed salary data
* **Partial Tenure**: For players who participated in part of league season, dates of entry/exit
* **Player Minutes**: Minutes played by players in league matches
* **Field Player Statistics**: Full season statistics of field players
* **Goalkeeper Statistics**: Full season statistics of goalkeepers
* **League Points**: League points won by teams in competition and season


More information can be found in the [ETL section][etl].

[etl]: https://github.com/soccermetrics/marcotti-mls/wiki/Marcotti-Data-ETL-Tool
