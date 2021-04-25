# Welcome to the sqdrive wiki!

_sqdrive_ allows to create and manage local databases based on Google Drive spreadsheets. Having a local copy of all the data allows you to update and read that data locally as much as you want, without having to worry about request limits or internet connection delays.

## Get started
_Side note: The project is currently in development. To use it, clone the github repository._

The database is created and managed by the _DBuilder_ class:

```
import sqd
urls = {'test':test}
db = sqd.DBuilder(urls=urls, creds='creds/cred.json', dbname='testing.db')
```

_urls_ is a dictionary with all the drive spreadsheet urls. This will be used by the builder to generate a table. It will generate one table per url. The keys of the dictionary will be the name of the tables.

_creds_ is the json file in which your Google Drive credentials are stored.

Finally, _dbname_ is the name of the database. By default it sets an in memory database

### You're done!!
With those 3 lines you have created a local database with all the information that is in the Google drive spreadsheets