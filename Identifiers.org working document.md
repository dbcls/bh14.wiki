### RDF data model for Identifiers.org

Data model for Identifiers.org entity content
* [Schema diagram](https://docs.google.com/drawings/d/1YPr7lZQHVr3rSRolevEXdn5f41ijvQ5XTZJI22wnW3I/edit?usp=sharing)

``
@prefix sio: <http://semanticscience.org/resource/> .
@prefix idot: <http://identifiers.org/idot/> .
@prefix edam: <http://identifiers.org/edam/> .

<http://identifiers.org/go/GO:0005886>
   a <http://identifiers.org/go> ;
   sio:has_identifier [
    a edam:GO_concept_ID, <http://idtype.identifiers.org/go/> ;
    sio:has_value "GO:0005886"
  ] .

<http://identifiers.org/go>
   idot:identifierPattern “^GO:\d{7}$”;
   dc:title “Gene Ontology”.
``

Data model for Identifiers.org registry's content
* [Schema diagram](https://docs.google.com/drawings/d/1g0AAHP_8Mm6aczbUmh6L3Jt7YLvk7YeHsdWp48ZcnpE/edit?usp=sharing)