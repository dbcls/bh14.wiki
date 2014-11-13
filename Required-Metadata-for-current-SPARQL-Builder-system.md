## Goal
SPARQL Builder is an interactive system to support users to write a SPARQL query. 
To assist SPARQL query construction, we use a labeled and weighted multigraph 
whose nodes correspond to classes and edges correspond to predicates.
To construct such graph, we uses "SPARQL Builder Metadata" 
that is a metadata for SPARQL endpoint and its dataset.
The goal of this page is to extract required metadata and to describe SPARQL queries for them.

## Required Metadata and SPARQL queries
<pre>
//To get graph URIs for the endpoint:
SELECT DISTINCT ?g
WHERE{
 GRAPH ?g{ ?s ?p ?o.}
}

// For each class clsURI,
// to get the label of the class from a graph:
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT ?label
    FROM <graphURI>...
WHERE{
    <clsURI> rdfs:label ?label.
}

// For a set of classes {class1, class2, ... ,} of a graph
// to get the labels of the classes:
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT ?c ?label
    FROM <graphURI>...
WHERE{
    ?c rdfs:label ?label.
    ?c IN (<classURI1>, <classURI2>,...)
}

// For each class clsURI,
// to get the number of instances in the class:
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT (count(DISTINCT ?i)  AS ?num)
        FROM <graphURI>...
WHERE{
  {?i rdf:type <clsURI>.}
  UNION
  { [] ?p ?i.
    ?p rdfs:range <clsURI>.
  }
  UNION
  { ?i ?p [].
    ?p rdfs:domain <clsURI>.
  }
}



</pre>

## References

* SPARQL Builder Metadata Specification
* SPARQL 1.1 Service Description
* VoID