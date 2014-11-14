### Overview

Some portions of this page have been translated from [[the Japanese version|http://wiki.lifesciencedb.jp/mw/BH13.13/D2RQ]].

[[D2RQ|https://github.com/d2rq/d2rq]] Surveying tools to RDFize data in RDB

[[http://d2rq.org/images/architecture.png]]
## Merits
* Doesn't need to setup a triple store first.
* Can use reliable and high-performance RDBMSes such as Oracle.
* Supports Oracle, MySQL, PostgreSQL, SQL Server, HSQLDB, Interbase/Firebird.
* Can also obtain an RDF dump.

## Related tools

* [[ARC2*|http://github.com/semsol/arc2/wiki]] (Cannot map to an ER model)
* [[db2triples|https://github.com/antidot/db2triples]]
* [[Triplify|http://triplify.org/Overview]]
* [[Sparqlify|https://github.com/AKSW/Sparqlify]]
> For the moment, only the PostgreSQL database system is supported.
> Only a subset of SPARQL 1.0 + Sub-Queries is supported: For instance, the implementation of aggregate functions including COUNT is still pending.
> Support for Sparql 1.1 property paths is very unlikely in the near future.

* [[Ultrawrap|http://capsenta.com/architecture/]]
* [[Virtuoso RDF View|http://virtuoso.openlinksw.com/whitepapers/relational%20rdf%20views%20mapping.html]]

## Install & Deploy

* See [[here|https://github.com/d2rq/d2rq]].

## Mapping file generation

* D2RQ has a tool to generate a mapping file automatically called [[generate-mapping|http://d2rq.org/generate-mapping]].
* An example in the case of MySQL

` ./generate-mapping -o mapping.ttl -u user1 -p pass jdbc:mysql://mysql.server.jp:3306/MEDLINE `
* Usually you need to edit the file to be tailored to your needs, such as defining URI patterns for a primary key.

## Dumping RDF file
` ./dump-rdf -f N3 -o dump_rdf.nt ./mapping.ttl `
* Supported formats are “TURTLE”, “RDF/XML”, “RDF/XML-ABBREV”, “N3”, and “N-TRIPLE”(default).

## Unsupported SPARQL keywords

* FROM
* VALUES

## Known issues

* Combined use of OPTIONAL and FILTER makes FILTER condition void. (You can get [[a patch to fix this|https://github.com/d2rq/d2rq/pull/203]].)
* FILTER conditions are not reflected on the corresponding SQL queries, and this makes the query process very inefficient (the SPARQL result is fine).

Taking the following SPARQL query as an example,
```
SELECT DISTINCT ?s ?o WHERE {
  ?s togows:ti ?o ;
    colil:pdate ?d .
FILTER(?d = "2014-01-02")
}
```
D2RQ generates the following query, where no mention concerning the FILTER condition is there.
```
SELECT DISTINCT `T1_TITLES`.`TITLE`, `T2_PMID_PDATE`.`PDATE`, `T1_TITLES`.`PMID`
  FROM `PMID_PDATE` AS `T2_PMID_PDATE`, `TITLES` AS `T1_TITLES`
  WHERE `T1_TITLES`.`PMID` = `T2_PMID_PDATE`.`PMID`
```

This applies to BINDINGS statements as well, those are not reflected in the SQL query.  If support for VALUES is added, those would also need to be reflected in the SQL.