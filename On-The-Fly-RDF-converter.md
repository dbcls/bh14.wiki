Develop an On The Fly RDF converter to expose files, RDBMS or noSQL databases as SPARQL endpoints.

This will be developed using JRuby with [https://github.com/ruby-rdf](Ruby-RDF) libraries and Java with [https://jena.apache.org/](Apache Jena) API.

Working Group:

* [Francesco Strozzi](https://github.com/fstrozzi) 
* [Raoul J.P. Bonnal](https://github.com/helios)
* [Simon Jupp] (https://github.com/simonjupp)

![VCF OTF Team](https://dl.dropboxusercontent.com/u/16636340/IMG-20141112-WA0000.jpeg)

# Querying VCF files

We are exploring several approaches to query data in a VCF file using a SPARQL query. 

## Approach 1. JRuby

With JRuby we can use [samtools/htsjdk](https://github.com/samtools/htsjdk) libraries for manipulating VCF, BED, SAM, BAM files. With this approach we can quickly prototype our solution and maybe later create proper Java libraries, sharable by alternatives approaches and/or applications.

Main query
~~~sparql
PREFIX ensembl: <http://rdf.ebi.ac.uk/resource/ensembl/>
prefix faldo: <http://biohackathon.org/resource/faldo#>
prefix taxon: <http://identifiers.org/taxonomy/>
prefix skos: <http://www.w3.org/2004/02/skos/core#>
prefix ensemblvariation: <http://rdf.ebi.ac.uk/terms/ensemblvariation/>
prefix dc: <http://purl.org/dc/terms/>
prefix exon: <http://rdf.ebi.ac.uk/resource/ensembl.exon/>
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix transcript: <http://rdf.ebi.ac.uk/resource/ensembl.transcript/>
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix identifiers: <http://identifiers.org/>
prefix obo: <http://purl.obolibrary.org/obo/>
prefix sio: <http://semanticscience.org/resource/>
prefix term: <http://rdf.ebi.ac.uk/terms/ensembl/>
prefix protein: <http://rdf.ebi.ac.uk/resource/ensembl.protein/>
prefix vcf: <http://rdf.ebi.ac.uk/terms/ensemblvariation/vcf/>

select ?s ?quality where {
?s faldo:location ?location .
?location faldo:reference [ dc:identifier "Y" ] .
?location faldo:begin [ faldo:position ?begin ] .
?location faldo:end [ faldo:position ?end ] .
?s vcf:quality ?quality .
FILTER(?begin >= 2749180) .
FILTER(?end <= 2755180) .
}
~~~

We need to extract those values, why not query the content of the where clause and extract them

~~~sparql
prefix ensembl: <http://rdf.ebi.ac.uk/resource/ensembl/>
prefix faldo: <http://biohackathon.org/resource/faldo#>
prefix taxon: <http://identifiers.org/taxonomy/>
prefix skos: <http://www.w3.org/2004/02/skos/core#>
prefix ensemblvariation: <http://rdf.ebi.ac.uk/terms/ensemblvariation/>
prefix dc: <http://purl.org/dc/terms/>
prefix exon: <http://rdf.ebi.ac.uk/resource/ensembl.exon/>
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix transcript: <http://rdf.ebi.ac.uk/resource/ensembl.transcript/>
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix identifiers: <http://identifiers.org/>
prefix obo: <http://purl.obolibrary.org/obo/>
prefix sio: <http://semanticscience.org/resource/>
prefix term: <http://rdf.ebi.ac.uk/terms/ensembl/>
prefix protein: <http://rdf.ebi.ac.uk/resource/ensembl.protein/>
SELECT ?chr ?start ?end
WHERE { 
  ?s faldo:location [ faldo:reference [ dc:identifier ?chr ] ] . 
  ?s faldo:location [ faldo:begin [ faldo:position [ <filter_by> ?start ]]].
  ?s faldo:location [ faldo:end [ faldo:position [ <filter_by> ?end ]]]. 
}
~~~

Everything is on GitHub [bio-sparql-otf](https://github.com/helios/bio-sparql-otf)
* API
* CLI 
~~~
jruby ruby-otf-vcf.rb Homo_sapiens.vcf.gz query.sparql query_parameters.sparql config.yml
~~~

* WebService (Sinatra)
~~~
jruby endpoint.rb example.vcf.gz query_parameters.sparql config.yml
~~~

### WebService deployment 

![](http://i.imgur.com/ZINMuXi.png)

We have created also a Docker image to develop, test and deploy the web app easily. If you clone the GitHub repository all the docker files are inside the "docker" folder. 

If you want only the Docker stuff, just fetch the content of the link below, which contains the Dockerfile and all the other required files to run an example.

* [VCF-otf Docker](https://github.com/fstrozzi/dockerfiles/tree/master/VCFotf)

### Query interface 1: Web App

If you point your browser to http://your.app.address:8080/query you will connect to the web based interface with a nice form to accept incoming queries. The query results will be represented as a table with triples. 

![](https://dl.dropboxusercontent.com/u/16636340/Screen%20Shot%202014-11-14%20at%202.35.47%20PM.png)

### Query interface 2: SPARQL Endpoint

The OTF converter is also a proper endpoint responding to few specific SPARQL queries. The endpoint is reachable at http://your.app.address:8080/sparql . 

Here is an example done using [d3sparql](https://github.com/ktym/d3sparql) to plot quality values for each variation in the returned query.

![](http://i.imgur.com/oW97mXy.png)

_Note: VCF must be compressed by bgzip and a proper tabix index must be present in the same directory_

## Approach 2. Modified SPARLQ-BED to create SPARQL-VCF. 

Reads through tabix VCF file and filters results based on query to generate RDF triples on the fly.  Current implementation is still too slow. 

## Approach 3. Created second implementation using Jena property functions

Use [Jena property functions](https://jena.apache.org/documentation/query/writing_propfuncs.html) to query VCF file. Fast query but requires “special predicate”. Potential need for a hybrid approach 

The code for these two approaches is available here [https://github.com/simonjupp/sparql-vcf](SPARQL-vcf)

~~~

SELECT * WHERE {
    ?feature otf:vcf-chromo-query "Y,2600000,2700000" . # fast query to retrieve features from file
    ?feature faldo:location ?location . # in hybrid approach these triples comes form regular triples store
}


~~~

# Further work
* Support complex SPARQL queries
* Scalability (we want to serve many files concurrently)
* Support multiple strategies to query data (hybrid/smart indexing systems)