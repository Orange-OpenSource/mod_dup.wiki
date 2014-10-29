= Migrate/Dup/Apache call sequence =

== Request not migrated ==
This sequence diagram shows how the different Apache filters are called when a request is not migrated.

This is what happens when a request is:
* duplicated with mo_dup
* Simply executed with no duplication

![](https://raw.githubusercontent.com/Orange-OpenSource/mod_dup/master/docs/design/png/dup_migrate_not_migrated_apache_calls.png)

Click here to view the image in large size : [[https://raw.githubusercontent.com/Orange-OpenSource/mod_dup/master/docs/design/png/dup_migrate_not_migrated_apache_calls.png]]

Explications:

1. A client performs an http request on a location which mod_dup and mod_migrate are activated
1. Apache receives the request, do some work and call all the translate_name hooks