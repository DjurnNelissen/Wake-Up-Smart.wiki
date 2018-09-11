## To get started

Create a new common object

`import common
 c = common.common()`

### Getting setting from database

c.get_setting_value(setting)

`klas = c.get_setting_value('klas')`

### Getting the lesrooster

c.get_rooster()

`rooster = c.get_rooster()`

returns the rooster for the entire semester in JSON

### Getting data via http.get

c.get_data(link, *data)

`data = c.get_data('10.80.17.1/api/getSettings')`

returns the data from the http request, assumes JSON mostly used to make API calls.

### Updating settings

c.update_setting(setting, value)

`c.update_setting('klas', 'ICTM1g')`

changes a setting in the database

### Getting the time the alarm should trigger

c.get_alarmTime()

`alarmTime = c.get_alarmTime()`

### set database settings

settings = {user:user, password: 'lololol'}

 set_database_settings(settings):

changes the user, password and database used by common