Marcotti-MLS ships with a test suite that contains unit and functional tests on the database schema.  It is useful for 
demonstrating the specifications and use cases of the schema.

The test suite uses [py.test](http://www.pytest.org) and a server-based database (PostgreSQL by default).  A blank 
database named `test-marcotti-db` must be created before the tests are run. 

Use the following command from the top-level directory of the repository to run the tests:

        $ py.test

The test suite contains `conftest.py` files at the top level of the repository and the `test` folder.  These files 
contain fixtures that establish database connections, create temporary transactions, and define data payloads that 
populate data models.