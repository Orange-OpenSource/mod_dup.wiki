Welcome to the mod_dup wiki!

=mod_dup=
mod_dup allows to match HTTP Request URL,Query String, Headers and Body using regular expressions, and performs certain operations on these matched requests.

The following operations are possible, per filter and location

== Duplicate Requests ==
Use this mode to transparently perform the request on two different servers for different possible purposes:
* Mirroring
* Database migration/upgrade with no downtime
** Setup a new database with a new WebService that calls it
** Install mod_dup on the old WebService to Duplicate requests from the old WebService to the new, so that inserts are performed on both DBs
** Perform a backup up the old DB and a restore on the new DB, restoring only what is not newer on the new DB than the backup
** Voila, you have a fully consistent new DB 
== Duplicate Requests and Responses ==
Use this mode to pre-validate an N+1 code version
* Setup your new WebService code on a new server
* Install mod_compare on the new Server
* Install mod_dup on the old server
* mod_compare will tell you which requests yielded a different result on N and N+1 servers

== Proxy Requests ==
You want to send clients matching a set of criteria to another server, but what you match is to be found in the BODY of the request.

mod_rewrite with [P] would do that but only matching your URL or Query String, here mod_dup will also match the BODY of the request.

== Configurations ==
To configure the request duplication module see: [[mod_dup_exploit]]


=mod_compare=
mod_compare allows to compare the response header and body of HTTP Requests between two web services. mod_compare receives an http request which contains the response header and body of the first Web Service that will be compared to the response of the web service installed in the same server of mod_compare.

In order to work fine, the input request must contain the following header:

**Duplication Type: Response**

and must respect the "dup format":

URL -> the URL of orifinal request

BODY -> XXXXXXXX{request_body}XXXXXXXX{response_header}XXXXXXXX{response_body}


The first 8 characters indicate the size of the request body. Then the request body, 8 characters for the size of the response header, the response header, 8 characters for the size of the response body and the response body.
Following an example of an HTTP request:
URL 'http://localhost:8080/service_name?REQUEST=getPage' 
BODY '00000011RequestBody00000062UNIQUE_ID: 1784603073\nContent-Type: text/xml; charset=UTF-8\n00000011PageContent'

The following operations are possible:

== Response Comparison ==
Use this mode to perform the response comparison of  two different servers.
If the responses do not match, mod_compare writes the differences in a file.

== No Comparison  ==


== Configurations ==
To configure the request comparison module see: [[mod_comp_exploit]]
