This page explains how to activate and configure mod_dup. 

Example of a minimal configuration in /etc/apache2/mods-enabled/dup.conf:
>     <Location /my_duplicated_location>
>         # Duplicate 15% of all matched requests to www.stagingserver.com
>         DupDestination www.stagingserver.com 15
>         # Match all the requests that contain anything
>         DupRawFilter ".*"
>     </Location>

# Internal model
mod_dup works by building a list of commands per apache Location and DupDestination    
there must be at least one DupFilter or DupRawFilter per DupDestination for requests to be duplicated

# Location dependent directives  

The following directives are only accessible under an Apache location.  

`DupDestination <host>[:<port>] [dup_percentage]`  
* The Host and Port to send the requests that match the following filters criteria
* Port defaults to 80 if unspecified.
* By default, 100% of matched requests are duplicated but you may also specify a percentage, for instance if your    staging servers are less powerful than production.
* **This directive is mandatory, it must be present at least once per Location**

`DupApplicationScope <PATH|QUERY_STRING|URL|HEADERS|URL_AND_HEADERS|BODY|ALL>`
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


# Configuration independant from the location
These all have default values and don't need to be redefined for mod_dup to work.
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

# A complete example

```bash
DupQueue 1 100
DupThreads 10 10
DupTimeout 600

# We activate DupModule on the location /main/server
# Requests path that do not begin by this path will therefore not be interpreted by mod_dup
<Location /main/server>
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
```

# Troubleshooting
* First if you have problems starting Apache, then your configuration is probably incorrect, if you read precisely the errors, it will hint you at what went wrong.
* Now Once you get Apache to start, It is often hard to know if a request is duplicated or not.<br> For this, you can add the X_DUP_LOG: true header in your request to get info about what happened or did not happen

An apache path with no DupFilter or DupRawFilter defined will not answer anything interesting:
```bash
curl -H'X_DUP_LOG: true' -i localhost:8042/dup_test/comp_test1
HTTP/1.1 200 OK
Date: Thu, 10 Aug 2017 14:57:47 GMT
Server: Apache/2.2.22 (Ubuntu)
UNIQUE_ID: 703345351
Last-Modified: Mon, 10 Jul 2017 16:07:52 GMT
ETag: "40134-4-553f8c8f44600"
Accept-Ranges: bytes
Content-Length: 4
```

A path with Dup properly configured but no filter matched: you get an X_DUP_LOG answer that it was not duplicated:
```bash
curl -H'X_DUP_LOG: true' -i localhost:8042/dup_test/dup
HTTP/1.1 200 OK
Date: Thu, 10 Aug 2017 14:51:19 GMT
Server: Apache/2.2.22 (Ubuntu)
UNIQUE_ID: 959081885
Last-Modified: Mon, 10 Jul 2017 16:07:52 GMT
ETag: "40164-3-553f8c8f44600"
Accept-Ranges: bytes
Content-Length: 3
X_DUP_LOG: The request is not duplicated, having found 3 DupDestination(s) and attempted to match 10 DupFilter or DupRawFilter
X-COMPARE-STATUS: NOT REACHED
```

A request that matches 2 destinations, is duplicated twice:
```bash
curl -H'X_DUP_LOG: true' -i 'localhost:8042/dup_test/dup?love=hate&second=location'
HTTP/1.1 200 OK
Date: Thu, 10 Aug 2017 15:02:09 GMT
Server: Apache/2.2.22 (Ubuntu)
UNIQUE_ID: 701341300
Last-Modified: Mon, 10 Jul 2017 16:07:52 GMT
ETag: "40164-3-553f8c8f44600"
Accept-Ranges: bytes
Content-Length: 3
X_DUP_LOG: The request is duplicated, URL_AND_HEADERS filter: "location" matched: "location" Destination: localhost:16555 AND URL_AND_HEADERS filter: "hate" matched: "hate" Destination: localhost:8043
X-COMPARE-STATUS: NOT REACHED
```
