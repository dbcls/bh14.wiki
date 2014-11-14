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
 curl -IH 'Accept: application/ld+json' 'http://allie.dbcls.jp/pair/SPF;suprofen' 
```

* Response: location of a document

```
 HTTP/1.1 303 See Other
 Date: Fri, 14 Nov 2014 03:16:06 GMT
 Server: Apache/2.2.23 (Unix) Phusion_Passenger/2.2.7
 Content-Type: application/ld+json
 Location: http://allie.dbcls.jp/pair/SPF%3bsuprofen.jsonld
```

* The Location header gives the URL of the document that you requested

```
 curl 'http://allie.dbcls.jp/pair/SPF%3bsuprofen.jsonld'
```

* Response: JSON-LD

```
{ "@graph": [
    { "@id": "http://purl.org/allie/id/shortform/354107",
      "@type" : [ "http://purl.org/allie/ontology/201108#ShortForm" ] ,
      "http://www.w3.org/2000/01/rdf-schema#label" : [ { "@value" : "SPF" , "@language" : "en" } ] } ,
    { "@id": "http://purl.org/allie/id/longform/1560676",
      "@type" : [ "http://purl.org/allie/ontology/201108#LongForm" ] ,
      "http://www.w3.org/2000/01/rdf-schema#label" : [ { "@value" : "suprofen" , "@language" : "en" } ,
        { "@value" : "(\u30D7\u30ED\u30D4\u30AA\u30F3\u9178\u7CFB\u975E\u30B9\u30C6\u30ED\u30A4\u30C9\u6027\u6297\u708E\u75C7\u85AC) \u30B9\u30D7\u30ED\u30D5\u30A7\u30F3" , "@language" : "ja" } ] } ,
    { "@id": "http://purl.org/allie/pair/SPF;suprofen",
      "http://www.w3.org/2000/01/rdf-schema#isDefinedBy" : [ "http://purl.org/allie/pair/SPF;suprofen.rdf" ] ,
      "http://www.w3.org/2002/07/owl#sameAs" : [ "_:vb1378507" ] ,
      "http://xmlns.com/foaf/0.1/page" : [ "http://purl.org/allie/pair/SPF;suprofen.html" ] } ,
    { "@id": "_:vb1378507",
      "@type" : [ "http://purl.org/allie/ontology/201108#PairCluster" ] ,
      "http://www.w3.org/2004/02/skos/core#exactMatch" : [ "http://purl.jp/bio/10/lsd/term/E110755" ] ,
      "http://purl.org/allie/ontology/201108#appearsIn" : [ "_:vb10411385" ] ,
      "http://purl.org/allie/ontology/201108#contains" : [ "_:vb1378508" ] ,
      "http://purl.org/allie/ontology/201108#frequency" : [ { "@value" : "5" } ] } ,
    { "@id": "_:vb1378508",
      "@type" : [ "http://purl.org/allie/ontology/201108#PairList" ] ,
      "http://purl.org/allie/ontology/201108#hasMemberOf" : [ "http://purl.org/allie/id/pair/1547931" ,
        "http://purl.org/allie/id/pair/1547804" ] } ,
    { "@id": "_:vb10411385",
      "@type" : [ "http://purl.org/allie/ontology/201108#PubMedIDList" ] ,
      "http://purl.org/allie/ontology/201108#hasMemberOf" : [ "http://togows.dbcls.jp/entry/ncbi-pubmed/11409928" ,
        "http://togows.dbcls.jp/entry/ncbi-pubmed/10425348" ,
        "http://togows.dbcls.jp/entry/ncbi-pubmed/6714853" ,
        "http://togows.dbcls.jp/entry/ncbi-pubmed/15063031" ,
        "http://togows.dbcls.jp/entry/ncbi-pubmed/8040753" ] }
] }
```

