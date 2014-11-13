### RDF data model for Identifiers.org

Data model for Identifiers.org entity content
* ![Schema diagram](https://docs.google.com/drawings/d/1YPr7lZQHVr3rSRolevEXdn5f41ijvQ5XTZJI22wnW3I/edit)
* Example code
~~~
@prefix dc: <http://purl.org/dc/terms/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix idot: <http://identifiers.org/idot/> .
@prefix edam: <http://identifiers.org/edam/> .

<http://identifiers.org/go/GO:0005886>
   a <http://identifiers.org/go> ;
   sio:has_identifier [
      a edam:GO_concept_ID, <http://idtype.identifiers.org/go/> ;
      sio:has_value "GO:0005886"
  ] ;
   rdfs:seeAlso <http://info.identifiers.org/go/GO:0005886> .

<http://identifiers.org/go>
   idot:identifierPattern “^GO:\d{7}$”;
   dc:title “Gene Ontology”.
~~~

Data model for Identifiers.org registry's content
* [Schema diagram](https://docs.google.com/drawings/d/1g0AAHP_8Mm6aczbUmh6L3Jt7YLvk7YeHsdWp48ZcnpE/edit?usp=sharing)
* Example code

~~~
@prefix dc: <http://purl.org/dc/terms/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix vcard: <http://www.w3.org/2006/vcard/ns#> .
@prefix doap: <http://usefulinc.com/ns/doap#> .
@prefix idot: <http://identifiers.org/idot/> .
@prefix edam: <http://identifiers.org/edam/> .

<http://info.identifiers.org/go/GO:0005886>
   dc:subject <http://identifiers.org/go> ;
   dcterms:source <http://identifiers.org/miriam.collection/MIR:00000015> ;
   dcat:distribution [
   a dcat:Distribution ;   
   dcterms:format edam:html ;
   dcat:downloadURL <http://www.ebi.ac.uk/QuickGO/GTerm?id=GO:0005886> ;
   dcterms:title “QuickGO” ;
   doap:homepage <http://www.ebi.ac.uk/QuickGO/> ;
   vcard:Country “UK” ;
   vcard:Orgname “EBI” ;
   dcterms:source <http://identifiers.org/miriam.resource/MIR:00100012> ;
]
~~~