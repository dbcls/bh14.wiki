[Back to the Top page] (https://github.com/dbcls/bh14/wiki)

## Links ##
* [Quest for Orthologs] (http://questfororthologs.org)
* [OrthoXML] (http://orthoxml.org/xml/Main.html)

## Review and alignment of existing ontologies ##

* [OGO](http://miuras.inf.um.es/~ogo/)
 * [OGO.owl](http://sele.inf.um.es/swit/ortho/OGO.owl)
* [Ortholog Ontology (OrthO)](http://mbgd.genome.ad.jp/ontology/)
 * [orth.owl] (http://mbgd.genome.ad.jp/owl/orth.owl)
* [Comparative Data Analysis Ontology (CDAO)](http://bioportal.bioontology.org/ontologies/CDAO)
* [Homology Ontology](http://bioportal.bioontology.org/ontologies/HOM)
* [SO](http://bioportal.bioontology.org/ontologies/SO)
* [SIO](https://code.google.com/p/semanticscience/wiki/SIO)
* [National Cancer Institute Thesaurus (NCIT)](http://bioportal.bioontology.org/ontologies/NCIT)

### Mappings ###
```
orth:OrthologGroup owl:equivalentClass ogo:Cluster .
orth:Gene owl:equivalentClass ogo:Gene .
orth:Protein owl:equivalentClass ogo:Protein .

orth:member owl:equivalentProperty ogo:hasHomologous .
orth:organism owl:equivalentProperty ogo:fromSpecies .

orth:homolog owl:equivalentProperty obo:so_homologous_to . # "homologous_to"
orth:ortholog owl:equivalentProperty obo:so_orthologous_to . # "orthologous_to"
orth:paralog owl:equivalentProperty obo:so_paralogous_to . # "paralogous_to"
orth:homolog owl:equivalentProperty sio:SIO_010302 . # "is homologous to"
orth:ortholog owl:equivalentProperty sio:SIO_000558 . # "is orthologous to"
orth:paralog owl:equivalentProperty sio:SIO_000630 . # "is paralogous to"
orth:homolog owl:equivalentProperty obo:CDAO_0000181 . # "homologous_to"
```
* related concepts
```
obo:CDAO_0000077 # "geneDuplication"
obo:CDAO_0000121 # "speciation"
obo:SO_0000857 # "homologous"
obo:SO_0000858 # "orthologous"
obo:SO_0000859 # "paralogous"
```

## RDF representation of ortholog datasets ##

* [List of ortholog databases] (https://docs.google.com/spreadsheets/d/1QNBD67P-CUbmz_NNOkikNYsuV2bL9zzauToFDZeLib4/edit#gid=0)

### From OrthoXML to RDF ###

## SPARQL and phylogenetic tree ##
* Pairwise evolutionary relations from phylogenetic trees