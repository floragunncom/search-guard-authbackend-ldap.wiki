## Version 3 (5 OCT 16)
* Double escape of username/dn fixed

## Version 2 (10 AUG 16)
* Fake login feature added
* Escape user input according to RFC 2254 to prevent LDAP injection
* Erase byte[] array, which holds plaintext password, properly
* Fix anonymous authentication
* Fix NPE when bind_dn but not password is set

## Version 1 (17 JUN 16)
* First release