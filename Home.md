### Read only Moodle 

Contact Moodle Partner [https://www.tituslearning.com](https://www.tituslearning.com) for development or consultancy on this plugin.

This is a local plugin that acts as a read-only database driver where database updates are silently discarded.
Some essential tables are still written to to allow things like login, file downloads and new log records.
(See list later on). User who have the site_admin role are exempt and updates will work for them as if the standard database driver was enabled.

This may be useful where there is a need for an archive version of Moodle that keeps data 'frozen' but allows users to still see and download items.

It has been tested with MySQL and Postgres, should also work with MS SQL Server and Oracle.
It requires a  new line in config.php 

```
include_once(__DIR__.'/local/read_only/db.php');
```

just before the line that reads


```
require_once(__DIR__ . '/lib/setup.php');
```

A settings panel is available at 

your.moodle.site/admin/settings.php?section=local_read_only

This allows read only to be enabled and disabled and for changing the warning banner that will be displayed on every page.

## Toggle from the command line
A command line utility for enabling and disabling is available in local\read_only\cli\toggle.php.
Run it with 

```
php toggle.php
read_only is currently: on
type off to disable
: 
```

If you don't add parameters it will show the current status, you will be prompted to enter on or off.
It can be run with parameters allowing incorporation into scripts in the form 

```
php toggle.php on
```

## Writable tables
The following tables remain writable to ensure Moodle pages are still displayed, logs are written, files can be downloaded and backups made

* sessions
* logstore_standard_log
* user_last_access
* backup_controllers
* backup_logs
* userbackup_logs
* backup_ids_temp
* backup_courses
* files
* user  

###  How it works
Moodle does not directly support database drivers as plugins, but this plugin uses the modular architecture of the code to work around this by dynamically replacing the installed database driver each time there is a call to the database api.

In the local/read_only/db.php file which is loaded through config.php there is a sequence of if statements in the form

```javascript
if ($CFG->dbtype === 'mysqli') {
    require_once($driverdir . '/mysqli_native_moodle_recordset.php');
    require_once($driverdir . '/mysqli_native_moodle_database.php');
    require_once($driverdir . '/mysqli_native_moodle_temptables.php');
    class nativedriver extends mysqli_native_moodle_database{ //<======== NOTE!
    };
}
```
This is followed by similar code for the other four database types. Note how class nativedriver extends the specific type of database for this if block.

That sets up the files to be used depending on the dbtype configured in config.php. It also includes Postgres, Oracle and MS SQL server

* pgsql
* oci
* sqlsrv

There is a class structure in the form 
```
class readonlydriver extends nativedriver{
```

This includes an init function in the form

```javascript
    public static function init(string $dbtype) {
        global $CFG, $DB;
        $CFG->dbtype = $dbtype;
        $DB = new readonlydriver();
        $DB->connect($CFG->dbhost, $CFG->dbuser, $CFG->dbpass, $CFG->dbname, $CFG->prefix);
        return $DB;
    }
```

This assigns a new instance of readonlydriver to the global $DB variable. 
At the end of the page the database connection is made with a line that reads.

```
$DB = readonlydriver::init($CFG->dbtype);
```

###  Automated tests

It is not possible to use standard PHPUnit tests with this plugin because phpunit needs read/write access to the database in order to work. For this reason there is a stand alone file to run automated tests without phpunit and can be found in 

local_read_only/tests/dbtest.php

###  Appendix

I did a presentation on this plugin at MoodleMoot UK 2019, where I compared it with the frozen context feature introduced with Moodle 3.6.
https://assets.moodlemoot.org/sites/91/20190424131255/3.-Read-Only-Moodle-Marcus-Green-_-Titus-Learning.pdf

Note that the plugin has changed since then, at the time it only supported MySQL.


This might be used in the future 
https://www.php.net/manual/en/function.spl-autoload-register.php


A discussion on the benefits of a read-only mode can be found here
https://tracker.moodle.org/browse/MDL-15776
Though some of that discussion is about a master/slave replication concept which is not what this plugin is aimed at.
