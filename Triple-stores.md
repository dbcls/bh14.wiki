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

Raoul & Francesco & Simon

*  [On-The-Fly RDF converter for VCF files](https://github.com/dbcls/bh14/wiki/On-The-Fly-RDF-converter)
*  Sesame interfacing with a NoSQL database

Thierry & Yasunori

*  QA of public SPARQL endpoints - see [[Yummydata]]
*  focus on up-time/interoperability/performance, application specific impact of life science data, scope (research vs. production)

Robert & Toyofumi, Yasunori

*  [SPARQL on GMOD Chado](JBrowse-on-Sparqlify-on-Chado) (Robert B)
*  MEDLINE (Toyofumi)
*  D2R mapping (relational database to RDF mapping) ( [[project page|D2RQ]], [D2RQ info. (in Japanese)](ttp://wiki.lifesciencedb.jp/mw/BH13.13/D2RQ))
*  JBrowse on PubAnnotation (Robert B)

Joachim

*  RDF-to-JSON-LD conversion
*  NoSQL databases
*  benchmarking
   * [SPARQL test](http://www.sparqltest.org/)
   * [triple store SPARQL 1.1 support survey (mainly in Japanese)](http://wiki.lifesciencedb.jp/mw/BH12.12/SPARQL11test)

### Day 1

*  SPARQL endpoint monitoring/QA - see [[Yummydata]]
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

### Day 2

*  SPARQL endpoint monitoring/QA - see [[Yummydata]]
   *  replace Yummydata's visualization with d3sparql (still evaluating)
   *  old Yummydata site is not available; temporarily (?) deployed to OpenShift (Paas)
*  federated SPARQL query benchmarking
   *  based on the the current Sparql builder(Yamaguchi,Kobayashi,etc.), to implement the function of cross-endpoint query
*  D2R
   *  encountered that D2R's query optimization is sub-par
   *  exploring other solutions (Sparqlify -- some bugs, but better approach; requested evaluation copy of commercial tool Ultrawrap)
   *  configured D2R to interface with MEDLINE tables; run some test queries
*  on-the-fly RDFization (for SPARQL queries)
   *  discussed best-strategies about indexing of VCF data components (Lucene, tabix, B-trees, ...)
   *  explored parsing VCF in Ruby using HTS via JRuby
*  RDF in NoSQL
   *  configured Hadoop & Hive
   *  converted more PubChemRDF into JSON-LD; loaded into Hive and run some test queries

### Day 3

*  SPARQL endpoint monitoring/QA - see [[Yummydata]]
   *  replace Yummydata's visualization with d3sparql (still evaluating)
   *  yummydata.org restarted by Andrea on 2014-11-12, see http://yummydata.org/test/
       * fuseki and website up!
       * monitoring data: to update
*  RDF in NoSQL
   *  Elasticsearch installed, configured, test data loaded
   *  pondered about benchmarking use cases -- no fair solution across Hive, Elasticsearch, others

### Day 4

*  Thierry/Yasunori: SPARQL endpoint monitoring/QA - see [[Yummydata]]
   *  using d3sparql to show list of monitoring results - done
   *  using d3sparql for results in graphics/plot - ongoing
   *  development/test server setup at DBCLS, with local Fuseki installation
*  D2R
   *  Robert
      *  Sparqlify environment setup, fixing bugs
         *  concurrent query planning bugs
         *  web app crashes if PostgreSQL queries are killed
         *  incomplete JAR deployed
   *  Toyofumi
      *  documented approach (D2R & Medline) in BioHackathon wiki
      *  Allie (searches abbreviations, gives you the long form), web service content negotiation for JSON-LD added
*  on-the-fly RDFization
   *  Raoul & Francesco
      *  able to perform SPARQL 1.1 queries on VCF files (Picard libraries)
      *  working on a SPARQL endpoint in JRuby (Ruby RDF)
      *  experimenting with different indexes for better performance
   *  Simon
      *  on-the-fly RDFization using Sesame (based on Jerven's code) as well as Jena (new approach)
*  Joachim: RDF in NoSQL
   *  Elasticsearch configured and some test data loaded
   *  converting DBpedia, more PubChemRDF, and Mouse variation data to JSON-LD
*  Tazro: Converting Joachim's script into docker file
   *  Dockerfiles are on [my github repo](http://github.com/inutano/bh14-docker-recipes)
   *  can be pulled from [Docker Hub Repository](https://hub.docker.com/u/inutano/)
   *  Push to github repo will automatically build on docker hub
   *  Next: data loading scripts into the container and configuration
*  Hongyan: federated SPARQL query benchmarking
    
   * http://fsearch.dbcls.jp/bio2rdf/ -ongoing
      * establised with FedX for Bio2RDF data (done)
      * to do: out put hint message when system exception or error occurs
     
   * generate SPARQL query[see G8]:
      * input: two input classes & an endpoint list
      * out: SPARQL query (on going)
          * the generated queries are nearly exponential growth as the length of paths increase(need reducing search space)

### Day 5

*  Thierry/Yasunori: SPARQL endpoint monitoring/QA - see [[Yummydata]]
   *  Monitoring results: data types refactoring (plain literals -> XML literals) <-> Andrea
   *  evaluating Quartz to replace cron for scheduled monitoring tasks
   *  documented project in [[Yummydata]]
*  D2R
   * Robert: Sparqlify query generation is much better than D2R's, but is a bit odd in that the SPARQL-to-SQL translation seems partly non-deterministic; the same query structure is translated differently every time.  This can confuse Postgres's query planner and cause unstable performance.
   *  *live demo*
*  Toyofumi: D2R and Content-Negotiation for JSON-LD
   *  documented approach ([[D2R & Medline|D2RQ]]) in BioHackathon wiki
   *  documented approach ([[Content-Negotiation for JSON-LD & Allie|ContentNegotiation_Allie]]) in BioHackathon wiki
*  Raoul & Francesco: on-the-fly RDFization
   *  *live demo*
*  Hongyan: federated SPARQL query benchmarking
   *   Modify the program to facilitate an early branch-and-cut algorithm
*  Joachim: RDF in NoSQL
   *  [dev-setup](https://github.com/joejimbo/dev-setup): Elasticsearch, Hive, Virtuoso, 4store, Jena/TDB, etc., installation & config scripts
   *  add MongoDB, RethinkDB, maybe AllegroGraph (benchmarking restricted by license)
   *  [bh14-notriples](https://github.com/joejimbo/bh14-notriples): Sample data download-convert-load-benchmark scripts (work in progress)
   *  *live demo*
*  Tazro: Converting Joachim's script into docker file
   *  [bh14-docker-recipes](https://github.com/inutano/bh14-docker-recipes)
   *  For instance, `sudo yum update && sudo yum install -y docker && sudo service docker start && sudo docker run -it -p 8890:8890 inutano/virtuoso` to run docker container to launch virtuoso on a plain AWS instance.
   *  *live demo?*