The list of web service calls which implement user management and authorization in IDshield are listed here.

# `rawcaps_load()`

This call loads the entire set of raw capabilities used by all applications of this realm.

## Request

``` json
{
    "realm": "accorgroup",
    "rawcaps": [{
        "shortname": "voucheredit",
        "longname": "Edit a voucher of any kind",
        "scopes": [
            {"vouchertype": "scalar"},
            {"dept": "tree/departments"},
            {"zone": "tree/regions"},
            {"prodtype": "scalar"}
        ],
        "limits": [ "voucheramt", "voucheragedays" ]
    },{
        "shortname": "..."
        "...": "..."
    }]
}
```
where 
* `realm`: mandatory, the realm where this raw capability applies
* `rawcaps`: an array of raw capabilities where each element is a JSON block with the following details:
  * `shortname`: mandatory, one-word, lower-case, the name by which the application code refers to the capability
  * `longname`: mandatory, human readable string describing the capability
  * `scopes`: an array of JSON objects listing all the constraints which may apply in the scope section of any qualified capability which refers to this raw capability. For further details, see the database schema of `rawcaps` in the database tables. This array may be empty.
  * `limits`: an array of one-word constraint names which may appear as limit constraints in qualified capabilities built around this raw capabilty. This array may be empty.

## Processing

If the validations succeed, the call will replace all the raw capability entries for the given realm in `rawcaps` with the new set. There is no facility to replace or update a single raw capability.

## Response

The data block of this call will be empty if this call succeeds.

# `rawcaps_list()`

## Request

``` json
{
    "realm": "somerealm"
}
```
where `realm` is a mandatory parameter.

## Response

The response will contain an array of raw capability names for the realm, in other words, all the values of the `shortname` column of the `rawcaps` table for this realm.

# `rawcaps_get()`

## Request

``` json
{
    "realm": "somerealm",
    "cap": "voucherlist"
}
```
where
* `realm`: is the mandatory usual parameter
* `cap`: the `shortname` of a single raw capability

## Response

The response will contain one JSON block with all the data about this raw capability as found in the `rawcaps` table. It will be in the same format as the input to `rawcaps_set()`, but for one raw capability.

# `usernew()`

Creates a new user.

## Request

**Endpoint**

```
POST /usernew
```

**Body:**

```json
{
  "username": "johns",
  "email": "john@example.com",
  "firstName": "John",
  "lastName": "Smith",
  "enabled": true,
  "attributes": {
    "vendor": true
  }
}
```
- `username`: string, required. Username for the user.
- `email`: string, required. User's email address.
- `firstName`: string, optional. User's first name.
- `lastName`: string, optional. User's last name.
- `enabled`: boolean, required. Indicates if user account is enabled.
- `attributes`: object, optional. A map of additional attributes for the user.

## Processing

When a POST /usernew request is received, the system processes it as follows:

- Realm Verification:

  - The realm value is verified to ensure it corresponds to a valid realm within Keycloak.

- Validation:

  - The request body is validated to ensure all required fields (username, email, enabled) are present.
  - The values are checked for format correctness (e.g., email format).

- Setting Attributes:

  - The attributes field is examined. If it is not provided or is empty, a default attributes object is initialized.
  - An attribute named capabilities is added to the attributes object and set to an empty JSON object ({}). This is done regardless of whether other attributes are provided.

- User Creation with gocloak:

  - Utilizing the gocloak library, a new user is created in Keycloak within the same realm as that of the calling user. (The calling user's realm will be available from the authentication token's payload.)

- Error Handling:

  - If any error occurs during the process (such as invalid data format, etc.), an appropriate error response is generated and returned to the client.

- Success Response:

  - Upon successful creation of the user, a response is sent to the client, including the unique ID assigned by the system.

- Logging:

  - Important events in the process, such as successful creation or encountered errors, are logged for audit and debugging purposes.


## Response

```json
{
  "id": "df84nsd....",
}
```
where:
- `id`: string, required. Unique ID assigned to this record by the system.

## Errors

- `auth`: if the user does not have the capability to create this user
- `exists`: User with provided username already exists in the realm.

# `userget()`

The `user_get` call retrieves the details of a specific user in a specific realm. It returns the complete user definition in JSON format.

## Request

**Endpoint:**

`GET /userget`

**URL Parameters:**

- `id` (string): The unique ID of the user.
- `name` (string): User name

One of `id` or `name` must be present. 

No request body required.

## Processing

The system initially checks for the presence of the id field in the request. If the id field is present and valid, the system proceeds to retrieve the user details based on this id. In this case, the name field, even if provided, is ignored. If the id is invalid an error will be returned. If the id field is not provided, the system then checks for the name field. The user details are retrieved based on the name field if it is present and valid.

## Response

**Body**:

```json
{
  "id": "df84nsd...",
  "username": "johns",
  "email": "john@example.com",
  "firstName": "John",
  "lastName": "Smith",
  "emailVerified": true,
  "enabled": true,
  "attributes": {
    "vendor": true
  },
  "createdat": "some timestamp",
  "createdby": "someuser",
  "editedat": "some timestamp",
  "editedby": "some user"
}

```
- `id`: string, required. The unique ID of the user.
- `username`: string, required. The username for the user.
- `email`: string, optional. The user's email address.
- `firstName`: string, optional. The user's first name.
- `lastName`: string, optional. The user's last name.
- `emailVerified`: boolean, optional. A flag indicating whether the user's email address has been verified.
- `enabled`: boolean, required. A flag indicating whether the user account is enabled.
- `attributes`: object, optional. A map of additional attributes for the user.
- `createdat`, `createdby`, `editedat`, `editedby`: the usual administrative log fields

## Errors 

- `auth`: if the user does not have the capability needed to make this request
- `missing`: User with provided username already exists in the realm.

# `userupdate()`

## Request
``` json
{
  "id": "df84nsd...",
  "username": "johns",
  "email": "john@example.com",
  "firstName": "John",
  "lastName": "Smith",
  "emailVerified": true,
  "attributes": {
    "vendor": true
  },
```
where
* `id` or `username` is mandatory, to refer to the entity being updated
* the rest of the fields are optional, and only those values which need to be updated will be present. The `attributes` object, if present, will replace the entire earlier object in the system
* the `enabled` parameter is not permitted in the request. Use `useractivate()` and `userdeactivate()` instead, for audit and access control purposes.

## Response

On success, an empty object will be returned.

# `userlist()`

## Request

``` json
  "email": "john@example.com",
  "firstName": "John",
  "lastName": "Smith",
  "emailVerified": true,
  "enabled": true,
  "attributes": {
    "vendor": true
  },
  "createdafter": "some timestamp",
  "editedbefore": "some timestamp",
```
where all the parameters are optional, and an empty request body too will be acceptable. If a parameter is present, it will be treated as a filter to select a subset of matching records.
* the individual fields in the `attributes` object will be matched against the corresponding attributes in the user records in the system, and the records which have matching attributes will be selected. If multiple fields are present in the `attributes` object in the request, then the matching will be AND-ed, and only those records which match *all* the attributes will be selected.
* `createdafter`, `createdbefore`, `editedafter` and `editedbefore` may be specified as timestamps, to select matching user records based on their `createdat` and `editedat` values

## Response

The response may be an empty array, or it may be an array with elements each of which will be in the same format and structure as returned in the response to the `userget()` call.

# `userdelete()`

## Request

The request must contain either `id` (the unique system-generated ID) or `username` (the user-visible username) but not both.

## Response

The response will be empty in case the call is successful.

# `useractivate()`

## Request

The request must contain either `id` (the unique system-generated ID) or `username` (the user-visible username) but not both.

## Response

If the call is successful, an empty response will be returned.

# `userdeactivate()`

## Request

The request must contain either `id` (the unique system-generated ID) or `username` (the user-visible username) but not both.

## Response

If the call is successful, an empty response will be returned.

# `groupnew()`

## Request

``` json
{
    "shortname": "techrnd",
    "longname": "Technical R&D Group",
    "attr": {
        "function": "engg",
        "costcentre": "productdev"
    }
}
```
where
* `shortname` is a mandatory one-word string uniquely identifying the new group
* `longname` is a mandatory string giving a human-readable description of what the group represents
* `attr`: an optional object which will have a set of attribute-value pairs, which will be stored in IDshield but will not be used for an processing by IDshield

## Response

A successful request will return an empty data object.

# `groupget()`

## Request
``` json
{
    "shortname": "b2csales"
}
```
where `shortname` is mandatory

## Response

``` json
{
    "shortname": "b2csales",
    "longname": "Retail Sales Group",
    "attr": {
        "function": "sales",
        "costcentre": "bizdev"
    },
    "nusers": 298,
    "createdat": "some timestamp",
    "createdby": "someuser",
    "editedat": "some timestamp",
    "editedby": "someuser"
}
```
where the fields have the same meanings as in `groupnew`, `nusers` gives an integer count of the number of users in the group, and the last four are typical administrative fields

# `grouplist()`

## Request

The request will take no parameters, and will return all the groups in the realm. It is assumed that this list will not be too long for the system to process.

## Response

``` json
"groups": [{
    "shortname": "b2bsales",
    "longname": "Retail Sales",
    "nusers": 89
}, {
    "shortname": "enggrnd",
    "longname": "Engineering R&D",
    "nusers": 12
}, {
    "shortname": "acct",
    "longname": "Accounts and Finance",
    "nusers": 23
}]
```
where the meanings of the fields has already been explained in earlier web service calls. An empty array is a valid and correct response.

# `groupupdate()`

## Request
``` json
{
    "shortname": "acct",
    "longname": "Corporate Accounts",
    "attr": {
        "holocation": true,
        "corpfixedcosts": true
    }
}
```
where
* `shortname` is mandatory
* `longname` and `attr` are new values, optional, which, if specified, will replace old values. Though these are optional fields, at least one of the fields must be present in the request.

## Response

The response may have an empty data block if the call is successful.

# `groupdelete()`

## Request
``` json
{
    "shortname": "pr"
}
```
where the mandatory parameter specifies the name of a group to delete.

## Response

The response may have an empty data block if the call is successful.

# `capuser_grant()`

## Request
``` json
{
    "user": "joe.huntington",
    "qualifiedcaps": [{
        "cap": "voucheredit",
        "scope": {
            "region": "/zone/northam/us",
            "vouchertype": "retail"
        },
        "limit": {
            "amt": 200000
        }
    },{
        "cap": "voucherview",
        "scope": {
            "region": "/zone/northam",
            "vouchertype": "retail"
        },
        "limit": {}
    }]
}
```
where
* `user`: mandatory, the username to whom the capabilities are being granted
* `qualifiedcaps`: an array of one or more capabilities, each of which has the following three mandatory fields:
  * `cap`: the name of the raw capability
  * `scope`: a set of attribute-value pairs which specify visibility and access constraints and other qualifiers to the raw capability
  * `limit`: a set of attribute-value pairs which specify quantitative limits to various attributes which constrain the raw capability

## Processing

**Please note** that it is possible to add multiple qualified capabilities to a user with the same raw capability. However, it is not correct to add the identical qualified capability multiple times to a user. In that sense, the `capgrant_user()` is idempotent, and will check for duplicate capabilities which already exist for the target user before adding the new one.

The call will apply to the capability object list stored against the user in the IDshield database, not to the cached `caplist` object. 

The call will invalidate the local cache entry for the user after it completes.

## Response

The response will have an empty data block if the call is successful.

# `capuser_revoke()`

## Request

``` json
{
    "user": "billyjoel",
    "cap": "9c9faaf4-a570-11ee-bc93-e7cddbf6d99c"
}
```
where `user` is the user whose capability is being revoked, and `cap` is the unique ID of the specific capability which is being revoked. These unique IDs are obtained from `caplist_user()`

## Response

The response will contain an empty data block if it is successful.

# `capuser_getall()`

## Request
``` json
{
    "user": "johnabercrombie"
}
```
where `user` is the mandatory parameter

## Response

``` json
{
    "qualifiedcaps": [{
        "id": "9c9faaf4-a570-11ee-bc93-e7cddbf6d99c",
        "cap": "voucheredit",
        "scope": {
            "region": "/zone/northam/us",
            "vouchertype": "retail"
        },
        "limit": {
            "amt": 200000
        }
    },{
        "id": "1c180172-a572-11ee-a634-6fdbbda5896a",
        "cap": "voucherview",
        "scope": {
            "region": "/zone/northam",
            "vouchertype": "retail"
        },
        "limit": {}
    }]
}
```
where the response data structure is an array called `qualifiedcaps`, with zero or more elements, each of which has a structure very similar to the one used in the request for `capuser_grant()`. The only additional field in each element is the `id` which contains a unique ID for each qualified capability. This ID is not necessarily unique system-wide, but will certainly be unique for a specific user. This ID is used as a parameter for calls to `capuser_revoke()`.

# `capgroup_grant()`

## Request

The request structure will be identical to that of `capuser_grant()`, except that
* the field `user` will be replaced by `group`, and will carry a group name
* in the `qualifiedcaps` array, some of the elements may have a special value `ALL` for the `cap` field.

## Response

The same as for `capuser_grant()`

# `capgroup_revoke()`

## Request

The same as for `capuser_revoke()`

## Response

The same as for `capuser_revoke()`

# `capgroup_getall()`

## Request

The same as for `capuser_getall()`

## Response

The same as for `capuser_getall()`

# `user_addgrp()`

## Request

``` json
{
    "user": "leehsientoong",
    "groups": [ "b2bsales", "acct", "strategycommittee" ]
}
```
where
* `user`: mandatory, specifies the username who is to be added to various groups
* `groups`: mandatory, the list of groups to which the user is to be added
The `groups` array must contain at least one group.

## Processing

This operation is idempotent.

## Response

If the call succeeds, the response data block will be empty

# `user_dropgrp()`

## Request

``` json
{
    "user": "tommylaconica",
    "groups": [ "retailsales", "finance" ]
}
```
where
* `user`: mandatory, the username of the user who is to be removed from groups
* `groups`: mandatory, the array of one or more groups from which the user is to be dropped
The array `groups` must have at least one item

## Processing

The call is idempotent

## Response

If the call succeeds, the response data block will be empty

# `group_addusr()`

## Request

``` json
{
    "group": "amsterdamteam",
    "users": [ "johnnycash", "bobunwin", "gretasloan" ]
}
```
where:
* `group`: mandatory, the name of the group to which the users are to be added
* `users`: mandatory, the list of one or more users who are to be added

## Processing

The call is idempotent

## Response

If the call succeeds, the response data block will be empty

# `group_dropusr()`

## Request
``` json
{
    "group": "amsterdamteam",
    "users": [ "johnnycash", "bobunwin", "gretasloan" ]
}
```
where:
* `group`: mandatory, the name of the group from which the users are to be removed
* `users`: mandatory, the list of one or more users who are to be removed

## Processing

The call will be idempotent

## Response

If the call succeeds, the data block in the response will be empty

# `group_getmap()`

## Request

``` json
{
    "user": "jeffgoldblum",
    "group": "mediafrenzy"
}
```
where:
* `user` is the name of a user for whom all the group mappings are to be extracted
* `group` is the name of a group for which all the user mappings are to be extracted
The request *must* contain *only one* of the two parameters.

## Response

If the request had specified a username, then the output will contain a list of group shortnames:
``` json
{
    "groups": [
        "holidayteam",
        "decathlondrivers",
        "londongroup",
        "divisionheads"
    ]
}
```
If the request had specified a group shortname, then the output will contain a list of usernames:
``` json
{
    "users": [
        "jefflundy",
        "pamelashriver",
        "angeladavis",
        "jobcharnock",
        "dickiemountbatten",
        "endeavourmorse"
    ]
}
```
# Data trees

The `datatrees` table of IDshield will store nodes organised in tree structures. The following calls allow for the uploading and fetching of a data tree.

## `tree_set()`

### Request

``` json
{
    "realm": "nasdaq",
    "tree": "securitytypes",
    "treenodes": [{
        "path": "/northam",
        "name": "North America"
    },{
        "path": "/northam/us",
        "name": "United States"
    },{
        "path": "/northam/canada",
        "name": "Canada"
    },{
        "path": "/northam/mexico",
        "name": "Mexico"
    },{
        "path": "/europe",
        "name": "Europe"
    },{
        "path": "/europe/uk",
        "name": "The United Kingdom"
    },{
        "path": "/europe/northireland",
        "name": "Northern Ireland"
    },{
        "path": "/europe/france"
        "name": "France"
    },{
        "path": "...",
        "name": "..."
    },{
        "path": "/oceania/tuvalu",
        "name": "Tuvalu"
    },{
        "path": "/oceania/kiribati"
        "name": "The Republic Of Kiribati"
    }]
}
```
where
* `realm`: mandatory, identifies the realm under which this datatree is being defined
* `tree`: mandatory, one-word lower-case, the unique name of a datatree in this realm
* `treenodes`: mandatory, an array of objects, where each object defines one node in the tree

### Processing

Each call to `tree_set()` replaces all the nodes of this datatree in `datatrees` with the new set of nodes, if the call passes all validations and succeeds. In `datatrees` each node has a unique ID, and this ID is assigned by the system for each row.

### Response

The data block of the response will be empty if the call succeeds

## `tree_get()`

### Request

``` json
{
    "realm": "nasdaq",
    "tree": "securitytypes",
}
```
where both the parameters are mandatory.

### Processing

The call will return an error if the calling user does not belong to the `realm` or if a tree with the name `tree` does not exist. Else it will return all the nodes of that tree.

### Response

The response will contain one array
``` json
{
    "treenodes": [{
        "path": "/europe/northireland",
        "name": "Northern Ireland"
    },{
        "path": "/europe/france"
        "name": "France"
    },{
        "path": "...",
        "name": "..."
    }]
}
```
whose format and contents will be the same as the request in `tree_set()`.