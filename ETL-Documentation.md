This page contains detailed documentation on the ETL tools within Marcotti-MLS.

## Loader script

The loader script has just a main block that creates a connection to the Marcotti-MLS database and ingests data into 
the data models.  If no data file is associated with a database entity, that ingestion step is skipped.  Status and 
error messages are sent to the Marcotti-MLS logging file. 

## ETL module

The Extraction, Transformation, and Loading (ETL) module contains common and derived classes that implement the data 
ingestion process.  

### base.BaseIngest class

Common methods that will be used by all data ingestion classes.

#### `__init__(session)`

The `__init__` method stores the transaction session within the object.  The session will be used to make database 
I/O operations.

_Parameters_:

* _session_ : Database transaction object

_Returns_: None

#### `get_id(model, **conditions)`

Retrieve unique ID of record in database model that satisfies conditions.

If no unique record exists, communicate error in log file and return None.

_Parameters_:

* _model_: Marcotti-MLS data model
* _conditions_: Dictionary of fields/values that describe a record in model

_Returns_: Unique ID of database record, or None

#### `record_exists(model, **conditions)`

Check for existence of specific record in database.

_Parameters_:

* _model_: Marcotti-MLS data model
* _conditions_: Dictionary of fields/values that describe a record in model

_Returns_: Boolean value for existence of record in database

#### `prepare_db_dict(fields, values)`

Create dictionary of columns for insertion/query operations on database model.

Only return fields whose values exists and are nonnegative.

_Parameters_:

* _fields_: Field names of database model
* _values_: Values that correspond to database fields

_Returns_: Dictionary of statistical field/value pairs


#### `bulk_insert(record_list, threshold)`

Add list of data models to database transaction if enough models are present.

After bulk insertion, list is reset to empty.

_Parameters_:

* _record_list_: List of SQLAlchemy objects
* _threshold_: Number of objects in list required to bulk insertions

_Returns_: tuple of (number of records inserted, list of objects)

#### `load_feed(handle)`

Open interface to data file and call main ETL method.

This method is not implemented at base class level and must be implemented by derived classes.

_Parameters_:

* _handle_: File object of data file


### BaseCSV class

Common methods used by ingestion classes for CSV files.

#### `column(field, **kwargs)`

Read data element related to dictionary field, removing all leading and trailing whitespace.

If the stripped element is blank, return None.  Otherwise, return the value.

If the field does not exist in the dictionary, raise an exception.

_Parameters_:

* _field_: String name of database field
* _kwargs_: Dictionary created from a row in data file

_Returns_: Value associated with database field, None, or raised exception.


#### `column_unicode(field, **kwargs)`

#### `column_int(field, **kwargs)`

#### `column_bool(field, **kwargs)`

#### `column_float(field, **kwargs)`

#### `load_feed(handle)`

#### `parse_file(rows)`


### SeasonalDataIngest class


#### `get_local_handles()`


#### `ingest_feeds()`


#### `create_seasons()`


### ClubIngest class


### CompetitionIngest class


### CompetitionSeasonIngest class


### CountryIngest class


### PersonIngest class


### PlayerIngest class


### AcquisitionIngest class


### PartialTenureIngest class


### PlayerSalaryIngest class


### PlayerMinuteIngest class


### MatchStatIngest class


### FieldStatIngest class


### GoalkeeperStatIngest class


### LeaguePointIngest class


