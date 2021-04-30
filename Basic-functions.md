# Basic functions of sqdrive
sqdrive has some basic functionalities that allows to carry out some of the actions that normally does automatically for you
## Create table
You can create a table from a url using the function `create_table`:

```create_table(db(str), num=False)```

db is the key of the url to the Drive sheet that you want to make the database from. It will create a table with the same title as the key in your urls dict.

If num is set to True, all the names of the columns will be assigned a number instead of the title of the Drive sheet. This is useful if your title names are not unique.

## Delete table
You can delete a table in the same way you created them:
`delete_table(db(str))`