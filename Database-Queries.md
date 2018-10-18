## Getting started

In some rare cases it may be required to work directly with the database. In these cases you can use the `sqlite3` command.

By default, sqlite will not format database command outputs. To cleanup the output when running commands in sqlite, open your database as shown below.

```
sqlite3 -header -column /var/lib/vce/database.sqlite
```

## Common queries

### Registered users
```
sqlite> select * from user;
id          username    email            fullname  
----------  ----------  ---------------  ----------
1           admin       admin@localhost  admin
2           basic       basic@localhost  basic
```

## More complex requests

### Users owning ethernet 15/4 on test-switch.domain.com

1. First get the interface's id.
    ```
    sqlite> select interface.id, interface.name from interface
       ...> join switch on switch.id=interface.switch_id
       ...> where switch.name='test-switch.domain.com'
       ...> and interface.name='ethernet 15/4';
    id          name         
    ----------  -------------
    2           ethernet 15/4
    ```

2. Then use the id to find the interface's workgroup, and select all users in that workgroup.
    ```
    sqlite> select user.* from user
       ...> join user_workgroup on user.id=user_workgroup.user_id
       ...> join workgroup on workgroup.id=user_workgroup.workgroup_id
       ...> where workgroup.id=(
       ...> select workgroup_id from interface where id=2
       ...> );
    id          username    email            fullname  
    ----------  ----------  ---------------  ----------
    1           basic       basic@localhost  basic     
    2           admin       admin@localhost  admin
    ```
