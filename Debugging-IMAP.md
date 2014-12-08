To list all mailboxes:

    kolab list-mailboxes

To show all permissions of shared folders:

    /usr/lib/cyrus-imapd/ctl_mboxlist -d

To debug with gdb:

    gdb /usr/lib/cyrus-imapd/ctl_mboxlist
        run -d