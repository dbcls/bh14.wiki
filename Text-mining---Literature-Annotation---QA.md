# ~~1'st day~~ plan -> Summary

## Task 1
To enable SPARQL search over multiple layers of annotation to PubMed or PMC articles.

## Actions
### 1. To convert and upload corpora on PubAnnotation
* CRAFT (Kevin) - Knowtator to PubAnnotation **DONE** ([Example](http://textae.pubannotation.org/editor.html?mode=edit&target=http://pubannotation.org/projects/craft/docs/sourcedb/PMC/sourceid/1087847/divs/1/annotations.json))
* GRO (JJ) - BioNLP-ST to PubAnnotation **DONE** ([Example](http://textae.pubannotation.org/editor.html?mode=editor&target=http://pubannotation.org/projects/bionlp-st-gro-2013-training/docs/sourcedb/PubMed/sourceid/10026142/annotations.json))
* Allie (Yasunori) **HALF-DONE** ([Example](http://textae.pubannotation.org/editor.html?mode=editor&target=http://pubannotation.org/projects/Allie/docs/sourcedb/PubMed/sourceid/16106432/annotations.json))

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
endpoint_url: "http://s2.semanticscience.org:13000/sparql"
dictionary_url: "http://pubdictionaries.org:80/dictionaries/id_mapping?dictionaries=%5B%22bio2rdf-lodqa%22%5D&output_format=simple&threshold=0.5&top_n=0"
ignore_predicates:
 - "http://rdfs.org/ns/void#inDataset"
 - "http://bio2rdf.org/omim_vocabulary:refers-to"
 - "http://bio2rdf.org/omim_vocabulary:article"
 - "http://bio2rdf.org/omim_vocabulary:mapping-method"
sortal_predicates:
 - "http://www.w3.org/1999/02/22-rdf-syntax-ns#type"
 - "http://www.w3.org/2000/01/rdf-schema#subClassOf"
parser_url: "http://bionlp.dbcls.jp/enju"
```
* BioGateWay (Erick) **HALF-DONE**
```
endpoint_url: "http://www.semantic-systems-biology.org/biogateway/endpoint"
dictionary_url: "http://pubdictionaries.org:80/dictionaries/id_mapping?dictionaries=%5B%22biogateway5%22%2C%22biogateway4%22%2C%22biogateway3%22%2C%22biogateway2%22%2C%22biogateway1%22%5D&output_format=simple&threshold=0.6&top_n=0"
ignore_predicates:
sortal_predicates:
 - "http://www.w3.org/1999/02/22-rdf-syntax-ns#type"
 - "http://www.w3.org/2000/01/rdf-schema#subClassOf"
parser_url: "http://bionlp.dbcls.jp/enju"
```