##Reason
Kolab is a great software. It is intended for various use cases.

The community version of Kolab has basic support for multi domain operation, which has to be configured by the administrator.

This makes sense, because every usage scenario looks different.

The community version of Kolab does not come with all security configured ready to start. Eg. if you install Kolab Vanilla, you use the Webmail (Roundcube) over port 80, unencrypted.

This makes sense, because the administrator has to be responsible for the security of the server anyway.

The reason for these scripts provided by TBits.net are to show how you could set up your server in a secure way, and how you could make your requirements work for your users/customers.

The modifications part of the TBits scripts can be grouped into "Backported bugfixes", "Automated installation and configuration", and "New Features for ISPs".

## Backported bugfixes
These are patches that have been fixed in git master already, but are not part of the official packages in the Updates repository yet.

## Automated installation and configuration
These scripts help with setting up test and development servers in a quick and reproducable way, and also enable functionality that is already part of Kolab but not enabled by default.
* setup-kolab without user interaction
* configure access to the server over https/SSL
* Enable mail forwarding only users
* Catchall Email addresses

## New Features for ISPs
* primary mail address does not need to match the rule firstname.lastname@mydomain.org, but could also be service@mydomain.org
* show last login time of user (helpful for support situations)
* Domain administrators: we have customers that want to manage several domains and the accounts of their own users inside those domains.
 * mail quota across domains
 * default quota for users per domain admin
 * maximum amount of users per domain admin
 * enable groupware features per domain admin, and per user
 * Allow alias addresses from other domain that belongs to the same domain admin
