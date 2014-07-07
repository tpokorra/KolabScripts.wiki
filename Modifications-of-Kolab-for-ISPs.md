##Reason
Kolab is a great software. It is intended for various use cases.

The community version of Kolab has basic support for multi domain operation, which has to be configured by the administrator.

This makes sense, because every usage scenario looks different.

The community version of Kolab does not come with all security configured ready to start. Eg. if you install Kolab Vanilla, you use the Webmail (Roundcube) over port 80, unencrypted.

This makes sense, because the administrator has to be responsible for the security of the server anyway.

The reason for these scripts provided by TBits.net are to show how you could set up your server in a secure way, and how you could make your requirements work for your users/customers.

The modifications part of the TBits scripts can be grouped into "Backported bugfixes", "Automated installation and configuration", and "New Features for ISPs".

## Backported bugfixes
These are patches that have been fixed in git master already, but are not part of the official packages in Updates yet.

## Automated installation and configuration
This helps with setting up test and development servers in a quick and reproducable way.
* setup-kolab without user interaction
* configure SSL, https

## New Features for ISPs
* Enable mail forwarding only users
* Catchall Email addresses
* Domain administrators
 * mail quota across domains
 * default quota for users per domain
* Allow alias addresses from other domain