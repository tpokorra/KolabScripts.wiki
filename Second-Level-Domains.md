Usually, your domain is of the type `example.org`. But there is also the chance you have `example.co.uk`, or `test.example.org`.

This means, that sometimes the domain name is a duplet or a triplet of components.

This becomes important when we support multiple domains in one Kolab instance, because we need to define destinations for Postfix etc, both for duplet and triplet domain names.

All the TBits scripts do consider both duplet and triplet domain names.