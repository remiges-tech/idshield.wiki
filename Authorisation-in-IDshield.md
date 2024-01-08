Over the last decade, we have moved from bespoke authentication and authorization design and implementation to Keycloak and IDshield. With all this comes a new view about the architecture of authorization data, and its implementation.

# Authorisation information

This information specifies what a user can and cannot do. It has four dimensions:
* **Raw capability**: this specifies if the user can perform a specific operation. In implementation, it maps on to a web service call (WSC). Can user X call WSC Y?
* **Visibility constraints**: this specifies whether the user can see all data in a specific table or for a specific call (*e.g.* all sales data) and if not, then which subsets can he see? This is equivalent to doing a `SELECT` on a table and using the visibility constraints for a `WHERE` clause. For instance, user X can see all sales data and user Y can see only North Zone data. In other words, the visibility constraint defines the scope of the access right.
* **Attribute constraints**: this specifies whether the user can see/edit all the attributes (or columns, in DB parlance) of a class of entities, or can only see a subset. For instance, some privileged users can see the full employee list with all attributes, but most users are not allowed to see the salary data. So, there are restrictions on certain restricted attributes. We can then divide the list of attributes into a general-access set and a privileged set, or implement more fine-grained groupings.
* **Value constraints**: this specifies whether a user's access is restricted to certain value limits of certain quantitative fields. For instance, a junior manager is permitted to approve an invoice with a total value less than a million dollars, whereas a vice president can approve invoices of up to ten million.

Combining all these, we can make a sample statement like this: Mister Joe Pesci can do voucher edits (he has the `voucheredit` **capability**) for vouchers of only retail sales (**visibility constraint** based on voucher type) whose value is less than $20,000 (**value constraint**). And while he does so, he is not permitted to change the date of the voucher (**attribute constraint**).

Expressing this in a tight notation, we can specify this tuple:
```
joe.pesci:   (voucheredit, vouchertype=retailsales, val=(amt,le,20000), attr=!date)
```

We call these tuples **qualified capabilities**, which are the result of applying constraints to **raw capabilities**. Here, the `(amt, le, 20000)` indicates that the amount of the voucher needs to be less than or equal to (hence `le`) the limit given.

Mr Pesci may have multiple such qualified capabilities, for various combinations of these four elements.
```
joe.pesci:   (voucherview, vouchertype=ALL, val={}, attr={})
joe.pesci:   (voucheredit, vouchertype=retailsales, val=(amt,le,20000), attr=!date)
joe.pesci:   (vouchernew,  vouchertype=retailsales, val=(amt,le,20000), attr={})
```
With this set of records, Mr Pesci can see all vouchers, create vouchers only in retail sales of value less than $20,000 and enter all details (no attribute constraints) but when editing these vouchers, he is not allowed to edit the date.

We can collapse the semantics of the fourth term (attribute constraints) if we expand the set of values for the first term. So, instead of having a generic `voucheredit` raw capability, we define two raw capabilities: `vouchereditfull` and `vouchereditnodate`. With this refinement, we can express the previous set of qualified capabilities in the following way:
```
joe.pesci:   (voucherview,        vouchertype=ALL,         val={})
joe.pesci:   (vouchereditnodate,  vouchertype=retailsales, val=(amt,le,20000))
joe.pesci:   (vouchernewfull,     vouchertype=retailsales, val=(amt,le,20000))
```
Thus, the fourth member of the tuple can be eliminated everywhere by applying this trick of defining a more fine-grained set of raw capabilities.

We make one more pragmatic simplification: we assume that quantitative limits (*i.e.* `val=`) will always be upper caps. It is very unlikely that there will be a lower cap to authorisation constraints. In that case, we may assume that the operator will always be `le`, therefore `val=(amt, le, 20000)` now becomes simplified to `limit=(amt, 20000)`. Therefore we now have:
```
joe.pesci:   (voucherview,        vouchertype=ALL,         limit={})
joe.pesci:   (vouchereditnodate,  vouchertype=retailsales, limit=(amt,20000))
joe.pesci:   (vouchernewfull,     vouchertype=retailsales, limit=(amt,20000))
```

# Representing capabilities in JSON

We can now move from the particular to the general. If we generalise the example of Mr Pesci's capabilities. We can now say that a qualified capability has
* one raw capability
* zero or more scope constraints
* zero or more upper-limit constraints

Switching to JSON, we get
``` json
"usercaps": {
    "user": "joe.pesci",
    "caplist": [{
        "cap": "voucherview",
        "scope": {
            "vouchertype": "ALL"
        },
        "limit": {}
    },{
        "cap": "vouchereditnodate",
        "scope": {
            "vouchertype": "retailsales"
        },
        "limit": {
            "amt": 20000
        }
    },{
        "cap": "vouchernewfull",
        "scope": {
            "vouchertype": "retailsales"
        },
        "limit": {
            "amt": 20000
        }
    }]
}
```
There will be one such block for each user in the system, and the `caplist` can have dozens or hundreds of elements in its array. In this representation, one qualified capability is represented by:
``` json
    {
        "cap": "vouchernewfull",
        "scope": {
            "vouchertype": "retailsales"
        },
        "limit": {
            "amt": 20000
        }
    }
```
The value of the `cap` attribute must be present in the [`rawcaps` table](Database-schema#rawcaps-list-of-raw-capabilities). The fields in the objects in the `scope` and `limit` arrays must be listed in the `scopes` and `limits` fields in the `rawcaps` table against this raw capability. For instance, `vouchertype` under `scope` and `amt` under `limit` must be present in the `rawcaps` table in the record for the `vouchernewfull` capability. Both `scope` and `limit` are objects, so it's possible to have multiple fields. For example:
``` json
    {
        "cap": "vouchernewfull",
        "scope": {
            "vouchertype": "retailsales",
            "region": "N"
        },
        "limit": {
            "amt": 20000,
            "voucherage": 30
        }
    }
```
This may mean that the user has the `vouchernewfull` raw capability, which allows the user to create new vouchers, but
* only for retail sales transactions
* only for the North region, not for any other part of the business
* only for voucher values less than or equal to 20,000 in whatever is the currency
* only for vouchers younger than or equal to 30 days, which means there is a cap on how far back-dated the new vouchers may be

# Performing an authorisation check

A function called `AuthzCheck()` will go through a user's `usercaps` data structure and decide whether there is any qualified capability in her `caplist` which matches the access being attempted.

Before the application code calls `AuthzCheck()`, it needs to put together the list of attributes based on which permission will be granted. Let's call this information packet an `opreq` for operation request. The application code needs to submit the operation request to `AuthzCheck()` and ask whether the request can be allowed. Basing our example on the tuples shown earlier, the code may go through the following questions and put together the `opreq` data structure:
* who is the user? `joe.pesci`
* what operation is being attempted? Voucher edit. Therefore the application code knows the `cap` the operation needs:
  * Is the date too being updated? If yes, then `vouchereditfull`
  * Else, `vouchereditnodate` or `vouchereditfull`
* What's the type of the voucher being accessed? The application code sees the ID of the voucher being updated, pulls out the voucher record from the database and finds out its type. Let us say it turns out to be `bulksales`
* What is the amount of the voucher being accessed? This is obtained from the web service request if the amount is being updated, or else from the voucher record in the database: `15520.50`

It is not necessary that all details of the operation being attempted are contained in the request parameters of the WSC. Some authorisation determining parameters may be environmental, like
* what is the country from which the access is being attempted (use geo-IP)
* what is the time of day? (It's conceivable that access rules do not permit editing of records outside office hours, only viewing.)

So, first, the application code creates the `opreq` structure:
``` json
"opreq": {
    "user": "joe.pesci",
    "capneeded": ["vouchereditfull", "vouchereditnodate"]
    "scope": {
        "vouchertype": "bulksales",
    },
    "limit": {
        "voucheramt": "15520"
    }
}
```
This structure must be passed to `AuthzCheck()`, which can then load the user's `caplist` from backing store and perform a matching operation.

The matching operation steps through the user's `caplist`, matching each qualified capability against `opreq`. For a qualified capability to match:
* one of the raw capabilities in `opreq` must match the `cap` of the qualified capability
* all the `scope` terms in the capability must match the corresponding terms in `opreq`
* all the `limit` terms in the capability must equal or exceed the figures given in the corresponding terms in `opreq`
* if there is a term missing in the `scope` or `limit` of `opreq` which is present in the qualified capability, then it is deemed a match. So, for instance, if there is no `region` specified in `opreq` when Mister Pesci attempts to view vouchers, and the capability says `"region": "N"`, it is deemed that Mister Pesci can be permitted to perform the operation. (The `"region": "N"` becomes a constraint which will be returned by `AuthzCheck()` and will be enforced by the application code, outside the authorisation checking function.)
* if there is a term missing in the `scope` or `limit` of the qualified capability which is present in the `opreq`, it is deemed a match.

The matching operation will return the list of matching elements from the `caplist`. More than one entry may match; all matching entries will be returned in an array.

The application code which called `AuthzCheck()` will now scan the entries returned, and will apply any constraints indicated by them. For instance, two users may attempt a `voucherview` operation, but one user may have a qualified capability with `"scope": [{"region": "N"}]` and the other user may not have any `"region"` constraint. In that case, the business logic will receive the matching capabilities list from `AuthzCheck()`, and in the first user's case, will see the `"region"` constraint, and will pull out only the matching subset of vouchers to show the user. In the second user's case, the business logic must query the database and pull out all vouchers which exist, since there is no visibility constraint. This is to be done *by the business logic*, not by the authorisation module.

# Ambiguities in authorisation decisions

If the capabilities are not planned carefully in a well designed authorisation architecture, then ambiguities are possible in the authorisation process, not due to a flaw in IDshield but in the way rules are defined in it.

It's possible that a user attempts to do a voucher edit, and `AuthzCheck()` returns a thumbs-up, but with two qualified capabilities:

```
(rawcap=vouchereditnodate, limit:(amount,250000))
(rawcap=vouchereditfull,   limit:(amount,100000))
```
In other words, these two capabilities both allow the user to edit vouchers, but one allows him to edit vouchers of a higher value as long as date edit is not attempted (`vouchereditnodate`), and the second capability sets a lower value limit but allows edit of all fields (`vouchereditfull`), including the date. What will the business application do in the following cases:
* the user wants to update the date too, and the voucher's value is 150,000
* the user does not want to edit the date, and the voucher's value is 150,000

In this sort of scenario, the application code will need to cycle through all the qualified capabilities returned by `AuthzCheck()` and proceed with the operation only if there is a qualified capability which ticks all the checkboxes of the operation. In other words, there is processing to be done in the application code after `AuthzCheck()` returns its verdict to remove ambiguity. In the worst case, the ambiguity may not be easy to resolve.

A second, more complex case is given below. This is a case where a user wishes to see sales data, and the system has two raw capabilities which control access to sales data viewing:
* `salesdataviewfull`: for viewing all sales data over time
* `salesdataviewrecent`: for viewing sales data only for the last month

Suppose that `opreq` had specified
```
"capsneeded": ["salesdataviewfull", "salesdataviewrecent"]
```
and `AuthzCheck()` returns two qualified capabilities which match the request:
```
(rawcap=salesdataviewfull,     scope:(zone, "//regions/asia/japan")
(rawcap=salesdataviewrecent,   scope:(producttype, "//prod/chemicals/pharma")
```
The first capability allows the user to view all sales data of Japan, across all product categories. The second capability allows the user to view recent sales data without any geography limits, but only for pharmaceutical products. Which subset of data will the appplication show to the user here? Will the application pull out
* only the Japan data with unrestricted access in the time axis,
* only the recent pharma products data across territories, or
* only the recent pharma products data for Japan?

Additional logic is required in the application code, outside the purview of IDshield, to resolve this.

The `usercaps` structure for a user, which specifies all his qualified capabilities, can have only one qualified capability for each raw capability. When a single raw capability defines access to a request, then ambiguities do not arise, because the `caplist` returns only one qualified capability. But a user's `usercaps` can list multiple qualified capabilities for multiple raw capabilities. Therefore, when an `opreq` specifies a list of raw capabilities, typically with overlapping operations like `vouchereditfull` and `vouchereditnodate`, and when a set of overlapping capabilities is returned by `AuthzCheck()`, then conflicting constraints may occur. IDshield prescribes no easy way to merge them to form an equivalent single capability. It is up to the application code to decide what approach to take to resolve such situations. As far as IDshield is concerned, its resolving algorithm has worked correctly and the authorisation rules defined in its data store have thrown up a set of results.

A second source of multiple qualified capabilities with conflicting constraints comes from the way `groupcaps` are merged into the user's `usercaps` to create an effective `caplist`. It is possible that the user's own `usercaps` had just one capability, of type `vouchereditfull`. But from one of his groups, he inherits a second capability of type `vouchereditnodate`. And these two have conflicting capabilities.

It must be remembered that IDshield does not guarantee any sequence in which qualified capabilities are scanned to match against the `opreq`. IDshield strongly recommends that
* capabilities must not be programmed into any system which can yield ambiguous results.
* As far as possible, the `opreq` must specify only one raw capability in its `capsneeded` array. This reduces the chances of conflicting constraints from multiple capabilities.

This is why a careful design of the authorisation architecture is required for any application. IDshield is a framework; ambiguous authorisation rules will generate ambiguous results under some circumstances. Either the authorisation rules must be designed to eliminate such ambiguous results, or the application code must be extended to detect and resolve such ambiguities when they arise.

# Mandatory checks

Under certain circumstances, if care is not taken with capability assignments and constraints, then some constraints may be ignored or bypassed in the authorisation checks performed by `AuthzCheck()`. For instance, if there is a parameter in the `opreq` which specifies a `scope` constraint, then any capability which has a different value for that constraint will not match. However, it is possible that there could be an entirely different qualified capability for an overlapping raw capability which has a loose set of constraints, and it will match a wide range of `opreq` parameters.

For example, these are two qualified capabilities as follows:
```
(vouchereditfull,   scope:(branch: "//zone/northzone/up"), limit:(amt: 20000)
(vouchereditnodate, scope:(dept: "//dept/manufacturing"))
```
In this case, let us assume that a careless assignment of the second qualified capability to a `groupcaps` of a group has resulted in this qualified capability appearing in the effective `caplist` of all users. If a voucher edit is attempted by this user, it is possible that the `opreq` will contain
``` json
    "capsneeded": ["vouchereditfull", "vouchereditnodate"]
    "limit": {
        "amt": 35045
    }
```
which means that we're looking for any qualified capability of type `vouchereditfull` or `vouchereditnodate` which allows me to edit the voucher whose `amt` is `35045`. This `opreq` will certainly fail the first qualified capability, but will match the second, and `AuthzCheck()` will say that the operation can go ahead. The `opreq` says that it's looking for a clearance for the `amt` of `35045`, but the second qualified capability does not have an `amt` limit constraint at all, therefore the will let the request go through.

To begin with, this is an example of poor authorisation architecture; there should have been no blanket open-ended qualified capability in the system of this kind:
```
(vouchereditnodate, scope:(dept: "//dept/manufacturing"))
```
if it is well understood that the limit amount is an important attribute for authorizing a voucher edit. But supposing that such weaknesses have been allowed to enter the architecture, there is a mechanism in IDshield to tighten the gaps. It is possible to specify in the `opreq` that a specific constraint must have a match with its corresponding field in a qualifying capability to regard it as a positive match. In other words, the `opreq` may say that the `(limit:(amt: 35045))` must match against the `amt` constraint of a qualified capability before that capability will be deemed to satisfy the `opreq` conditions. If this is enforced, then the following capability:
```
(vouchereditnodate, scope:(dept: "//dept/manufacturing"))
```
will automatically be ignored, because it does not have an `amt` constraint in its `limit` block.

In order to do this, the `opreq` structure is extended to add a `limitmandatory` and a `scopemandatory` block.
``` json
    "capsneeded": ["vouchereditfull", "vouchereditnodate"]
    "limitmandatory": {
        "amt": 35045
    }
```
In addition, the `opreq` could have included a `limit` block and a `scope` block as always, whose terms would not be mandatory. But now that `amt` appears in the `limitmandatory` block, the matching engine will discard all qualified capabilities which do not have an `amt` constraint, and therefore the final result which emerges out of `AuthzCheck()` will only have capabilities which all have an `amt` constraint and whose limits are higher than the amount given in the `opreq`.

# How `AuthzCheck()` works

**XXXXX ADD THE FEATURE OF `scopemustmatch` AND `limitmustmatch` IN OPREQ**

The function will take one parameter, `opreq`, and will return *(i)* a boolean to indicate whether the request is allowed, and *(ii)* an array of one or more qualified capabilities which match `opreq`. This array will be of length zero if the first response is `false`.

The function will also take a boolean called `trace` which, if `true`, will return a trace of the capability-matching sequence. The pseudo-code uses two functions `traceinit()` and `traceappend()` which will only do something if `trace` is `true`.

```
FUNC AuthzCheck(opreq, trace)
        returns permitted bool
                caplist   MatchingCaplist_t
                tracedata AuthzChk_tracedata_t

    traceinit(tracedata)

    thiscaplist, cacheGetTracedata = cacheGet(opreq.user, trace)    // see later sections for cacheGet() spec
    traceappend("caplist:", thiscaplist)
    if cacheGetTracedata is not nil then
        traceappend("cacheGet(): ", cacheGetTracedata)
    endif

    matchingcaps = []     // empty array of qualified capabilities
    for each qualifiedcap in thiscaplist do
        traceappend("Now processing qualifiedcap: ", qualifiedcap)
        if qualifiedcap.cap is absent in opreq.capneeded then
            // we must skip this capability, because the cap itself doesn't match
            traceappend("qualifiedcap.cap does not match")
            break out of for-loop
        endif

        entrymatches = true

        //
        // check each entry in the scope arrays for mismatch
        //
        for each scopeentry in qualifiedcap.scope do
            traceappend("qualifiedcap.scopeentry: ", scopeentry)
            if the corresponding entry is present in opreq then
                traceappend("qualifiedcap.scopeentry present")
                if the two values do not match then
                    traceappend("qualifiedcap.scopeentry no match: XXX YYY")
                    entrymatches = false
                    break out of for-loop
                else
                    traceappend("qualifiedcap.scopeentry match: XXX")
                endif
            endif
        endfor

        if entrymatches == false then
            // if the scope list itself threw up a mismatch, why
            // bother trying to match the limit list?
            traceappend("qualifiedcap.scope section nomatch, breaking out")
            break out of for-loop
        endfor

        //
        // check each entry in the limit array for mismatch
        //
        for each limitentry in qualifiedcap.limit do
            traceappend("qualifiedcap.limitentry: ", limitentry)
            if the corresponding entry is present in opreq then
                traceappend("qualifiedcap.limitentry present")
                if the value in opreq > the value in limitentry then
                    traceappend("qualifiedcap.limitentry exceeded: XXX YYY")
                    entrymatches = false
                    break out of for-loop
                else
                    traceappend("qualifiedcap.limitentry satisfied: XXX YYY")
                endif
            endif
        endfor

        // at this point, we've matched all the scope and limit terms
        // of qualifiedcap and opreq. If they all match, we must add the
        // qualifiedcap to the array of matching caps to be returned.
        //
        if entrymatches == true then
            append qualifiedcap to matchingcaps
            traceappend("adding to matchingcaps", qualifiedcap)
        endif
    endfor    // for each qualifiedcap in caplist

    if matchingcaps has one or more entries then
        traceappend("operation permitted: ", matchingcaps)
        return "true", matchingcaps array, and optional tracelist
    else
        traceappend("operation denied")
        return "false", empty matchingcaps array and optional tracelist
    endif
END FUNC AuthzCheck()
```
**XXXXX ADD THE FEATURE OF `scopemustmatch` AND `limitmustmatch` IN OPREQ**


# Variety of constraint variables

The examples above have dealt with voucher operations including viewing, editing, and creation. For those operations, the list of constraint variables were
* voucher type
* voucher amount

For an entirely different operation, say viewing of MIS reports of sales data, the constraints may be
* which zone the user belongs to (he will see only his own region's data)
* which department he belongs to (he will see only his product category's data, and dept maps to product category)
* what his rank is (this decides whether he can see only the last month's data, or the last year's, or all historical data)

So, for voucher-related capabilities, one set of constraint variables are applied, and for sales report viewing, a totally different set of variables apply. These can be keyed to the capability:
* for `voucherview`, `vouchereditfull`, `vouchereditnondate`, `vouchernew`, the voucher type is a constraint variable
* for `salesreport`, the user's department ID is a constraint variable

# Trees of access

In business applications, users and data objects are often attached to nodes in a tree. For instance
* branches of a large nationwide retail chain may belong to state-wise groups, and states may be grouped in five zones: north, south, east, west, and central.
* sales data for a branch is attached to the branch, but due to the tree of geographical organisation, this sales data is also part of the state and the zone in which the branch resides
* a user may be attached to a zone as a zonal head, in which case she will have access to all sales data of all branches, and all states, of her zone

Thus, data objects (in this example, sales data) and users (in this case, the manager who is at a zonal level, or branch level) are attached to different nodes in a single geographical-organisation tree, and their visibility to data depends on where in the tree they are.

This sort of tree-structured access is applicable both for viewing data and for operating on objects. For instance, a zonal manager may update the bank account details of any branch in her zone, but not in other zones.

IDshield authorization supports tree structures for visibility and access control. This is done in the following way.

* IDshield will support any number of trees, defined by the administrator who sets up the authorisation architecture for an application. For instance, one tree could capture the geographical organisation of branches, another could capture the reporting structure of officers (what is commonly called the organisation chart), a third could capture a product hierarchy (for instance, the Chemicals Division will list a set of chemicals and chemical products they manufacture, the Cosmetics Division will list cosmetics products, and so on, and sales data may be attached to various nodes in this tree for access purposes).
* The value of an attribute in the `scope` list of a capability may specify a node in a tree, *e.g.* a capability may say `"region": "/northam/alaska"`, thereby indicating that the capability grants the user access to only the Alaska sub-region of the North America region.
* The value of an attribute in the `scope` list of an `opreq` may also specify a node in a tree, for instance, user `joe.pesci` may have `"region: "/northam"` meaning that he has rights over the entire North America region for a certain operation.


In use, the tree attributes will only occur in the `scope` arrays of `opreq` or `caplist`, not in the `limit` arrays. A non-tree entry in the `scope` array looks like this, as given in examples above:
``` json
        {"vouchertype": "bulksales"},
```
If an entry refers to a node in a tree, then the entry in the array will look like this:
``` json
        {"region": "//zones/northam/il/chicago"}
```
The value of the field will always start with a `//`, and will have one or more `/` characters in the string. The first word after the first `//` will be the tree name (in this case, `zone`), as given in the `treename` column of [the tree master table in IDshield](Database-schema#datatrees-information-trees). The rest of the string (in this case, `'/northam/il/chicago`) will strictly be the *path to* one of the nodes in that specific tree. In this example, this means that there *must be* a tree in IDshield named `zones`, and in that tree, there must be a node with `shortname == northam` whose `parent` value is `0`. There *must be* a node with `shortname == il` whose parent ID must refer to the entry called `northam`. And there *must be* a node with `shortname == chicago` with parent ID pointing to `il`.

Such members may occur in the `scope` arrays of both `opreq` and `caplist`.

An example may be given to illustrate the matching process in `AuthzCheck()`. Suppose a user wishes to edit a voucher, and the voucher belongs to the Arlington Heights branch, which happens to be in the Illinois state of the US. And this user has been granted various capabilities, one of which is for voucher edit, for all vouchers for all areas of the state of Illinois. In that case, the `opreq` may contain an entry in its `scope` with this value:
``` json
        {"region": "//regions/northam/us/il/arlingtonht"}
```
and the `usercaps` in IDshield for this user will contain a capability whose `scope` array will have
``` json
        {"region": "//regions/northam/us/il"}
```
In that case, `AuthzCheck()` will match the two intelligently, and deduce that the user's capability allows him to operate on all vouchers at a higher node (Illinois) than the current voucher (Arlington Heights), in which case the current voucher is included in the tree of access granted to this user. In that case, other conditions permitting, permission may be granted.

The database schema for storing these trees is given [in this wiki section](Database-schema#datatrees-information-trees).

# Groups (or roles)

So far, all our discussions have applied to qualified capabilities which are assigned to named users. IDshield also supports capabilities assigned to groups of users.

When a `usercaps` object is defined in the system, it applies to a named user. A nearly identical object will be supported, called `groupcaps`, which will have the following differences with `usercaps`:
* Instead of a `user` field, there will be a `group` field, whose name will be the name of a group
* In the `caplist` array, the `cap` field will be optional.

When a user attempts to perform an operation, the system will first construct the effective list of capabilities for that user by merging her `usercaps` object with the `groupcaps` objects of all groups of which she is a member. This merging is done as per the following algorithm:
* an empty `caplist` data structure will be initialised for the user. We will refer to this as the "effective caplist" for the user.
* all the entries from the `caplist` of the user's `usercaps` will be copied into this effective caplist.
* For each `groupcaps.caplist` of groups which the user belongs to:
  * if there is a qualified capability in the `groupcaps.caplist` whose `cap` does not match any of the `cap` values of any of the entries in the effective caplist, then the entire qualified capability will be copied into the effective caplist.
  * If there is a qualified capability in the effective caplist array whose `cap` matches that of an entry in `groupcaps`, then all the entries from the `scope` array and `limit` array from the `caplist` element in `groupcaps` are imported into the corresponding element of the effective `caplist`. In this process, if there is an entry in the effective caplist whose attribute name matches that of the `groupcaps` entry, then the `usercaps` entry will be retained and the `groupcaps` entry will be discarded.
  * If there is an entry in the `groupcaps.caplist` which has no `cap` field, then its `scope` and `limit` array entries will all be merged into **all** the capabilities in the effective caplist. Even during this merging, if there are entries with the same name, then the entry in the effective caplist will take precedence over the entry from `groupcaps`.
* the final effective caplist will then be inserted into the local `caplist` cache for future accesses.

Entries in the `groupcaps.caplist` which have no `cap` are used to add limits or visibility constraints to all members of a group. These constraints then become a part of the qualifications of all qualified capabilities for those users. It's a handy way to say that all fifty users of the RetailSales group have the constraint `prodcategory=retailsales`, which will then apply to all their capabilities.

This merging operation will be performed only once for each user when she makes her first request to IDshield, and then the effective `caplist` for the user will be cached in memory, thus ensuring high performance. The algorithm for `AuthzCheck()` described above will not need to be modified to support groups, since it will continue to operate on the effective caplist data object for the user, and this object is identical in scope and semantics to the per-user data object.

A function to encapsulate this merging of various `groupcaps` with the user's `usercaps` may be integrated into the cache-load operation, and may work this way. We can package this function as a `cacheGet()` function which will be the only entry point to access the `caplist` cache. This function will check if the user's `caplist` exists in the cache. If not, it'll load `usercaps`, then load and merge all the `groupcaps`, install the effective `caplist` in the cache, and return this `caplist` to the caller.

The function may look something like this:

```
FUNC cacheGet(userID string, trace bool)
        returns effectiveCaplist caplist
                tracedata AuthzChk_tracedata_t

    traceappend("ENTRY: cacheGet():", userID)
    if caplist is not there in the cache or if it has expired then
        traceappend("caplist cache miss, loading from backing store")
        call capuser_getall(userID) to load the users usercaps from backing store
        store this caplist in effectiveCaplist

        call group_getmap(userID) to get a list of groups to which the user belongs
        if this user is a member of groups, then
            for each thisgroup of which userID is a member do
                call capgroup_getall(thisgroup) to load groupcaps of the group
                mergeCaplists(effectiveCaplist, thisgroup.groupcaps.caplist, trace, &tracedata)
                traceappend("merged groupcaps from", groupname)
            endfor
        else
            traceappend("no groups found for user", username)
        endif
        insert effectiveCaplist into cache with an expiry time
        traceappend("loaded caplist", effectiveCaplist)
    else
        traceappend("caplist cache hit, expiry timestamp XXX")
    endif

    traceappend("EXIT: cacheGet()")
    return effectiveCaplist, (trace == true) ? tracedata : nil
end func cacheGet()


FUNC mergeCaplists(effectiveCaplist *caplist_t, groupCaplist *caplist_t, trace bool, tracedata AuthzChk_tracedata_t)
    traceappend("ENTRY: mergeCaplists(): effectiveCaplist: ", effectiveCaplist)

    for each gQCap in groupCaplist do
        traceappend("Now processing qQCap", gQCap)
        if qQCap.cap is not nil then
            if gQCap.cap does not exist in effectiveCaplist then
                add gQCap to effectiveCaplist
                traceappend("-- added gQCap in toto, cap not present in eQCaplist", qQCap)
            else
                eQCap = &(the qcap from effectiveCaplist whose cap value matches gQCap.cap)    // reference, not copy
                traceappend("-- scanning and processing cap-locked gQCap now", qQCap)
                for each entry in gQCap.scope
                    if eQCap.scope does not have an entry with that attribute name then
                        add the entry (i.e. attribute-value pair) to eQCap.scope
                        traceappend("---- added entry from qQCap.scope", entry)
                    endif
                endfor
                for each entry in gQCap.limit
                    if eQCap.limit does not have an entry with that attribute name then
                        add the entry (i.e. attribute-value pair) to eQCap.limit
                        traceappend("---- added entry from qQCap.limit", entry)
                    endif
                endfor
            endif  // gQCap.cap does not exist in effectiveCaplist
        else    // i.e. gQCap.cap is nil, which means gQCap merges with all eQCap entries
            for each eQCap from effectiveCaplist do
                traceappend("-- scanning and processing open gQCap now", qQCap)
                for each entry in gQCap.scope
                    if eQCap.scope does not have an entry with that attribute name then
                        add the entry (i.e. attribute-value pair) to eQCap.scope
                        traceappend("---- added entry from qQCap.scope", entry)
                    endif
                endfor
                for each entry in gQCap.limit
                    if eQCap.limit does not have an entry with that attribute name then
                        add the entry (i.e. attribute-value pair) to eQCap.limit
                        traceappend("---- added entry from qQCap.limit", entry)
                    endif
                endfor
            endfor
        endif   // qcap.cap is not nil
    end for
    traceappend("RETURN: mergeCaplists(): effectiveCaplist: ", effectiveCaplist)
    // no return value required, because effectiveCaplist is pass-by-ref
    // and is updated by mergeCaplists()
END FUNC mergeCaplists()
```

# `authz_get()` for the front-end

In most business applications, the front-end code needs to restructure its menu options and screens based on the current user's qualified capabilities. For this purpose, that code may require to inspect the user's effective `caplist` and restructure its menus and screens. Therefore, the front-end code may need a web service call which will return the current user's effective `caplist`. The server-side code to generate and pull out the effective `caplist` for a user has been documented in `cacheGet()` above.

The application code may then implement a simple web service call, called `authz_get()` which will accept no parameters, but will look at the current user's identity from the JWT, call `cacheGet()` and return the result. This call will succeed for all valid users, even though the `caplist` may be an empty array in the extreme case.
