Develop an On The Fly RDF converter to expose files, RDBMS or noSQL databases as SPARQL endpoints.

This will be developed using JRuby, Jena and [Sesame API](http://rdf4j.org/).

Working Group:

* [Francesco Strozzi](https://github.com/fstrozzi) 
* [Raoul Bonnal](https://github.com/helios)
* [Simon Jupp] (https://github.com/simonjupp)

# Querying VCF files

We are exploring several approaches to query data in a VCF file using a SPARQL query. 

Approach 1. JRuby

Approach 2. Modified SPARLQ-BED to create SPARQL-VCF. Reads through tabix VCF file and filters results based on query to generate RDF triples on the fly.  Current implementation is still too slow. 

Approach 3. Created second implementation using [Jena property functions]( https://jena.apache.org/documentation/query/writing_propfuncs.html) to query VCF file. Fast query but requires “special predicate”. Potential need for a hybrid approach 

~~~

SELECT * WHERE {
    ?feature otf:vcf-chromo-query "Y,2600000,2700000" . # fast query to retrieve features from file
    ?feature faldo:location ?location . # in hybrid approach these triples comes form regular triples store
}


~~~
