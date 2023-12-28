IDshield is an extended version of Keycloak, which builds upon the impressive feature set of Keycloak without forking the Keycloak code. This allows IDshield to take advantage of all improvements and bug fixes in Keycloak. 

IDshield adds significant functionality, which we have implemented in a manner which does not interfere with Keycloak. Keycloak uses a relational database, and we have used a separate database for the additional features we have added.

IDshield operates as a separate service, which business applications access through a REST API. In IDshield, Keycloak offers many web service calls, which are directly accessed by the client application. The additional services implemented separately by IDshield offer an additional set of web service calls.

# Client library

IDshield provides a client library, written (in the current release) in Go, to allow a business application written in Go to perform authorisation checks for an operation attempted by a user. The `authz_check()` function is provided by a Go package and executes in the address space of the client application. It maintains a cache of user capabilities in its memory, shared across all threads of the Go process, thus allowing all the threads of a web service call framework like Gin or Remiges Alya to share the cache and improve performance. This function accesses IDshield tables through web service calls to the IDshield service, and the database is indirectly accessed through these calls.

The client library also includes other functions:
* `user_cap_grant()` and `user_cap_revoke()` to add and remove qualified capabilities from a specific user's `usercaps`
* `group_cap_grant()` and `group_cap_revoke()` to do the same with a group's `groupcaps`
* `group_useradd()` and `group_userremove()` to add a user or remove a user from a group

All these operations will purge the local cache of `caplist` objects.

# Data store

The user table and group table of IDshield is stored in Keycloak's database. Keycloak stores the capability data structure for each user ([the JSON data structure](Authorisation-in-IDshield#representing-capabilities-in-json) is specified) in its user table and for each group in its group table. IDshield uses Keycloak as a repository of this authorisation information, but does its own checks by scanning the data. This is required because the features expected by complex business applications are not supported by Keycloak directly.

The `authz_check()` function operates in the client applications's address space, makes web service calls to the IDshield service to load user and group capability data into its in-memory cache, and then operates from this data.

# Limits are integers

The `limit` array has attribute-value pairs, where the values are upper limits of fields which the user can see or set. The commonest example is that certain users are allowed to enter sales orders of value less than INR (or USD or EUR) 100,000. So, the `limit` array will have `{"soamt": 100000}`.

These limit values will always only be integers in IDshield, to allow exact less-than-or-equal-to matching. Allowing these values to be floating points would have allowed client organisations to set limits like INR 25,000.50, but this flexibility is not available. The `opreq` data structure too will carry limit values in integer form. When the application code is dealing with an attribute whose values are inherently floating point, like ratings on a scale of 1 to 5 or other attributes with range of 0 to 1, then the application code must devise a tactic to convert these to integers before setting constraints in IDshield. One approach may be to multiply the real-world values by 10 or 100 and then round off the result to make integers.