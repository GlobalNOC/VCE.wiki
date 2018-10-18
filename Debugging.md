## Database

### Getting started

In some rare cases it may be required to work directly with the database. In these cases you can use the `sqlite3` command.

By default, sqlite will not format database command outputs. To cleanup the output when running commands in sqlite, open your database as shown below.

```
sqlite3 -header -column /var/lib/vce/database.sqlite
```

### Common queries

#### Registered users
```
sqlite> select * from user;
id          username    email            fullname  
----------  ----------  ---------------  ----------
1           admin       admin@localhost  admin
2           basic       basic@localhost  basic
```
