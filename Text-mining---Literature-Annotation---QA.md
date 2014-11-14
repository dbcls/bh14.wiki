# ~~1'st day~~ plan -> Summary

## Task 1
To enable SPARQL search over multiple layers of annotation to PubMed or PMC articles.

## Actions
### 1. To convert and upload corpora on PubAnnotation
* CRAFT (Kevin) - Knowtator to PubAnnotation **DONE** ([link](http://pubannotation.org/projects/BioHackathon%202014/docs))
* GRO (JJ) - BioNLP-ST to PubAnnotation **DONE** ([link](http://pubannotation.org/projects/bionlp-st-gro-2013-development/docs))
* Allie (Yasunori) **HALF-DONE** ([link](http://pubannotation.org/projects/Allie/docs))

### 2. RDFization
* [[TextAnnotation]] (Jin-Dong) **DONE**
* [[OpenAnnotation]] (Karin) **HALF-DONE**

### 3. To prepare and test benchmark questions (Kevin) **DONE**
* https://github.com/dbcls/bh14/wiki/Sample-searches-for-PubAnnotation
![](http://compbio.ucdenver.edu/Hunter_lab/Cohen/screenshot8.png)

## Task 2

To visualize text annotation in JBrowser (Robert B.) **DONE**

## Task 3

To test adaptability of LODQA (an automatic SPARQL generation system from natural language queries) to SPARQL endpoints.

* Bio2RDF (Michel) **HALF-DONE**
```
parser_url: "http://bionlp.dbcls.jp/enju"
endpoint_url: "http://s2.semanticscience.org:13000/sparql"
ignore_predicates:
 - "http://rdfs.org/ns/void#inDataset"
 - "http://bio2rdf.org/omim_vocabulary:refers-to"
 - "http://bio2rdf.org/omim_vocabulary:article"
 - "http://bio2rdf.org/omim_vocabulary:mapping-method"
sortal_predicates:
 - "http://www.w3.org/1999/02/22-rdf-syntax-ns#type"
 - "http://www.w3.org/2000/01/rdf-schema#subClassOf"
dictionary_url: "http://pubdictionaries.org:80/dictionaries/id_mapping?dictionaries=%5B%22bio2rdf-lodqa%22%5D&output_format=simple&threshold=0.5&top_n=0"
query: "what genes are associated with parkinsonism?"
```
* BioGateWay (Erick) **HALF-DONE**
