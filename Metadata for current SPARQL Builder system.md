SPARQL Builder is an interactive system to support users to write a SPARQL query. 
To assist SPARQL query construction, we use a labeled and weighted multigraph 
whose nodes correspond to classes and edges correspond to predicates.
To construct such graph, we uses "SPARQL Builder Metadata" 
that is a metadata for SPARQL endpoint and its dataset.
The goal of this page is to describe required metadata and to describe SPARQL queries for them.

## SPARQL Builder metadata and their SPARQL queries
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

// For each property propURI,
// to get the domain of the property:
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT ?d
        FROM <graphURI>...
WHERE{
 <propURI> rdfs:domain ?d.
}

// For each property propURI,
// to get the range of the property:
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT ?r
        FROM <graphURI>...
WHERE{
　 <propURI> rdfs:range ?r.
}

// For each property propURI,
// to get class-class relationships using the property:
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT DISTINCT ?d ?r
        FROM <graphURI>...
WHERE{
        ?i <propURI> ?o.
        OPTIONAL{ ?i rdf:type ?d.}
        OPTIONAL{ ?o rdf:type ?r.}
}

// For each property propURI,
// to get class-datatype relationships using the property:
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT DISTINCT ?d (datatype(?o) AS ?ldt)
        FROM <graphURI>...
WHERE{
    ?i <propURI> ?o.
    OPTIONAL{ ?i rdf:type ?d.}
    FILTER(isLiteral(?o))
}

// For each three tuple of subject class1, object class2, proURI,
// to get the number of triples, the number of distict subject instances, the number of distict object instances:
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT (count(?i) AS ?numTriples) (count(DISTINCT ?i) AS ?numDomIns) (count(DISTINCT ?o) AS ?numRanIns)
        FROM <graphURI>...
WHERE{
　　SELECT DISTINCT ?i ?o WHERE{
        ?i <propURI> ?o.
        ?i rdf:type <class1>.
        ?o rdf:type <class2>.
    }
}

// For each three tuple of subject class, object datatype, proURI,
// to get the number of triples, the number of distict subject instances, the number of distinct literals:
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT (count(?i) AS ?numTriples) (count(DISTINCT ?i) AS ?numDomIns) (count(DISTINCT ?o) AS ?numRanIns)
        FROM <graphURI>...
WHERE{
　　SELECT DISTINCT ?i ?o WHERE{
        ?i <propURI> ?o.
        ?i rdf:type <class>.
        FILTER( datatype(?o) = <dataType>
    }
}

// For each propery propURI,
// to get the number of triples, the number of distict subject instances, the number of distict object instances:
SELECT (count(?i) AS ?numTriples) (count(DISTINCT ?i) AS ?numDomIns) (count(DISTINCT ?o) AS ?numRanIns)
        FROM <graphURI>...
WHERE{
   ?i <propURI> ?o.
}

// For each propery propURI,
// to get the number of triples whose subjects have classes, and the number of distinct subject instances
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT (count(DISTINCT ?i) AS ?numDomIns) (count(?i) AS ?numTriplesWithDom)
        FROM <graphURI>...
WHERE {
        SELECT DISTINCT ?i ?o
        WHERE{
                ?i <propURI> ?o.
                ?i rdf:type ?d.
        }
}

// For each propery propURI,
// to get the number of triples whose objects have classes, and the number of distinct object instances
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT (count(DISTINCT ?o) AS ?numRanIns) (count(?o) AS ?numTriplesWithRan)
        FROM <graphURI>...
WHERE {
        SELECT DISTINCT ?i ?o
        WHERE{
                ?i <propURI> ?o.
                ?o rdf:type ?r.
        }
}

// For each propery propURI,
// to get the number of triples whose objects are literals, and the number of distinct object literals
SELECT (count(DISTINCT ?o) AS ?numRanIns) (count(?o) AS ?numTriplesWithRan)
        FROM <graphURI>...
WHERE {
        SELECT DISTINCT ?i ?o
        WHERE{
                ?i <propURI> ?o.
                FILTER(isLiteral(?o))
        }
}

// For each propery propURI,
// to get the number of triples whose subjects have classes, and the number of distinct subject instances
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT (count(DISTINCT ?i) AS ?numDomIns) (count(?i) AS ?numTriplesWithDom)
        FROM <graphURI>...
WHERE {
        SELECT DISTINCT ?i ?o
        WHERE{
                ?i <propURI> ?o.
                ?i rdf:type ?d.
        }
}

// For each propery propURI,
// to get the number of triples whose objects have classes, and the number of distinct object instances
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT (count(DISTINCT ?o) AS ?numRanIns) (count(?o) AS ?numTriplesWithRan)
        FROM <graphURI>...
WHERE {
        SELECT DISTINCT ?i ?o
        WHERE{
                ?i <propURI> ?o.
                ?o rdf:type ?r.
        }
}

// For each propery propURI,
// to get the number of triples whose objects are literals, and the number of distinct object literals
SELECT (count(DISTINCT ?o) AS ?numRanIns) (count(?o) AS ?numTriplesWithRan)
        FROM <graphURI>...
WHERE {
        SELECT DISTINCT ?i ?o
        WHERE{
                ?i <propURI> ?o.
                FILTER(isLiteral(?o))
        }
}

// To get properties having domain and range, domains for the properties, ranges for the properties
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?p ?d ?r
        FROM <graphURI>...
WHERE{
        ?p rdfs:domain ?d.
        ?p rdfs:range ?r.
}

// To get classes apearing in the dataset:
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT DISTINCT ?c
        FROM <graphURI>...
WHERE{
        { ?c rdf:type rdfs:Class. }
        UNION
        { [] rdf:type ?c. }
        UNION
        { [] rdfs:domain ?c. }
        UNION
        { [] rdfs:range ?c. }
        UNION
        { ?c rdfs:subclassOf []. }
        UNION
        { [] rdfs:subclassOf ?c. }
}

// To get classes having instances
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT DISTINCT ?c
        FROM <graphURI>...
WHERE{
        [] rdf:type ?c.
}

// To get properties apearing in the dataset:
SELECT DISTINCT ?p
        FROM <graphURI>...
WHERE{
        ?s ?p ?o.
}

// To get datatypes apearing in	the dataset:
SELECT DISTINCT (datatype(?o) AS ?ldt)
        FROM <graphURI>...
WHERE{
        [] <propertyURI> ?o.
        FILTER(isLiteral(?o))
}
</pre>

## References

* [SPARQL Builder Metadata Specification](http://www.sparqlbuilder.org/doc/?page_id=20)