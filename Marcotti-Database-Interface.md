Marcotti-MLS ships with an `interface` module that makes a connection to the database, creates tables in 
the database, and creates sessions that allows you to make insertions, queries, and other changes.


## Marcotti class

The **Marcotti** class handles connections and sessions with the Marcotti-MLS database.

### `__init__(config)` method

The `__init__` method takes the configuration object and establishes a connection with the database.

_Parameters_:

* _config_ : Configuration object derived from [LocalConfig][config] class

_Returns_: None

### `_public_db_uri(uri)` method

The `_public_db_uri` method strips out database username/password from the database URI.  This method is most useful 
in ensuring that passwords are not inadvertently revealed in a log file.

_Parameters_:

* _uri_ : Database URI string

_Returns_ : Database URI with username/password removed

### `create_db()` method

The `create_db` method creates database tables from models defined in the data schema and populates the **Seasons** 
and **Countries** data models.

_Parameters_:

* None

_Returns_: None

### `create_session()` method

The `create_session()` method is a context manager that creates a session context to communicate with the database.  
All changes are committed to the database before closing the session, and if an exception is raised the session is 
rolled back.

Example:

```python
from local import LocalConfig
from marcotti.models import BaseSchema
from marcotti.interface import Marcotti


marcotti = Marcotti(LocalConfig())
with marcotti.create_session() as session:
    results = session.query(Salaries).filter(Salaries.base > 100000000)
```

_Parameters_:

* None

_Returns_: None

[config]: https://github.com/soccermetrics/marcotti-mls/wiki/Marcotti-Configuration-Settings#localconfig