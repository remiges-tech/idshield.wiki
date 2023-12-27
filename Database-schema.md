IDshield is built as an extended version of Keycloak, with functionality which does not exist in Keycloak.

Keycloak deals with users, groups and access rights, and has a lot of tables. Therefore Keycloak needs its own database and stores data in these tables. IDshield needs a few tables which are not present in Keycloak, and therefore our code uses a separate database to avoid any interference with present and future versions of Keycloak.

# `datatrees`: trees in which users and data objects are organised

IDshield will allow the administrator to define master tables with tree structures as described in [[Authorisation-in-IDshield]]. Each tree will have a unique name. Each row in the master table will define a node in a tree. All nodes of all trees will be kept in a single master table. The table structure will be
* `treename`: mandatory, string, all nodes of a single tree will have the same value for this column. Examples will be `region`, `dept`, `rank`, `prodcategory`, *etc*
* `id`: mandatory, unique integer, assigned by the system, starting with `1`
* `parent`: mandatory, integer, pointing to another row in the tree which is its parent. For root nodes, the value here will be `0`
* `shortname`: mandatory, one-word string, lower-case, indicating the short name of the node, *e.g.* `northam`, `guangzhou` or `sectionhd` for North America, Guangzhou or Section Head
* `longname`: mandatory, string, mixed-case, for information and readability purposes, *e.g.* `North America` or `Senior Lead Engineer`
* various administrative and tracking fields for audit trail purposes
