### Overview

Our themes are

*  **benchmarking**
*  **SPARQL endpoint QA**
*  **RDF in a non-triple store context** 

### Projects

Hongyan

*  benchmarking
*  federated SPARQL queries
*  Bio2RDF

Raoul & Francesco

*  on-the-fly RDF generation
*  Sesame interfacing with a NoSQL database

Thierry & Yasunori

*  QA of public SPARQL endpoints - see [[Yummydata]]
*  focus on up-time/interoperability/performance, application specific impact of life science data, scope (research vs. production)

Robert & Toyofumi, Yasunori

*  GMOD Chado (Robert)
*  MEDLINE (Toyofumi)
*  D2R mapping (relational database to RDF mapping) ( [[project page|D2RQ]], [D2RQ info. (in Japanese)](ttp://wiki.lifesciencedb.jp/mw/BH13.13/D2RQ))
*  JBrowse (Robert)

Joachim

*  RDF-to-JSON-LD conversion
*  NoSQL databases
*  benchmarking

### Day 1

*  SPARQL endpoint monitoring/QA
   *  Yasunori joined us!
   *  continuation/extension of [[Yummydata]] (BH12)
   *  reviewed other SPARQL QA solutions
*  federated SPARQL query benchmarking
   *  prepared SPARQL queries for Bio2RDF
   *  looked into which Bio2RDF datasets to use
*  D2R
   *  GMOD Chado set up
   *  MEDLINE imported
   *  basic D2R config for Chado; D2R unit tests are running
   *  D2R installed for MEDLINE
*  on-the-fly RDFization (for SPARQL queries)
   *  decided to query raw VCF files
   *  evaluating Jena vs. Sesame Java libraries
*  RDF in NoSQL
   *  installed rdf2json
   *  installed Elasticsearch and Hadoop
   *  installed Jena (TDB store), Virtuoso and 4store (comparison)
   *  test loaded some PubChemRDF into the triple stores
