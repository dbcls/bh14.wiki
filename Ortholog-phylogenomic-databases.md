[Back to the Top page] (https://github.com/dbcls/bh14/wiki)

1. Alignment and integration of related ontologies

2. XML and RDF representation of ortholog datasets

3. SPARQL queries for analyzing phylogenetic trees

4. Improvement of SPARQL querying interface

5. Summary of the results 

6. Further work

## 1. Alignment and integration of related ontologies ##

1) Build the orthology ontology on top of existing ontologies.

2) Define global queries for getting orthologs and paralogs using the orthology ontology.

3) Test the queries on the aligned OGO and Ortho ontologies to the orthology ontology.

### Ontologies ###
* [OGO](http://miuras.inf.um.es/~ogo/)
 * [OGO.owl](http://sele.inf.um.es/swit/ortho/OGO.owl)
* [Ortholog Ontology (OrthO)](http://mbgd.genome.ad.jp/ontology/)
 * [orth.owl](http://mbgd.genome.ad.jp/owl/orth.owl)
* [Comparative Data Analysis Ontology (CDAO)](http://bioportal.bioontology.org/ontologies/CDAO)
 * CDAO provides classes for representing Trees, which have Nodes and Edges. CDAO provides classes for representing EvolutionaryChanges: speciation and gene duplication.
* [Relations Ontology](https://code.google.com/p/obo-relations/) ==> It includes the concepts from HOM as properties.
 * RO provides a standardized set of properties.
* [SIO](https://code.google.com/p/semanticscience/wiki/SIO)
 * SIO provides classes for representing genes, proteins, databases.
* [SO](http://bioportal.bioontology.org/ontologies/SO)
* [Homology Ontology](http://bioportal.bioontology.org/ontologies/HOM) ==> Not clear if the concepts do not refer only to pairwise relations.
* [National Cancer Institute Thesaurus (NCIT)](http://bioportal.bioontology.org/ontologies/NCIT)
* [COG Analysis Ontology](http://bioportal.bioontology.org/ontologies/CAO)

### Manual alignment ###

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

#### From OrthO to OGO ####
```
orth:OrthologGroup owl:equivalentClass ogo:Cluster .
orth:Gene owl:equivalentClass ogo:Gene .
orth:Protein owl:equivalentClass ogo:Protein .
orth:member owl:equivalentProperty ogo:hasHomologous .
orth:organism owl:equivalentProperty ogo:fromSpecies .
```

#### Other relations ####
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

### Automatic alignment ###
[Biomedical Ontologies Alignment Technique (BOAT)] (http://www.sciencedirect.com/science/article/pii/S1532046411001985)

234 among 402 BioPortal ontologies were downloaded, which are in owl formats.

Automatic alignment between OGO.owl and BioPortal ontologies
```
Defense mechanisms ['RH-MESH:Defense Mechanisms']
Cellular Process ['CBO:CellProcess', 'EFO:cellular process', 'GRO:cellular process', 'NCIT:Cellular Process', 'NEMO:cellular_process', 'NIFSUBCELL:Cell Process', 'NPO:cellular process', 'OBI:cellular process', 'SAO:Cell Process']
Lipid metabolism ['ADO:Lipid metabolism', 'ATOL:lipid metabolism', 'NCIT:Lipid Metabolism', 'RH-MESH:Lipid Metabolism']
Transcription ['GRO:transcription', 'HINO:Transcription', 'HIVO004:Transcription', 'INO:gene transcription', 'NCIT:Transcription', 'NPO:transcription', 'PHARE:transcript', 'RH-MESH:Transcription, Genetic', 'SIO:transcription', 'SO:transcript', 'SYN:transcript']
Information storage and processing ['CSEO:Storage', 'ICO:storage', 'NCIT:Storage', 'OBI:storage', 'SYN:Storage']
Cytoskeleton ['ADO:cytoskeleton', 'EFO:cytoskeleton', 'NCIT:Cytoskeleton', 'RB:cytoskeleton', 'RH-MESH:Cytoskeleton', 'SYN:Cytoskeleton']
Gene ['ADO:gene', 'BDO:Gene', 'BT:gene', 'CAO:gene', 'CSEO:gene', 'EFO:gene', 'GRO:gene', 'HIVO004:Gene', 'HRDO:gene', 'MHC:gene', 'NCIT:Gene', 'NEOMARK3:Gene', 'OGG:gene', 'ONSTR:gene', 'ORDO:gene', 'PHARE:gene', 'PMA:Genes', 'RB:gene', 'RH-MESH:Genes', 'SIO:gene', 'SO:gene', 'SYN:gene', 'TMO:gene']
Nuclear structure ['NCIT:Nuclear Structure', 'SYN:Nuclear Structure']
Metabolism ['ATOL:metabolism ', 'HINO:Metabolism', 'IFAR:Metabolic', 'NCIT:Metabolism', 'NPO:metabolic process', 'ONSTR:metabolic process', 'PHARE:metabolism', 'PMA:Metabolism', 'RH-MESH:Metabolism', 'SIO:metabolism', 'SSE:Metabolic']
Extracellular structures ['NCIT:Extracellular Structure', 'NIFSUBCELL:Extracellular Structure', 'SAO:Extracellular Structure', 'SYN:Extracellular Structure’]
```

Automatic alignment between orth.owl and BioPortal ontologies
```
orth:Resource ['CANCO:Resources', 'ECG:Resource', 'PTSDO:health resources']
orth:Transcript ['GRO:transcript', 'HIVO004:Transcription', 'NCIT:Transcript', 'NPO:transcription', 'PHARE:transcript', 'SIO:transcription', 'SO:transcript', 'SYN:transcript']
orth:Taxon ['BCO:Taxon', 'BIOMO:Taxon', 'NCIT:Taxon']
orth:Dataset ['BIRNLEX:Data set', 'CANCO:Dataset', 'CAO:data set', 'DDI:data set', 'EFO:data set', 'IAO:data set', 'NCIT:Data Set', 'NEMO:data_set', 'OBCS:data set', 'OBI:data set', 'OBIWS:data set', 'ONSTR:data set', 'RH-MESH:Dataset', 'SIO:data set']
orth:Group ['ERO:group', 'GPML:Group', 'NCIT:Group', 'NPO:group', 'suicideo:Group', 'SuicidO:group']
orth:Protein ['ADO:protein', 'BCO:protein', 'BDO:Protein', 'BIRNLEX:Protein', 'CANCO:Protein', 'CAO:protein', 'CSEO:Protein\n', 'EFO:protein', 'ERO:protein sequencing ', 'GFVO:Protein Sequence', 'GRO:protein', 'HIVO004:Protein', 'MHC:protein', 'NCIT:Protein', 'NPO:protein', 'OBI:protein', 'ONSTR:protein', 'PHARE:protein', 'RB:protein', 'RH-MESH:Proteins', 'SAO:Protein', 'SIO:protein', 'SYN:protein', 'TMO:protein']
orth:Gene ['ADO:gene', 'BDO:Gene', 'BT:gene', 'CAO:gene', 'CSEO:gene', 'EFO:gene', 'GRO:gene', 'HIVO004:Gene', 'HRDO:gene', 'MHC:gene', 'NCIT:Gene', 'NEOMARK3:Gene', 'OGG:gene', 'ONSTR:gene', 'ORDO:gene', 'PHARE:gene', 'PMA:Genes', 'RB:gene', 'RH-MESH:Genes', 'SIO:gene', 'SO:gene', 'SYN:gene', 'TMO:gene']
orth:Organism ['ATOL:organ\xc2\xb0\xc2\xb0\xc2\xb0', 'BCO:organization', 'BDO:Organ', 'BIRNLEX:Organism', 'BT:organ', 'CANCO:Organism', 'CAO:organism', 'CPRO:organism', 'CSEO:Organism', 'ECG:Organ', 'EFO:organism', 'ERO:organism', 'GRO:organism', 'HIVO004:OrganOfBody', 'ICO:organism', 'MEO:organ', 'MHC:organism', 'NCIT:Organism', 'NPO:organic', 'OBCS:organism', 'OBI:organism', 'OBIWS:organism', 'OBOE-SBC:Organism', 'OGG:organism', 'OMRSE:organism', 'ONSTR:Organ', 'OPL:organism', 'PHARE:organism', 'PROVO:Organization', 'RB:organ', 'RH-MESH:Organizations', 'ROLEO:organizer', 'SDO:organism', 'SIO:organism', 'SYN:organism', 'TMO:organism']
```

### Core entities of the orthology ontology ###
* [orthology.owl](http://miuras.inf.um.es/ontologies/swit/orthology.owl)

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

![](http://miuras.inf.um.es/ontologies/swit/swit.png)

![](http://miuras.inf.um.es/ontologies/swit/mapping.png)

The created RDF was directly imported to Virtuoso across the Internet.
* Several SPARQL queries were tested.

## 3. SPARQL queries for analyzing phylogenetic trees ##

![hoge](http://mbgd.genome.ad.jp/sparql/docs/gene_phylogeny5.png)

Q: Which genes are orthologs of X1?

A: Y1 and Z1. (X2 and Y2 are paralogous to X1.)

### Inference of pairwise relations from the phylogeny ###
Idea: find the last common ancestors (LCA) of gene pairs, and check if they represent speciation or duplication

Test environment: Virtuoso 7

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
?gene1 orthology:identifier* ?idgene1.
?gene2 orthology:identifier* ?idgene2.
?gene1 obo:RO_0002162 ?specie1.
?gene2 obo:RO_0002162 ?specie2.
FILTER(?cluster3 != ?cluster4 && ?specie1 != ?specie2).
}
GROUP BY ?gene1
ORDER BY asc(?gene1)

```
![](http://miuras.inf.um.es/ontologies/swit/query.png)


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
?gene1 orthology:identifier* ?idgene1.
?gene2 orthology:identifier* ?idgene2.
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
?gene1 orthology:identifier* ?idgene1.
?gene2 orthology:identifier* ?idgene2.
?gene1 obo:RO_0002162 ?specie1.
?gene2 obo:RO_0002162 ?specie2.
FILTER( ?cluster3 != ?cluster4 ).
}
}
}
```

[[Ortholog/phylogenomic databases queries]]

## 4. Improvement of SPARQL querying interface ##
* http://mbgd.nibb.ac.jp/sparql/
* http://mbgd.nibb.ac.jp/sparql/editable/

## 5. Summary of the results ##
* Alignment of Ortho and OGO, which were the ontologies used to represent RDF datasets so far
* Definition of the core concepts of the common orthology ontology
* Definition of the mappings from OrthoXML to the orthology ontology
* Test and evaluation of sample OrthoXML files and automatic creation of RDF datasets in Virtuoso
* Definition of SPARQL queries for inferring basic homology pairwise relations

## 6. Further work ##

* Complete and document the orthology ontology
* Systematic application of the transformation method to datasets to the OrthoXML-compliant databases and evaluation of the resulting datasets.
* Exploitation of the datasets through SPARQL federated queries VS central repository.
* Definition of the SPARQL queries for other orthology-related concepts that can be inferred from the semantic datasets.
* Improvement of the time perfomance of the SWIT transformation by enabling transformation profiles that define the types of axioms to be generated and the checkings to be done. 


## References ##
* [Quest for Orthologs] (http://questfororthologs.org)