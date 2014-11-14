[Back to the Top page] (https://github.com/dbcls/bh14/wiki)

## Structure ##
1. Alignment and integration of existing ontologies

2. XML and RDF representation of ortholog datasets

3. SPARQL queries for analyzing phylogenetic trees

4. Improvement of SPARQL querying interface

5. Summary of the results 

6. Further work

## 1. Alignment and integration of existing ontologies ##

### Existing ontologies ###
* [OGO](http://miuras.inf.um.es/~ogo/)
 * [OGO.owl](http://sele.inf.um.es/swit/ortho/OGO.owl)
* [Ortholog Ontology (OrthO)](http://mbgd.genome.ad.jp/ontology/)
 * [orth.owl](http://mbgd.genome.ad.jp/owl/orth.owl)
* [Comparative Data Analysis Ontology (CDAO)](http://bioportal.bioontology.org/ontologies/CDAO)
* [SO](http://bioportal.bioontology.org/ontologies/SO)
* [SIO](https://code.google.com/p/semanticscience/wiki/SIO)
* [National Cancer Institute Thesaurus (NCIT)](http://bioportal.bioontology.org/ontologies/NCIT)
* [Homology Ontology](http://bioportal.bioontology.org/ontologies/HOM) ==> Not clear if the concepts do not refer only to pairwise relations.
* [Relations Ontology](https://code.google.com/p/obo-relations/) ==> It includes the concepts from HOM as properties.
* [COG Analysis Ontology](http://bioportal.bioontology.org/ontologies/CAO)

### Automatic alignment ###
[Biomedical Ontologies Alignment Technique (BOAT)] (http://www.sciencedirect.com/science/article/pii/S1532046411001985)

### Mappings ###

#### From OrthO to OGO ####
```
orth:OrthologGroup owl:equivalentClass ogo:Cluster .
orth:Gene owl:equivalentClass ogo:Gene .
orth:Protein owl:equivalentClass ogo:Protein .
orth:member owl:equivalentProperty ogo:hasHomologous .
orth:organism owl:equivalentProperty ogo:fromSpecies .
```

#### From OGO to orthology  ####
```
* ogo:HomologousCluster subClassOf orthology:HomologsCluster
* ogo:Cluster subClassOf orthology:OrthologsCluster 
* ogo:ParalogousCluster subClassOf orthology:ParalogsCluster 
* ogo:fromSpecies subPropertyOf ro:RO_0002162 ** in taxon
* ogo:hasHomologous replaced by orthology:hasHomologous
* ogo:Gene replaced by orthology:Gene
```

#### From OrthO to orthology  ####
```
* orth:HomologGroup equivalentClass orthology:HomologsCluster
* orth:OrthologGroup equivalentClass orthology:OrthologsCluster 
* orth:ParalogGroup equivalentClass orthology:ParalogsCluster 
* orth:taxon subClassOf ro:RO_0002162 ** in taxon
* orth:Gene equivalentClass orthology:Gene
```

#### Others ####
```
orth:homolog owl:equivalentProperty obo:so_homologous_to . # "homologous_to"
orth:ortholog owl:equivalentProperty obo:so_orthologous_to . # "orthologous_to"
orth:paralog owl:equivalentProperty obo:so_paralogous_to . # "paralogous_to"
orth:homolog owl:equivalentProperty sio:SIO_010302 . # "is homologous to"
orth:ortholog owl:equivalentProperty sio:SIO_000558 . # "is orthologous to"
orth:paralog owl:equivalentProperty sio:SIO_000630 . # "is paralogous to"
orth:homolog owl:equivalentProperty obo:CDAO_0000181 . # "homologous_to"

obo:CDAO_0000077 # owl:Class "geneDuplication"
obo:CDAO_0000121 # owl:Class "speciation"
obo:CDAO_0000181 # owl:ObjectProperty "homologous to", defined in terms of difference in characters, not evolutionary
obo:SO_0000857 # owl:Class "homologous"
obo:SO_0000858 # owl:Class "orthologous"
obo:SO_0000859 # owl:Class "paralogous"
obo:SO_0000853 # owl:Class "homologous_region"
obo:SO_0000854 # owl:Class "paralogous_region"
obo:SO_0000855 # owl:Class "orthologous_region"
ncit:C48811 # owl:Class "Orthologous"
ncit:C28709 # owl:Class "Homologous Gene"
ncit:C28708 # owl:Class "Orthologous Gene"
ro:RO_HOM0000001 # owl:ObjectProperty "in homology relation with"
ro:RO_HOM0000017 # owl:ObjectProperty "in orthology relation with"
ro:RO_HOM0000011 # owl:ObjectProperty "in paralogy relation with"
ro:RO_HOM0000020 # owl:ObjectProperty "in 1 to 1 orthology relation with" pairwise relation
ro:RO_HOM0000036 # owl:ObjectProperty "in many to many homology relation with" pairwise relation, historical homology that involves two members of a larger set of homologs.
ro:RO_HOM0000048 # owl:ObjectProperty "in many to many orthology relation with" pairwise relation, Orthology that involves two genes that experienced duplications more recent than the species split that created them..
```
### Workplan ###
1. Build the orthology ontology on top of existing ontologies.
2. Define global queries for getting orthologs and paralogs using the orthology ontology
3. Test the queries on the aligned OGO and Ortho ontologies to the orthology ontology

CDAO provides classes for representing Trees, which have Nodes and Edges.
CDAO provides classes for representing EvolutionaryChanges: speciation and gene duplication.
RO provides a standardized set of properties.
SIO provides classes for representing genes, proteins, databases.

Core classes of the orthology ontology [(OWL file)](http://miuras.inf.um.es/ontologies/swit/orthology.owl)

```
orthology:HierarchicalClusteringTree subClassOf cdao:RootedTree
orthology:HierarchicalGeneTree subClassOf (orthology:HierarchicalClusteringTree and has only orthology:GeneTreeNode)
orthology:OrthologyGene equivalentTo sio:SIO_10100 ** dna_gene
orthology:hasHomologous subPropertyOf ro:BFO_0000051 ** has part 
orthology:isHomolog subProperty of ro:BFO_0000050 ** part of
orthology:OrthologyGene subClass of cdao:CDAO_0000138
orthology:GeneTreeNode subClassOf orthology:hasHomologous only orthology:GeneTreeNode
orthology:HomologsCluster subClassOf (orthology:GeneTreeNode and has only cdao:cladogeneticChanges)
orthology:ParalogsCluster subClassOf (orthology:HomologsCluster and has only cdao:geneDuplication)
orthology:OrthologsCluster subClassOf (orthology:HomologsCluster and has only cdao:speciation)
sio:SIO_10135 subClassOf ro:RO_0002162 only taxonomy:NCBI_1 ** in taxon
```

## 2. XML and RDF representation of ortholog datasets ##

* [List of ortholog databases] (https://docs.google.com/spreadsheets/d/1QNBD67P-CUbmz_NNOkikNYsuV2bL9zzauToFDZeLib4/edit#gid=0)

### From OrthoXML to RDF ###

OrthoXML
* [OrthoXML] (http://orthoxml.org/xml/Main.html)
* [documentation] (http://orthoxml.org/0.3/orthoxml_doc_v0.3.html)

Semantic Web Integration Tool (SWIT)
* http://sele.inf.um.es/swit/
* [SWIT Mapping file OrthoXML to Orthology Ontology](http://miuras.inf.um.es/ontologies/swit/mappingsOrthoXMLOrthologyOntology.xml)
* [XML Sample file from OMA](http://miuras.inf.um.es/ontologies/swit/subset.oma.orthoxml)
* [OWL file generated by SWIT from the OMA XML sample file](http://miuras.inf.um.es/ontologies/swit/transformed-oma.owl)
```
<map>
        <type>Arch2Class</type>
        <class><id>http://miuras.inf.um.es/ontologies/orthology.owl#OrthologyGene</id></class>
        <arch>
                <nodepath>/:orthoXML/:species/:database/:genes/:gene/@id</nodepath>
        </arch>
</map>
```

Now the RDF is stored in Virtuoso
* -> test the SPARQL queries

## 3. SPARQL queries for analyzing phylogenetic trees ##

![hoge](http://mbgd.genome.ad.jp/sparql/docs/gene_phylogeny5.png)

Q: Which genes are orthologs of X1?

A: Y1 and Z1. (X2 and Y2 are paralogous to X1.)

### Inference of pairwise relations from the phylogeny ###
Idea: find the last common ancestors (LCA) of gene pairs, and check if they represent speciation or duplication

Test environment: Virtuoso 7.1.0

[queries] (https://github.com/dbcls/bh14/wiki/Ortholog-phylogenomic-databases/Queries)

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

### Using the common ontology ###
All pairs of orthologs  (using orthology ontology)
```
PREFIX rdf:<http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX obo:<http://purl.obolibrary.org/obo/>
PREFIX orthology:<http://miuras.inf.um.es/ontologies/orthology.owl#>

SELECT ?idgene1 ?idgene2 
WHERE{
?cluster2 rdf:type/rdfs:subClassOf* orthology:OrthologsCluster.
?cluster2 orthology:hasHomologous ?cluster3.
?cluster2 orthology:hasHomologous ?cluster4.
?cluster3 orthology:hasHomologous* ?gene1.
?cluster4 orthology:hasHomologous* ?gene2.
?gene1 rdf:type orthology:OrthologyGene.
?gene2 rdf:type orthology:OrthologyGene.
?gene1 orthology:identifier ?idgene1.
?gene2 orthology:identifier ?idgene2.
?gene1 obo:RO_0002162 ?specie1.
?gene2 obo:RO_0002162 ?specie2.
FILTER(?cluster3 != ?cluster4 && ?specie1 != ?specie2).
}
GROUP BY ?gene1
ORDER BY asc(?gene1)

```

Within species paralogs (using orthology ontology)
```
SELECT ?idgene1 ?specie1 ?idgene2 ?specie2 
{
{
SELECT ?idgene1 ?specie1 ?idgene2 ?specie2 
WHERE{
?cluster2 rdf:type/rdfs:subClassOf* orthology:OrthologsCluster.
?cluster2 orthology:hasHomologous ?cluster3.
?cluster2 orthology:hasHomologous ?cluster4.
?cluster3 orthology:hasHomologous* ?gene1.
?cluster4 orthology:hasHomologous* ?gene2.
?gene1 rdf:type orthology:OrthologyGene.
?gene2 rdf:type orthology:OrthologyGene.
?gene1 orthology:identifier ?idgene1.
?gene2 orthology:identifier ?idgene2.
?gene1 obo:RO_0002162 ?specie1.
?gene2 obo:RO_0002162 ?specie2.

FILTER( ?cluster3 != ?cluster4 && ?specie1 = ?specie2).
}
}

UNION
{
SELECT ?idgene1 ?specie1 ?idgene2 ?specie2 
WHERE{
?cluster2 rdf:type/rdfs:subClassOf* orthology:ParalogsCluster.
?cluster2 orthology:hasHomologous ?cluster3.
?cluster2 orthology:hasHomologous ?cluster4.
?cluster3 orthology:hasHomologous* ?gene1.
?cluster4 orthology:hasHomologous* ?gene2.
?gene1 rdf:type orthology:OrthologyGene.
?gene2 rdf:type orthology:OrthologyGene.
?gene1 orthology:identifier ?idgene1.
?gene2 orthology:identifier ?idgene2.
?gene1 obo:RO_0002162 ?specie1.
?gene2 obo:RO_0002162 ?specie2.
FILTER( ?cluster3 != ?cluster4 ).
}
}
}
```

## 4. Improvement of SPARQL querying interface ##
* http://mbgd.nibb.ac.jp/sparql/
* http://mbgd.nibb.ac.jp/sparql/editable/

## 5. Summary of the results ##
* Alignment Ortho and OGO, which were the ontologies used to represent RDF datasets so far
* Definition of the core concepts of the common orthology ontology
* Definition of the mappings from OrthoXML to the orthology ontology
* Test and evaluation of sample OrthoXML files and automatic creation of RDF datasets in Virtuoso
* Definition of SPARQL queries for inferring basic homology pairwise relations

## 6. Further work ##

* Complete and document the orthology ontology
* Systematic application of the transformation method to datasets to the OrthoXML-compliant databases and evaluation of the resulting datasets.
* Improvement of the time perfomance of the SWIT transformation by enabling transformation profiles that define the types of axioms to be generated and the checkings to be done. 
* Definition of the SPARQL queries for other orthology-related concepts that can be inferred from the semantic datasets.

## References ##
* [Quest for Orthologs] (http://questfororthologs.org)