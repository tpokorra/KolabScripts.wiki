To list all mailboxes:

    kolab list-mailboxes

To show all permissions of shared folders:

    /usr/lib/cyrus-imapd/ctl_mboxlist -d

To debug with gdb:

    gdb /usr/lib/cyrus-imapd/ctl_mboxlist
        run -d

ACL permissions for shared folders: http://www.cyrusimap.org/docs/cyrus-imapd/2.3.16/man/cyradm.1.php