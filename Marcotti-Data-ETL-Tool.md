Marcotti-MLS ships with an Extraction, Transformation, and Load (ETL) library that ingests CSV data into 
Marcotti-MLS databases. The point of access is a script called `loader.py` that carries out the ETL process on the 
data files:

* **Extract**: Extract columns from CSV file, and express values as Unicode, strings, integers, or floats.
* **Transform**: Map values to unique IDs, and date strings to date objects in Python.
* **Load**: If no duplicate records in database, insert database record into staging area and load into database.

## More Information

* [CSV File Format for ETL](https://github.com/soccermetrics/marcotti-mls/wiki/Preparing-Data-for-ETL)
* [ETL to Model Map](https://github.com/soccermetrics/marcotti-mls/wiki/ETL-to-Database-Model-Map)
* [ETL Tutorial](https://github.com/soccermetrics/marcotti-mls/wiki/ETL-Tutorial)
* [ETL Documentation](https://github.com/soccermetrics/marcotti-mls/wiki/ETL-Documentation)

## ETL Roadmap

Development roadmap for ETL tools:

* Clean workflow by separating extraction, transformation, loading steps
    * Focus on separating extraction from other steps
    * Would allow for use of custom extractors
* Field mapping settings
    * Allow for more flexible definitions of fields in data files
    * This might require moving configuration settings to JSON
* Consider third-party ETL libraries such as [petl][petl] or [mETL][metl]


[petl]: https://github.com/alimanfoo/petl
[metl]: https://github.com/ceumicrodata/mETL
