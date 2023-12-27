IDshield is built as an extended version of Keycloak, with functionality which does not exist in Keycloak.

Keycloak deals with users, groups and access rights, and has a lot of tables. Therefore Keycloak needs its own database and stores data in these tables. IDshield needs a few tables which are not present in Keycloak, and therefore our code uses a separate database to avoid any interference with present and future versions of Keycloak.

# `rawcaps`: list of raw capabilities

All capabilities assigned to users are typically an n-tuple with one raw capability, zero or more `scope` constraints and zero or more `limit` constraints. The names of the raw capabilities needs to be stored in a master table for sanity check purposes when authorization rules are updated. Against each raw capability will be listed the list of permitted `scope` attributes and `limit` attributes.

* `id`: mandatory, internally generated unique integer
* `realm`: mandatory, as per Keycloak realm identifiers
* `shortname`: mandatory, unique (within the realm) string, one-word all-lower-case name for the capability
* `longname`: mandatory, string, human-readable descriptive text
* `scopes`: mandatory, array of one-word strings, names of the scope attributes which are permissible against this capability
* `limits`: mandatory, array of one-word strings, the names of the limit attributes which are possible against this capability
* `newname`: optional, string, one-word all-lower-case, name of another capability, if a remapping is implemented
* various administrative and audit-trail related fields

The `newname` column is only used in cases when two capabilities mean the same thing. This is useful when for some reason the name of a capability is being deprecated and a new capability is being added in its place, but the authorisation database has lots of entries with the old name. In such cases, entries in the `rawcaps` table with `shortname` of `A` and `B` may both coexist, but if the record for `A` has `newname == B`, then it means that the capability `A` is deprecated. This means that when IDshield loads `usercaps` and `groupcaps` from backing store, it will replace all occurrences of `A` in its cache with `B` and treat the two as identical. When it sees any occurrence of `A` in any `opreq` of any `authz_check()` call, it will replace it with `B`. Thus, all internal processing will treat `A` as `B`.

# `datatrees`: information trees

IDshield will allow the administrator to define master tables with tree structures as described in [the page on authorisation](Authorisation-in-IDshield). Each tree will have a unique name. Each row in the master table will define a node in a tree. All nodes of all trees will be kept in a single master table. The table structure will be
* `treename`: mandatory, string, all nodes of a single tree will have the same value for this column. Examples will be `region`, `dept`, `rank`, `prodcategory`, *etc*
* `id`: mandatory, unique integer, assigned by the system, starting with `1`
* `parent`: mandatory, integer, pointing to another row in the tree which is its parent. For root nodes, the value here will be `0`
* `shortname`: mandatory, one-word string, lower-case, indicating the short name of the node, *e.g.* `northam`, `guangzhou` or `sectionhd` for North America, Guangzhou or Section Head
* `longname`: mandatory, string, mixed-case, for information and readability purposes, *e.g.* `North America` or `Senior Lead Engineer`
* various administrative and tracking fields for audit trail purposes

This representation of trees of nodes eliminates any restriction on tree depth, or on the number or specific purpose of trees. Each organisation may define trees of nodes as it sees fit, and attach capabilities and data objects against each node.