In addition to OpenAnnotation model, we are trying to add a compact layer of RDF representation with a focus on enabling searching over multiple annotation sets for annotation patterns. We tentatively call the layer TextAnnotation model.

~~~sparql
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix tao: <http://pubannotation.org/ontology/tao.owl#> .
@base <http://http://bionlp-corpora.sourceforge.net/craft/ontology/craft.owl#>
<PMC-48141-0-T1> rdf:type tao:Context_entity ;
        tao:denoted_by <http://pubannotation.org/docs/sourcedb/PMC/sourceid/48141/divs/0/spans/45-49> ;
        rdf:type organism_Instance_20409 .
<http://pubannotation.org/docs/sourcedb/PMC/sourceid/48141/divs/0/spans/45-49> rdf:type tao:Text_span ;
        tao:has_value "mice" ;
        tao:part_of <http://pubannotation.org/docs/sourcedb/PMC/sourceid/48141/divs/0> ;
        tao:begins_at 45 ;
        tao:ends_at 49 .
~~~