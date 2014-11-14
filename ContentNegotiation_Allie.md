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
* Sending a HTTP header **Accept: application/ld+json** along with the request

```
 curl -IH 'Accept: application/ld+json' 'http://allie.dbcls.jp/pair/SPF;specific+pathogen-free' 
```


* Supported formats are “TURTLE”, “RDF/XML”, “RDF/XML-ABBREV”, “N3”, and “N-TRIPLE”(default).


Taking the following SPARQL query as an example,
```
SELECT DISTINCT ?s ?o WHERE {
  ?s togows:ti ?o ;
    colil:pdate ?d .
FILTER(?d = "2014-01-02")
}
```

` curl -IH 'Accept: application/ld+json' 'http://allie.dbcls.jp/pair/SPF;specific+pathogen-free' `

