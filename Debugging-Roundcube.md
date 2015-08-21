See also http://trac.roundcube.net/wiki/Howto_ReportIssues#Howtousethelogs

Make sure in the file `/etc/roundcubemail/config.inc.php` you enable debugging:

    $config['debug_level'] = 1;

The log file is in /var/log/roundcubemail/errors

To add your own debug messages, call anywhere in the Roundcube code:

    rcube::write_log('errors', "This is my test message, see /var/log/roundcubemail/errors");