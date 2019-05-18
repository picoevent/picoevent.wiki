# Database Configuration

_If you simply want to develop instead of directly deploying to an instance, this is a simplified guide to setting up the database._

Create a MySQL database, _you should also create a separate test db to run unittests_.

Create a user to access the database, GRANT ALL to this user since it will be installing the schema. Be sure to use the same user permissions for the test db.

Test the new user using MySQL client.

You're going to need the mysqlclient Python library at the very least to setup your database, so go ahead and create a virtual environment.

$ python3.6 -m venv venv

$ . ./venv/bin/activate

Run ConsoleUserManagement.py tool in the root folder of the repository. It is menu based and much more intuitive than Djangos manage.py

You might need to set your PYTHONPATH `export PYTHONPATH=/home/service/picoevent/`