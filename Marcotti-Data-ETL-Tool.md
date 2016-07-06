Marcotti-MLS ships with an Extraction, Transformation, and Load (ETL) library that ingests CSV data into 
Marcotti-MLS databases. The point of access is a script called `loader.py` that carries out the ETL process on the 
data files.

## ETL Process

* **Extract**: Extract columns from CSV file, and express values as Unicode, strings, integers, or floats.
* **Transform**: Convert values to unique IDs, and date strings to date objects in Python.
* **Load**: If no existing records in database, insert database record into staging area and load into database.

## Preparing Data for ETL

Items about preparing data for ETL.  Things to watch out for.

* Use Enumerated Type names in text files
* First/Known First/Middle/Last/Second Last Names reduce collisions - use them!
* **First** name is for official (or formal) first name
* **Known First** name is for commonly known first name of person (e.g. Bobby for Robert, Ted for Theodore)
    * Leslie Mark Hughes -> Mark Hughes
* **Nickname** is a person's commonly known name that is a substitute for his full name.
    * Edson Arantes do Nascimiento -> Pelé
    
## Loading Data

The ETL tools contain two variables -- `CSV_DATA` and `CSV_ETL_CLASSES` -- that map data files to ETL classes for 
specific entities of the database.  These tables build on each other and some data is required to be present before 
data in other tables can be loaded.  A table is presented below.

Entity | Data Model |  Dependencies
-------|-----------|---------------
Competitions | DomesticCompetitions | Countries
Competitions | InternationalCompetitions | Confederations
CompetitionSeasons | CompetitionSeasons | Competitions, Seasons
Clubs | Clubs | Countries
Players | Players | Countries
Acquisitions | AcquisitionPaths | Players, Years
Salaries | PlayerSalaries | Clubs, Competitions, Seasons
Partials | PartialTenures | Players, Clubs, Competitions, Seasons
FieldStats | FieldPlayerStats | Players, Clubs, Competitions, Seasons
GkStats | GoalkeeperStats | Players, Clubs, Competitions, Seasons
LeaguePoints | LeaguePoints | Clubs, Competitions, Seasons

## Loading Tutorial

An example to illustrate ETL process.

## ETL Documentation

More specific documentation on the following:

* Loader
* ETL Class
    * Base
        * BaseIngest
        * BaseCSV
        * SeasonalDataIngest
        * get_local_handles()
        * ingest_feeds()
        * create_seasons()
    * Overview
        * ClubIngest
        * CompetitionIngest
        * CompetitionSeasonIngest
        * CountryIngest
        * PersonIngest
        * PlayerIngest
    * Financial
        * AcquisitionIngest
        * PartialTenureIngest
        * PlayerSalaryIngest
    * Statistics
        * PlayerMinuteIngest
        * MatchStatIngest
        * FieldStatIngest
        * GoalkeeperStatIngest
        * LeaguePointIngest

## ETL Roadmap

Development roadmap for ETL tools:

* Clean workflow by separating extraction, transformation, loading steps
    * Focus on separating extraction from other steps
    * Would allow for use of custom extractors
* Field mapping settings
    * Allow for more flexible definitions of fields in data files
    * This might require moving configuration settings to JSON
* Consider third-party ETL libraries (petl or mETL)

