# Archeticture

### Key decisions

* List of events are stored in local SQLite database
* Events are set using system alarm
* Calendar representation of all events uses standard Calendar View

### Database

Database contains table *table_events* with following columns:

`_id | created_at | alert_at | text`

SQL script for creating this table is

```
DROP TABLE IF EXISTS table_events;
CREATE TABLE table_events (_id integer primary key autoincrement, created_at text text not null, alert_at text_key text not null, text text not null);
INSERT INTO table_events (created_at, alert_at, text) values ("2015-12-04 12:44:12.321", "2015-12-08 3:42:12.431", "take the book");
SELECT * from table_events;
```

Datetime is stored as ISO8601 strings ("YYYY-MM-DD HH:MM:SS.SSS"). For details look [here](https://www.sqlite.org/datatype3.html)

Getting records from database uses [reactive approach](http://beust.com/weblog/2015/06/01/easy-sqlite-on-android-with-rxjava/). Any operation with a database returns Observable which provides result of an operation. This approach allows to handle all operation with a database in a separate thread

### Alarms

Events are set into the system through AlarmManager with intents that have *id* of events encoded in them. Ids are passed as Uri data into intent and these Uris follow following pattern: `alien_wish:?event_id=18`, where 18 is the id of an event. 

# GUI

### Home activity

The home activity has two fragments: the list of events in chronological order and detailed view of an event that is used for viewing / editing / adding / deleting purposes. In portrait mode the only list of events is shown bu default, when user taps some event, this fragment exchanges with detailed view. In landscape mode both fragments are displayed: list of events is on the left, details view is on the right. By tapping on the list user chooses which details are displayed. By default, fragment to the right displays details of nearest event in the future

### List of events fragment

Simply the list of event with button *add* as a footer. Each row contains text with description of the event and alert time. Tapping on *add* button opens empty detailed view of a new event

### Detailed view fragment

Contains:

* Text description of an event
* Alert date (editable text field which opens DatePicker dialogue when tapped)
* Alert time (editable text field which opens TimePicker dialogue when tapped)
* Creation time (just text for information)
* Buttons: Save / Add (depending on situation), Delete, Close

### Notifier

When alarm goes off, a notifier appears in notification area that contains text description of an event. When tapped, opens home activity with detailed view fragment which shows fired event. After this action notifier is dismissed from the notification area.