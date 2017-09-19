Some customers want to receive all email, even for email addresses that are not configured. Though this makes you vulnerable to spam a lot more, it still makes sense to avoid missing mistyped emails etc.

It is quite common to specify a catch all alias like this: `@example.org`

But this would break all kind of email address validation, so we have settled with this:
* Run the script [initMailCatchall.sh](https://github.com/TBits/KolabScripts/blob/KolabWinterfell/kolab/initMailCatchall.sh) once
* the administrator of the user accounts will enter this as the alias in Kolab Webadmin: `catchall@example.org`

If you are using the domain admin patches, the aliases will also be permitted across domains that are owned by the same domain administrator (aka customer...). See for more details: [Aliases across Domains](Aliases across Domains)