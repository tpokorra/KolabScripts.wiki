These are my working notes to work on an alternative for the current guam. See the discussion on the Kolab Developers mailing list: https://lists.kolab.org/pipermail/devel/2016-November/015490.html
If there are more features in guam, this approach with patching Cyrus would not make sense anymore.

* LIST https://tools.ietf.org/html/rfc6154#section-5.1

* https://github.com/cyrusimap/cyrus-imapd/blob/cyrus-imapd-2.5/imap/imapd.c#L11255

```
/* Print LIST or LSUB untagged response */
static void list_response(const char *name, int attributes,
struct listargs *listargs)
```

* https://github.com/cyrusimap/cyrus-imapd/blob/cyrus-imapd-2.5/imap/imapd.c#L11453

```
    default:
	cmd = "LIST";
	break;
    }
    prot_printf(imapd_out, "* %s (", cmd);
```

* client id: https://github.com/cyrusimap/cyrus-imapd/blob/cyrus-imapd-2.5/imap/imapd.c#L2839

* annotatemore lookup: https://github.com/cyrusimap/cyrus-imapd/blob/986e6288526110c0aecaa9d0bd8526df78b846a3/imap/annotate.c#L2370

```
kolab list-mailbox-metadata user/test.test/Calendar@kolab.pokorra.de
Folder user/test.test/Calendar@kolab.pokorra.de
  /shared/vendor/cmu/cyrus-imapd/partition          default
  /shared/vendor/cmu/cyrus-imapd/lastupdate         13-Oct-2016 15:19:36 +0200
  /shared/vendor/cmu/cyrus-imapd/duplicatedeliver   false
  /shared/vendor/cmu/cyrus-imapd/pop3newuidl        true
  /shared/vendor/cmu/cyrus-imapd/size               0
  /shared/vendor/cmu/cyrus-imapd/sharedseen         false
  /shared/vendor/kolab/folder-type                  event
  /shared/vendor/cmu/cyrus-imapd/uniqueid           b11aa137-7904-4378-b91f-da3760ab4362
```

* Testing with claws-mail: reload the folder tree

* Logging output in /var/log/maillog:

```
Nov  4 23:23:26 052-centos7k16 imap[23996]: SASL contact.default
Nov  4 23:23:26 052-centos7k16 imap[23996]: SASL mail.drafts
Nov  4 23:23:26 052-centos7k16 imap[23996]: SASL (null)
Nov  4 23:23:26 052-centos7k16 imap[23996]: SASL mail.sentitems
Nov  4 23:23:26 052-centos7k16 imap[23996]: SASL mail.wastebasket
Nov  4 23:23:26 052-centos7k16 imap[23996]: SASL mail.inbox
```