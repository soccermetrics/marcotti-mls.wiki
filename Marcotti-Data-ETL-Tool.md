This section will describe the Extraction, Transformation, and Load (ETL) tools that read match data into the 
Marcotti databases. Just an outline of what will be fleshed out later.

## ETL Process

* CSV/JSON data
* Expected fields
* Preprocessing
* Ingestion
* Reporting -- use logfiles

## Preparing Data for ETL

Items about preparing data for ETL.  Things to watch out for.

* Required loading order
    1. Competitions and CompetitionSeasons
    1. Clubs
    1. Players
    1. Financial Records
    1. Team/Player Statistics
* Use Enumerated Type names in text files
* First/Known First/Middle/Last/Second Last Names reduce collisions - use them!
* **First** name is for official (or formal) first name
* **Known First** name is for commonly known first name of person (e.g. Bobby for Robert, Ted for Theodore)
    * Leslie Mark Hughes -> Mark Hughes
* **Nickname** is a person's commonly known name that is a substitute for his full name.
    * Edson Arantes do Nascimiento -> Pelé
    
## Loading Data

Describe data loading process.  Likely setup of filenames, paths, mapping fields.

## Loading Tutorial

An example to illustrate ETL process.

## ETL Documentation

More specific documentation here.

## ETL Roadmap

Development roadmap for ETL tools

* Separate extraction, transformation, loading steps in own methods
* Field mapping settings
* Better workflow
* Consider third-party ETL libraries (petl or mETL)

