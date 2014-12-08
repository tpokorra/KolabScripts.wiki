See also: http://docs.kolab.org/administrator-guide/using-the-kolab-command-line.html

To list all mailboxes:

    kolab list-mailboxes

To list acls of a folder:

    kolab list-mailbox-acls "user/test2.test2/Calendar/Personal Calendar@test.pokorra.de"
          Folder user/test2.test2/Calendar/Personal Calendar@test.pokorra.de
            lrswited      test.test@test.pokorra.de
            lrswipkxtecdan test2.test2@test.pokorra.de


To show all permissions of shared folders:

    /usr/lib/cyrus-imapd/ctl_mboxlist -d

To debug with gdb:

    gdb /usr/lib/cyrus-imapd/ctl_mboxlist
        run -d

ACL permissions for shared folders: see `man cyradm`, or http://www.cyrusimap.org/docs/cyrus-imapd/2.4.9/man/cyradm.1.php