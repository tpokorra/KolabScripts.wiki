This page contains some useful hints for debugging Kolab:

## Debugging Roundcube
* see http://trac.roundcube.net/wiki/Howto_ReportIssues#Howtousethelogs
* `config/config.inc.php`:
 * `$config['debug_level'] = 1;`
 * `$config['sql_debug'] = true;`
 * the same for ldap_debug, imap_debug, etc