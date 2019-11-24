# On Linux (Debian style)
## Install python

`sudo apt-get install python3.6-dev libssl-dev python3-pip`

Install pytest module

`pip3 install pytest`

I use [pycharm community edition](https://www.jetbrains.com/pycharm/) for editing the python project:

Install snap package manager if you do not already have it:

`apt install snapd`

Install pycharm community edition:

`snap install pycharm-community --classic`

## Install database
 I use postgres here, therefore install postgres and development libraries (needed later to compile psycopg2):

`apt-get install postgresql postgresql-contrib postgresql-server-dev-11`

Log in into the database:

`sudo -u postgres psql`

Create database with some name (replace <db_name>):

`CREATE DATABASE <db_name>;`

Change password of db_user:

`ALTER USER postgres WITH PASSWORD 'somepwd';`

Get connection information:
`\conninfo`

and replace the information in backend/api-gateway/.env with the information above

Install psycopg2 python module:

`pip3 install psycopg2`

##Install masonite tooling

First install masonite-cli:

`pip install masonite-cli --user`

## Setting up Api-Gateway

Then go to the directory backend/api-gateway and execute:

`craft install`

to install all dependencies

Migrate Database

`craft migrate`

Api-Gateway is now ready to use.

Tests can be executed from backend/api-gateway by issuing following command:

`python3 -m pytest`

Happy hacking!