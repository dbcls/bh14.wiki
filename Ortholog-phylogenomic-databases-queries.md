
* Dataset
```
@prefix ex: <http://example.org/> .
@prefix orth: <http://purl.jp/bio/11/orth#> .

ex:node1 a orth:OrthologGroup ;
         orth:member ex:node2 ;
         orth:member ex:Z1 .
ex:node2 a orth:ParalogGroup ;
         orth:member ex:node3 ;
         orth:member ex:node4 .
ex:node3 a orth:OrthologGroup ;
         orth:member ex:X1 ;
         orth:member ex:Y1 .
ex:node4 a orth:OrthologGroup ;
         orth:member ex:X2 ;
         orth:member ex:Y2 .

ex:X1 a orth:Gene ;
      orth:organism ex:X .
ex:X2 a orth:Gene ;
      orth:organism ex:X .
ex:Y1 a orth:Gene ;
      orth:organism ex:Y .
ex:Y2 a orth:Gene ;
      orth:organism ex:Y .
ex:Z1 a orth:Gene ;
      orth:organism ex:Z .
```

* "Inference rule" written in SPARQL
```
PREFIX orth: <http://purl.jp/bio/11/orth#>
PREFIX ex: <http://example.org/>

CONSTRUCT {
    ?gene1 orth:ortholog ?gene2 .
}
WHERE {
    ?node a orth:OrthologGroup ;
          orth:member ?node1 ;
          orth:member ?node2 .
    ?node1 orth:member* ?gene1 .
    ?node2 orth:member* ?gene2 .
    ?gene1 a orth:Gene .
    ?gene2 a orth:Gene .
    FILTER (?node1 != ?node2)
}
```

* Inferred relations
```
@prefix orth: <http://purl.jp/bio/11/orth#> .
@prefix ex: <http://example.org/> .

ex:X1 orth:ortholog ex:Y1, ex:Z1 .
ex:X2 orth:ortholog ex:Y2, ex:Z1 .
ex:Y1 orth:ortholog ex:X1, ex:Z1 .
ex:Y2 orth:ortholog ex:X2, ex:Z1 .
ex:Z1 orth:ortholog ex:X1, ex:X2, ex:Y1, ex:Y2 .
```

### For OGO datasets ###

All pairs of paralogs (using OGO ontology)

```
PREFIX ogo: <http://miuras.inf.um.es/ontologies/swit/OGO.owl#>
PREFIX ogo2: <http://miuras.inf.um.es/ontologies/OGO.owl#>

SELECT ?gene1 ?gene2
WHERE { 
?cluster2 rdf:type ogo:ParalogousCluster.
?cluster2 ogo:hasHomologous ?cluster3.
?cluster2 ogo:hasHomologous ?cluster4.
?cluster3 ogo:hasHomologous* ?gene1.
?cluster4 ogo:hasHomologous* ?gene2.
?gene1 rdf:type ogo2:Gene.
?gene2 rdf:type ogo2:Gene.
FILTER( ?cluster3 != ?cluster4).
}
```
Results
* y2=> y1,x1
* x2 => y1, x1
* y1 =>y2, x2
* x1=>x2, y2
* z2 => w1,z1
* w2=>z1, w1
* z1 =>z2, w2
* w1=>z2, w2

All pairs of paralogs in OGO datasets (using orthology ontology)
```
SELECT ?gene1 ?gene2
WHERE { 
?cluster2 rdf:type/rdfs:subClassOf orthology:ParalogsCluster.
?cluster2 orthology:hasHomologous ?cluster3.
?cluster2 orthology:hasHomologous ?cluster4.
?cluster3 orthology:hasHomologous* ?gene1.
?cluster4 orthology:hasHomologous* ?gene2.
?gene1 rdf:type orthology:Gene.
?gene2 rdf:type orthology:Gene.
FILTER( ?cluster3 != ?cluster4).
}
```

All pairs of orthologs (using OGO ontology)
```
PREFIX ogo: <http://miuras.inf.um.es/ontologies/swit/OGO.owl#>
PREFIX ogo2: <http://miuras.inf.um.es/ontologies/OGO.owl#>

SELECT ?gene1 ?gene2
WHERE { 
?cluster2 rdf:type ogo2:Cluster.
?cluster2 ogo:hasHomologous ?cluster3.
?cluster2 ogo:hasHomologous ?cluster4.
?cluster3 ogo:hasHomologous* ?gene1.
?cluster4 ogo:hasHomologous* ?gene2.
?gene1 rdf:type ogo2:Gene.
?gene2 rdf:type ogo2:Gene.
FILTER( ?cluster3 != ?cluster4).
}
```
Results
* w1=> y1, x1, y2, x2, z1
* w2 =>x1, y1, y2, x2, z2
* x1 =>w1, z1, z2, w2, y1
* x2 =>w1, z1, z2, w2, y2
* y1=> w1, z1, z2, w2, y1
* y2 =>w1, z1, z2, w2, x2
* z1 =>y2, x1, x2, y1, w1
* z2 => x1, x2, y2, y1, w2
