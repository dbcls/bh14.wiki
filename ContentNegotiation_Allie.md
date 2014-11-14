### Overview

We enable Content Negotiation for JSON-LD in [[Allie|http://allie.dbcls.jp]] 
(Allie is a search service for abbreviations and long forms utilized in the life science domain) .

[[D2RQ|https://github.com/d2rq/d2rq]] Surveying tools to RDFize data in RDB

[[http://d2rq.org/images/architecture.png]]
## Merits
* Doesn't need to setup a triple store first.
* Can use reliable and high-performance RDBMSes such as Oracle.
* Supports Oracle, MySQL, PostgreSQL, SQL Server, HSQLDB, Interbase/Firebird.
* Can also obtain an RDF dump.



## Content negotiation
* Sending a HTTP header **Accept: application/ld+json** along with the request ([[URL specification of Allie|http://allie.dbcls.jp/help_en.html#sec_4]])

```
 curl -IH 'Accept: application/ld+json' 'http://allie.dbcls.jp/pair/SPF;specific+pathogen-free' 
```

* Response

```
 HTTP/1.1 303 See Other
 Date: Fri, 14 Nov 2014 03:16:06 GMT
 Server: Apache/2.2.23 (Unix) Phusion_Passenger/2.2.7
 Content-Type: application/ld+json
 Location: http://allie.dbcls.jp/pair/SPF%3bspecific+pathogen-free.jsonld
```

* The Location header gives the URL of the document that you requested

```
 http://allie.dbcls.jp/pair/SPF%3bspecific+pathogen-free.jsonld
```



