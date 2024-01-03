IDshield is an extended version of Keycloak, which builds upon the impressive feature set of Keycloak without forking the Keycloak code. This allows IDshield to take advantage of all improvements and bug fixes in Keycloak. 

IDshield adds significant functionality, which we have implemented in a manner which does not interfere with Keycloak. Keycloak uses a relational database, and we have used a separate database for the additional features we have added.

IDshield operates as a separate service, which business applications access through a REST API. In IDshield, Keycloak offers many web service calls, which are directly accessed by the client application. The additional services implemented separately by IDshield offer an additional set of web service calls.

# Client library

IDshield provides a client library, written (in the current release) in Go, to allow a business application written in Go to perform authorisation checks for an operation attempted by a user. The `authz_check()` function is provided by a Go package and executes in the address space of the client application. It maintains a cache of user capabilities in its memory, shared across all threads of the Go process, thus allowing all the threads of a web service call framework like Gin or Remiges Alya to share the cache and improve performance. This function accesses IDshield tables through web service calls to the IDshield service, and the database is indirectly accessed through these calls.

The client library also includes other functions:
* `user_cap_grant()` and `user_cap_revoke()` to add and remove qualified capabilities from a specific user's `usercaps`
* `group_cap_grant()` and `group_cap_revoke()` to do the same with a group's `groupcaps`
* `group_useradd()` and `group_userremove()` to add a user or remove a user from a group

All these operations will purge or not purge the local cache of `caplist` objects, depending on the overall cache consistency strategy being adopted. The various strategies are listed in a later section on this page.

# Data store

The user table and group table of IDshield is stored in Keycloak's database. Keycloak stores the capability data structure for each user ([the JSON data structure](Authorisation-in-IDshield#representing-capabilities-in-json) is specified elsewhere) in its user table and for each group in its group table. IDshield uses Keycloak as a repository of this authorisation information, but does its own checks by scanning the data. This is required because the features expected by complex business applications are not supported by Keycloak directly.

The `authz_check()` function operates in the client applications's address space, makes web service calls to the IDshield service to load user and group capability data into its in-memory cache, and then operates from this data.

# Cache consistency

IDshield inherently assumes that it will work in a distributed environment, and the business application too may operate on a cluster of servers or containers. In such cases, each instance of the application code will have its own local `caplist` cache, and when one instance makes calls to IDshield which change a user's capabilities, the change needs to be propagated to other instances.

### Expiry times for individual entries

One solution is to have a conservative cache timeout expiry setting and reload the data into the local cache for each entry after it expires. The consistency of such data replicas is inversely proportional to how conservative the timeout is, and is therefore inversely proportional to the benefits of cacheing. The advantages of this approach are *(i)* only one cache entry is discarded when it expires, and the other entries remain active, and *(ii)* no cluster-wide synchronisation tools or mechanisms are needed.

### Cluster-wide version number

Another approach is to have a single global integer as a version number in a cluster-wide cache (REDIS) which is incremented (using the REDIS `INCR` operation) whenever any part of the application updates any capability data or user-group membership in IDshield. (The `etcd` system may be used instead of REDIS.) All other instances of the application can then look up this network-wide version number frequently, and if it has incremented since it was last polled, the local cache will be entirely purged. This will make the cache reload operation expensive, since each purge will be followed by a full reload of all data, but may work better in a scenario where changes to the authorisation data may happen at long intervals. Since the global version number will be less expensive to poll than a cache reload, it may be polled more frequently, perhaps once a minute, and the cache entries themselves may be given much longer expiry times like hours or days.

The single global version number does not extend easily to a set of version numbers, one per user, because a capability update in a group will require all version numbers of all user-members of the group to be incremented, leading to a more complex cache consistency protocol.

One challenge with a cluster-wide version number is about persistence of the value across restarts and system crashes. REDIS is not good at this, `etcd` is better. If we have any reason to suspect that this persistence in reliable storage is not dependable, then the polling code which runs in each cache and polls the central version number must be designed to purge its local cache on detection of any change in the version number, positive or negative.

### A push mechanism for cache purging

If the application code is essentially a set of web services, then a special web service call may be implemented in each instance of the application code just to invalidate the cache. Any operation which updates the authorisation data of users or groups, or changes user-group mappings, can make this web service call to each instance of the application code, telling it to discard all cached data. This approach obviates the need to poll a cluster-wide persistent version number, but it requires a mechanism by which the purge-pushing code can discover all instances of the cache and make calls to all of them.

It may be a good engg decision to implement a web service call to purge the cache, irrespective of what other cache management mechanisms are chosen. It may be useful to debug system behaviour and get an application instance to a known state.

# Limits are integers

The `limit` array has attribute-value pairs, where the values are upper limits of fields which the user can see or set. The commonest example is that certain users are allowed to enter sales orders of value less than INR (or USD or EUR) 100,000. So, the `limit` array will have `{"soamt": 100000}`.

These limit values will always only be integers in IDshield, to allow exact less-than-or-equal-to matching. Allowing these values to be floating points would have allowed client organisations to set limits like INR 25,000.50, but this flexibility is not available. The `opreq` data structure too will carry limit values in integer form. When the application code is dealing with an attribute whose values are inherently floating point, like ratings on a scale of 1 to 5 or other attributes with range of 0 to 1, then the application code must devise a tactic to convert these to integers before setting constraints in IDshield. One approach may be to multiply the real-world values by 10 or 100 and then round off the result to make integers.

# The data structures

This section documents the Go data structures used by the authorization module of IDshield, internally as well as for function call interfaces.

### The `caplist` cache

This is the data structure which implements an in-memory cache of capabilities for users. This data structure is not visible to the application code, but is used internally by `authz_check()`.

``` golang
type scope_t map[string]string
type limit_t map[string]int64

type constraint_t struct {
    scope scope_t
    limit limit_t
}

type capconstraints_t map[string][]constraint_t

type cacheEntry_t struct {
    capconstraints     []capconstraints_t
    expiresat          time.Time
}
type caplistcache_t    map[string]cacheEntry_t

var caplistCache caplistcache_t
```
Reading from bottom to top, each Go process (typically a Gin or Remiges Alya program) with business logic code will have one instance of the `caplistCache` data structure. This is the cache of capability lists shared by all concurrent threads of the process.

The cache is organised as a hashmap of `cacheEntry_t` objects. The key for each entry is the username, and value is a `cacheEntry_t` object. Thus, the lookup can move rapidly to one user's cached data.

Each `cacheEntry_t` object contains an expiry time (in the `expiresat` member) and an array of capabilities with constraints. Each element in this array is of type `capconstraints_t`. The expiry time is a timestamp which tells the cache management code when to throw out an old cache entry, forcing a reload at the next access. The array of `capconstraints_t` objects is the actual list of qualified capabilities.

Each `capconstraints_t` object is a hashmap indexed on raw capability, like `voucheredit` or `vouchernewfull` from our earlier examples on other wiki pages. The key is the raw capability name, which is a string, and the value is an array of capability constraint sets. Each set of constraints is represented in a `constraint_t` data structure. At this point, it is useful to remember that a user may have many qualified capabilities with the same raw capability. For instance, a user may have a qualified capability with the `voucheredit` raw capability and a scope constraint of North Zone, and a second `voucheredit` qualified capability with a scope constraint of West Zone. These two qualified capabilities together mean that he can edit vouchers for both North and West Zones. This is represented in the `capconstraints_t` data structure by a hash map where the key is the raw capability name, and the value is the array of constraint sets. Each constraint set is stored in a `constraint_t` data structure. If one `constraint_t` data object is taken and attached to its raw capability, it forms a qualified constraint.

Each `constraint_t` data object has a bunch of scope constraints and a bunch of limit constraints. Each scope constraint has a name and a string value, and each limit constraint has a name and an integer value. These are stored in `scope_t` and `limit_t` hashmaps respectively.

This describes the entire in-memory cache of qualified capabilities, organised for very fast access.

### The `opreq` data structure

The `opreq` data structure captures all the data about a request for an operation ("opreq" stands for "operation request"). This data object is passed to the authorisation module of IDshield to request permission to perform an operation.

``` golang
type OpReq_t struct {
    User      string
    CapNeeded []string
    Scope     scope_t
    Limit     limit_t
}
```
The data structure contains the user name in `User`, a list of raw capability names in `CapNeeded`, and the set of scope and limit parameters which are properties of the operation being attempted. For instance, if an attempt is being made to view the sales data of the company, then the `CapNeeded` array may contain raw capabilities like `salesrptfull` and `salesrptsummary`. The `Scope` field may contain constraints like `zone=north` to indicate that data of a specific zone is being requested.

The `opreq` data object must specify a username in `user`, and must have at least one capability name in the `CapNeeded` array. The `Scope` and `Limit` constraint sets may be empty.

This data is passed to `authz_check()` which matches the details against the capabilities the user holds and returns the following details:
* whether the operation is permitted
* the constraints and qualifications under which the operation is permitted
* trace data, if any, to describe in detail the capabilities which were traversed to arrive at the final response

### The matching `caplist` from `authz_check()`

After `authz_check()` checks the operation request against the user's capabilities, it returns a list of capabilities which matched the operating attempted. This means that if multiple qualified capabilities matched the parameters of the request, then all of them will be returned.

``` golang
type QualifiedCap_t struct {
    Cap   string
    Scope scope_t
    Limit limit_t
}
type MatchingCaplist_t []QualifiedCap_t
```
Thus, `MatchingCaplist_t` holds an array of qualified capabilities, each of which contains
* one raw capability
* one set of scope constraints
* one set of quantitative limit constraints

This list will have zero length in case `authz_check()` returns a permission-denied response. If the array returned has one or more elements, then it is up to the application code to interpret the results and decide how the operation will be executed and with what scope and visibility constraints.

### The trace data from `authz_check()`

When authorisation errors are being debugged, the authorisation-checking process needs to be traced to see how the checking function arrived at its decision. This tracing is a feature of `authz_check()` and the trace data is returned in a Go array, where each element is a human-readable message and an attached data structure, also in string form.

``` golang
type AuthzChk_traceEntry_t struct {
    msg    string
    obj    string
}
type AuthzChk_tracedata_t []AuthzCHk_traceEntry_t
```
The `authz_check()` function calls `traceAppend()` every time it needs to add a block to the trace data, and finally, the entire array is returned when the function returns.