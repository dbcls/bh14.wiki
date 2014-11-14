## 2014-11-10 initial ideas

* Js framework to query the EBI RDF platform (Francesco, Raoul)
* Utilization of TogoStanza (TogoGenome), TogoTable etc.
* Extend TogoTable sample queries (EBI-RDF)
* Develop TogoStanza ontology, M (Shuichi [interested])
* Documentation and visualization of RDF model
* Extraction of metadata (classes, predicates, etc) of RDF data and its applications (ex. visualization, SPARQL Builder , federated search, etc ) (Atsuko, Yasunori)
  * Metadata for SPARQL endpoint: SPARQLBuilder metadata specification http://www.sparqlbuilder.org/doc/?page_id=20
  * Stored metadata http://tm.dbcls.jp/tdp/
* graphical queries (SPARQLGraph)

## 2014-11-10 brain storming

* RDF app (Node.js)
 * TogoStanza, BioJS
 * TogoTable
* Visualization / documentation
 * RDF model / schema
  * LODESTAR http://www.ebi.ac.uk/fgpt/sw/lodestar/
  * D3SPARQL http://biohackathon.org/d3sparql/
* Metadata
 * extraction from SPARQL endpoint
 * SPARQL builder http://sparqlbuilder.org/

## 2014-11-10 tentative goals

* SPARQL endpoint -> Metadata
 * sparql_builder.js (client module)
   * beta-version(http://www.sparqlbuilder.org/dist/)
 * sparql_visualizer.js (client module)

* RDF minder (Bio [GapMinder](http://www.gapminder.org))
 * [EBI BioSample](https://github.com/dbcls/bh14/wiki/EBI-BioSamples-Visualisation-with-d3sparql.js)
 * SIB UniProt
  * SPARQL query
  * visualization
   * data selection
   * parameter setting (slider)

Picture of Easel Pad [sparql_builder.js, rdf minder](https://www.evernote.com/shard/s1/sh/12a38794-e6ef-4395-a6e2-3c5d253d1fbb/a9c6bd0c4b7d6d7e8e1a2e60e9e91b31)

## 2014-11-11 to 14 hack hack hack

* improvement of JS for SPARQL Builder (http://www.sparqlbuilder.org/dist/)
* BioJS + D3SPARQL + TogoStanza plan

Picture of Easel Pad [TogoStanza++](https://www.evernote.com/shard/s1/sh/5865087b-173e-4a28-84bd-8d4247aef3d7/483bbf2feb6cd7968a815388cef08824), [BioJS+TogoStanza](https://www.evernote.com/shard/s1/sh/dad7efa7-9cad-4dd9-b800-c78622b7e7a6/3c2cef46e27f28ae9c52993022127074)

Other TODOs
* BioMinder visualization
* YummyData visualization
* SPARQL endpoint metadata visualization/documentation
  * [Metadata](Metadata-for-current-SPARQL-Builder-system) with SPARQL queries for current SPARQL Builder system .

## 2014-11-14 wrap up

### Tools

ldconvert.gb (RDF format converter including RDF/XML, Turtle, N-Triples, JSON-LD, N-Quads, TriG, TriX)

* https://gist.github.com/ktym/00bf7b0e9280c4ec1962

JSON-LD supports Quads

* http://www.w3.org/TR/json-ld/#named-graphs

### Rewriting SPARQL in JSON

SPARQLjs can convert SPARQL query into JSON (using jison -- http://zaach.github.io/jison/docs/ which takes a context-free grammer as input and outputs a JavaScript file like Bison or Yacc)

* http://ruben.verborgh.org/blog/2014/08/22/writing-a-sparql-parser-in-javascript/
* https://github.com/RubenVerborgh/SPARQL.js

```sh
% git clone git@github.com:RubenVerborgh/SPARQL.js.git
```

or

% npm install sparqljs
```sh
npm http GET https://registry.npmjs.org/sparqljs
npm http 200 https://registry.npmjs.org/sparqljs
npm http GET https://registry.npmjs.org/sparqljs/-/sparqljs-1.0.4.tgz
npm http 200 https://registry.npmjs.org/sparqljs/-/sparqljs-1.0.4.tgz
sparqljs@1.0.4 node_modules/sparqljs
```
% cat query.rq
```
select *
where {
  ?s ?p ?o .
}
limit 10
```

% node_modules/sparqljs/bin/sparql-to-json query.rq 
```json
{
  "type": "query",
  "prefixes": {},
  "queryType": "SELECT",
  "variables": [
    "*"
  ],
  "where": [
    {
      "type": "bgp",
      "triples": [
        {
          "subject": "?s",
          "predicate": "?p",
          "object": "?o"
        }
      ]
    }
  ],
  "limit": 10
}
```

As a library,

```javascript
var fs = require('fs');
var sp = new require('sparqljs').Parser()
fs.readFile('./query.rq', 'utf8', function(err, text) {
    var query = sp.parse(text)
    console.log(require("util").inspect(query, {depth:null}))
});
```

% node parse.js
```javascript
{ type: 'query',
  prefixes: {},
  queryType: 'SELECT',
  variables: [ '*' ],
  where: 
   [ { type: 'bgp',
       triples: [ { subject: '?s', predicate: '?p', object: '?o' } ] } ],
  limit: 10 }
```

### SPARQL Builder + D3SPARQL

Reactome > Protein - Pathway

* http://biohackathon.org/d3sparql/d3sparql-sparql-builder.html

### OpenBioCloud

Drug Space

* http://openbiocloud.org/openbiocloud/dataspaces/1

### Other visualizations in BH14

* D3 + ToMMo (Thomson Reuters data)
* D3SPARQL + YummyData
* D3SPARQL + GeoMap
* D3 + FJQS Customaization
* [Example = GVDB variation Graph (Phenotype)](https://docs.google.com/presentation/d/1tDJoffuG9XTWYBHy1pvMxgGj6ZSRxYEt85fV48V5mhA/edit?usp=sharing)
 
