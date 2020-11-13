### Export database in SQL format and then run the following command:

```
docker exec -i mtcdb_mysqldb_1 sh -c 'exec mysql -uroot -p"mtcdb2020"' < ~/Downloads/localhost.sql
```