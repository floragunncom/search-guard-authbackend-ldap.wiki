# Search Guard 2 and 5 are End of Life (EOL)

Search Guard 2 and 5 are [End of Life (EOL)](https://docs.search-guard.com/latest/eol-policy) and will no longer receive new features, bugfixes or security updates. Please update to Elasticsearch 6.7 or above.

This page is outdated. Please refer to the [Search Guard Documentation](https://docs.search-guard.com)

## Version 11 (28 NOV 17)
* Fix getRoleFromAttribute when using multiple cn [PR #6 by @elarib](https://github.com/floragunncom/search-guard-authbackend-ldap/pull/6)

## Version 10 (18 OCT 17)
* Fix role resolution issue if DN contains a comma character

## Version 9 (17 SEP 17)
* Support for ES 5.6

## Version 8 (13 SEP 17)
* Support for PEM certificates and SSL client authentication
* fix AccessControlException when dealing with referrals
* revised logging dependencies

## Version 7 (23 FEB 17)
* Add "nested_role_filter" to allow filtering nested roles resolution (mainly for performance reasons)
* Resolve also nested roles for attribute userroles
* Introduced "rolesearch_enabled" config
* Performance optimizations (especially for nested roles resolution)

## Version 6 (29 DEC 16)
* Fix [#261 LDAP authz not working with role DN, only role CN](https://github.com/floragunncom/search-guard/issues/261)
* improved logging, added testcases, code cleanup
* Merged PR [#1 Add skip_users option](https://github.com/floragunncom/search-guard-authbackend-ldap/pull/1) by @wtakase
 * Add testcase, add wildcard match behaviour for usernames

## Version 5 (7 DEC 16)
* Fix rolesearch resolution of {1} placeholder
* Fix [#227 Enable TLSv1](https://github.com/floragunncom/search-guard/issues/227)
* Fix [#2 Suppress stacktrace if user roles could not be filled](https://github.com/floragunncom/search-guard-authbackend-ldap/issues/2)

## Version 3+4 (5 OCT 16)
* Double escape of username/dn fixed

## Version 2 (10 AUG 16)
* Fake login feature added
* Escape user input according to RFC 2254 to prevent LDAP injection
* Erase byte[] array, which holds plaintext password, properly
* Fix anonymous authentication
* Fix NPE when bind_dn but not password is set

## Version 1 (17 JUN 16)
* First release