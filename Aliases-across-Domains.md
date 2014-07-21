This applies to the Domain Admin patch: one customer manages several domains.

We want the customer to be able to assign aliases across the domains that she manages.

This functionality is part of the Domain Admin patch, so you need to run [initTBitsISP.sh](https://github.com/TBits/KolabScripts/blob/master/kolab/initTBitsISP.sh).

TODO: manual modifications to virtual map files, etc: https://github.com/TBits/KolabScripts/blob/Kolab3.2/kolab/initMultiDomain.sh#L56
```
/etc/postfix/virtual_alias_maps_manual.cf:
# this file can be manipulated manually to allow aliases across domains;
# eg. user mymailbox@test.de gets emails that are sent to myalias@test2.de;
# You can also enable aliases for domains here to receive emails properly, eg. @test2.de @test.de;
# You need to run postmap on the file after manually changing it!
```

TODO several cases:
* alias domain: all emails to an alias domain go the same email at the domain (eg. firstname@my-support.com should go to the  same email firstname@mysupport.com)
* catchall: all emails to a domain that don't match an email address should go to a specific email account
* catchall across domains: all emails to a domain that don't match an email address should go to a specific email account on another domain