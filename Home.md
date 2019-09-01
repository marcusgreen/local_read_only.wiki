-- Readonly replacement for moodle mysqli db driver 
### Read only description 
A Moodle local plugin that toggles Moodle to read-only mode. Database changes are silently discarded.
Tested with MySQL and Postgres, should also work with MS SQL Server and Oracle.
Requires a line in config.php 

<code>
include_once(__DIR__.'/local/read_only/db.php');
</code>

just before the line that reads

<code>
require_once(__DIR__ . '/lib/setup.php');
</code>

It works by silently throwing away database updates, except for a small set of tables that need to change for Moodle pages to display normally.
A settings panel is available at 

your.moodle.site/admin/settings.php?section=local_read_only

This allows read only to be enabled and disabled and for changing the warning banner that will be displayed on every page.

A command line utility for enabling and disabling is available in local\read_only\cli\toggle.php
Run it with 

<code>
php toggle.php
</code>
If you don't add parameters it will show the current status, you will be prompted to enter on or off.
It can be run with parameters allowing incorporation into scripts in the form 
<code>
php toggle.php on
</code>



