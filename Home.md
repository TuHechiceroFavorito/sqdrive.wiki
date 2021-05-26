# Welcome to the sqdrive wiki!

_sqdrive_ allows to create and manage local databases based on Google Drive spreadsheets. Having a local copy of all the data allows you to update and read that data locally as much as you want, without having to worry about request limits or internet connection delays.

_Note: This is a project currently in development. The wiki is not complete. Please, report any issue to help improve the code_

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
With those 3 lines you have created a local database with all the information that is in the Google drive spreadsheets.

For the example, this is how _test_ spreadsheet looks like in Drive:

![Google Drive table](https://user-images.githubusercontent.com/64440523/115978282-19a68700-a576-11eb-8ff6-932dd9005d8f.png)

This is the structure of _testing.db_

![Database structure](https://user-images.githubusercontent.com/64440523/115978359-9cc7dd00-a576-11eb-86c9-aec202cf22eb.png)

This is how the sqlite table looks:

![SQlite table](https://user-images.githubusercontent.com/64440523/115978335-6c803e80-a576-11eb-9ffb-7f105219edb8.png)


## Performing any actions on the local database

_DBuilder_ manages the connection with the database. It can be used in the same way as you would normally do with sqlite:

```
with db.conn:
    db.c.execute("SELECT Name FROM test")
    result = db.c.fetchall()

print(result)
```

In this example, the column _Name_ is extracted from the table. It will produce this output.

`[('Yoda',), ('Anakin',), ('Luke',)]`

You can use the same structure to execute any command on the local database.

## Updating the local database
Use `update_table(url)` to update any changes done in the spreadsheet:

```
db.update_table(table)

with db.conn:
    db.c.execute("SELECT Name FROM test")
    result = db.c.fetchall()

print(result)
```

`[('Yoda',), ('Darth Vader',), ('Luke',)]`

`update_table()` can also accept a list of urls.