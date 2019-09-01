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
A settings panel for toggling on and off and for changing the warning banner that will be displayed on every page.



Put a warning about read-only on every course page.
https://moodle.org/mod/forum/discuss.php?d=387015#p1561559