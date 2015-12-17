# Archeticture

### Key decisions

* List of evets are stored in local SQLite database
* Events are set using system alaram
* Calendar representation of all events uses standard Calendar View

### Database

Database containts table *table_events* with following columns:

`_id | created_at | alert_at | text`

SQL script for creating this table is

```
DROP TABLE IF EXISTS table_events;
CREATE TABLE table_events (_id integer primary key autoincrement, created_at text text not null, alert_at text_key text not null, text text not null);
INSERT INTO table_events (created_at, alert_at, text) values ("2015-12-04 12:44:12.321", "2015-12-08 3:42:12.431", "take the book");
SELECT * from table_events;
```

Datetime is stored as ISO8601 strings ("YYYY-MM-DD HH:MM:SS.SSS"). For details look [here](https://www.sqlite.org/datatype3.html)

Getting records from database uses (reactive approach)[http://beust.com/weblog/2015/06/01/easy-sqlite-on-android-with-rxjava/]