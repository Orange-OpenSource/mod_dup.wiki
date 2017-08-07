This page explains how to activate and configure mod_dup. 

# Configuration independant from the location

* `DupQueue <min> <max>`  
  Default 1 10  
  Sets the minimum and maximum size of the internal request queue of each thread.  
  Once the maximum size is reached, a new thread will be spawned.  
  If the size falls below the minimum a thread is destroyed.  

* `DupThreads <min> <max>`  
  Default 1 10  
  Sets the minimum and maximum number of threads per Apache process.  
  If the maximum number of threads is reached, and all queues are full, new requests will get dropped.  

* `DupTimeout <ms>`  
  Default 0 : no timeout  
  The timeout for outgoing requests in milliseconds.  

* `DupName <name>`  
  Default ModDup  
  The name of the program which gets displayed in the logs as a prefix.  

* `DupUrlCodec apache`  
  Default unset, default url codec  
  Sets the URL codec to use during the request duplication process: by default + are decoded as blank space, the apache url codec will not decode + as space.   

# Location dependent directives  
The following directives are only accessible under an Apache location.  
For instance:  
>     <Location /spp>
>         # Activation of the module on the location /spp
>         Dup
>         # Filtering all the requests that contain the SID attribute
>         DupRawFilter "SID" "."
>         Allow from All
>     </Location>
* `Dup`  
   Must be declared in each Location for Dup to be properly activated
* `DupDestination <host>[:<port>] [dup_percentage]`  
   The Host and Port to send the requests that match the filters criteria  
Port defaults to 80 if unspecified.
By default, 100% of matched requests are duplicated but you may also specify a percentage, for instance if your staging servers are less powerful than production.

## Modifiers

* `DupApplicationScope VALUE`
   Possible values are:
  * `ALL`     // Apply directives on both Header and Body request parts
  * `HEADER`  // Apply directives on Header only
  * `BODY`    // Apply directives on Body only
        
* `DupDuplicationType VALUE`
  Sets the duplication type of all the filters following this declaration
  Possible values are:
  * `NONE`                        // Do not duplicate, is the default or used in enrichment mode
  * `HEADER_ONLY`                 // Duplication only the HTTP HEADER of matching requests
  * `COMPLETE_REQUEST`            // Duplication HTTP HEADER AND BODY of matching requests
  * `REQUEST_WITH_ANSWER`         // Duplication HTTP REQUEST AND ANSWER of matching requests

## Filtering

Incoming requests can be filtered. If filters are specified at least one of them needs to match for a request to be duplicated.

* `DupFilter <param> <regexp>`

  Filters the content of GET or POST params using a reg exp which needs to match.
  The filter application (Header or Body) depends on the last DupApplicationScope directive call

  Example:
```bash
    DupApplicationScope "HEADER"
    DupFilter "INFOS" "(A|B|C)"
```

matches ?param1=x&infos=A&other=none

Will not apply the filter on the body part of the request

* `DupRawFilter <HEADER|BODY|ALL> <regexp>`

  Filters the content of the whole HEADER, BODY or ALL using a reg exp which needs to match.
  Useful for matching more complex queries which don''t use HTTP params

  Example:
```bash
  DupRawFilter "Some secret sentence"`
```
Keep in mind that RawFilters cost more than regular Filters as the regex are applied on a whole segment instead of a parsed segment

## PreventFiltering

This directives define filters that, when matched, will stop the analyse of the request and prevent any duplication.
They are applied before any Filter or RawFilter.

* `DupPreventFilter <param> <regexp>`

  Filters the content of GET or POST params using a reg exp which needs to match.
  The filter application (Header or Body) depends on the last DupApplicationScope directive call
  When the filter matches, no duplication is performed
  Example:
```bash
    DupApplicationScope "HEADER"
    DupPreventFilter "INFOS" "(A|B|C)"
```

matches ?param1=x&infos=A&other=none

Will not apply the filter on the body part of the request

* `DupPreventRawFilter <HEADER|BODY|ALL> <regexp>`

  Filters the content of the whole HEADER, BODY or ALL using a reg exp which needs to match.
  Useful for matching more complex queries which don''t use HTTP params
  when the filter matches, no duplication is performed
  Example:
```bash
  DupPreventRawFilter "Some secret sentence"`
```
Keep in mind that PreventRawFilters cost more than regular PreventFilters as the regex are applied on a whole segment instead of a parsed segment

## Substitutions

Once mod_dup decides to duplicate a request it will apply all substitutions in their defined order.

* `DupSubstitute Attribute RegExp ReplacementValue`

  Applies RegExp on specified Attribute. Each match will be replaced by ReplacementValue

Example:
```bash
  DupSubstitute "param3" "(.+)" "new_value"`
```
Replaces the value of the attribute param3 with "new_value"

* `DupRawSubstitute RegExp Replace`

  Same as DupSubstitute but applies to the whole HEADER, BODY or ALL depending on the application scope previously defined
 
  E.g.:

```bash
  DupRawSubstitute "(.*) wrong words (.*)" "\1 fixed stuff \2. FTFY"
```
Logging and monitoring
======================

# A complete example

```bash
DupQueue 1 100
DupThreads 10 10
DupTimeout 600

# We activate DupModule on the location /main/server
# Requests path that do not begin by this path will therefore not be interpreted by mod_dup
<Location /main/server>
  # Simple module activation
  Dup 
  
  # For this location we duplication the request with the server answer
  DupDuplicationType REQUEST_WITH_ANSWER
  
  # The following instructions will only apply on the HEADER part of the request
  DupApplicationScope HEADER

  # The host (ip or name) to send the requests to and the port
  DupDestination "myTargetHost:8080"
          
  ## Duplication of any SID
  ## This filter only applies to the request HEADER
  DupFilter "SID" "."

  ## No duplication of requests with non migrated fields
  ## This filter only applies to the request HEADER
  DupPreventFilter "MOVIES" "Pulp|Fiction"

  # The following instructions will only apply on the HEADER part of the request
  DupApplicationScope BODY

  ## Duplication of the requests containing &random=true in their body
  ## This filter only applies to the request HEADER
  DupFilter "Random" "true"

  Allow from all
</Location>