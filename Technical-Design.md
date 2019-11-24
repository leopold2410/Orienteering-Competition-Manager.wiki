The application will be designed in a 3-tier layered architecture:
* Frontend
* Backend
* Database

## Frontend

The project will deliver a web-based frontend. 
* Language: Typescript 
* Framework: React with Typescript
* Testing: jest and react-testing-library

The web-app will be hosted on a separate webserver e.g. nginx 

## API
The frontend communicates with the backend by a Rest-API. The API-system will be documented using OpenAPI.
So it is possible to write othe frontend applications against this API.

### Versioning
The versioning is exposed through the URI-path e.g /api/v1.0.0/competitions
The versioning scheme works according to [semantic versioning](https://semver.org/) with 3 parts: MAJOR.MINOR.PATCH

The MAJOR number is changed when there are incompatible API changes: the structure of requests and payload changes. Changes might be additional compulsory fields, removal of fields, and so on.
The MINOR number changes when compatible changes to the API are published: additional features are added, optional fields in payload or requests
The PATCH version is for the API always the highest available, therefore patch versions in URI-paths are ignored.

## Backend

* Programming Language: Python
* Api-Framework: Masonite
* Appserver: Gunicorn
* ORM: Orator
* Testing: pytest

## Database

As database the project uses PostgresDB
The application data will be designed in an relational database scheme.
For special tasks like storing documents we use mainly the nosql features of PostgresDB.  
