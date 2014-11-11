We are trying to model text annotations using the OpenAnnotation model.
Thanks to Michel Dumontier and Jin-Dong Kim for help.

This work builds on work begun (and not finished!) at BioHackathon 2013. [https://github.com/dbcls/bh13/wiki/Annotation-data-model](https://github.com/dbcls/bh13/wiki/Annotation-data-model)

Original annotations we are trying to model, in JSON:

`{"id":"T13","span":{"begin":1304,"end":1309},"obj":"Protein"}`

`{"id":"E1","span":{"begin":1324,"end":1333},"obj":"Positive_regulation"}`

`{"id":"R10","pred":"themeOf","subj":"T13","obj":"E1"}`

Basic idea: use named graphs for the "content" of text annotations and associate to specific spans of text as defined by the OpenAnnotation model. 

~~~sparql
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix dctypes: <http://purl.org/dc/dcmitype/> .
@prefix prov: <http://www.w3.org/ns/prov#> .

@prefix oa: <http://www.w3.org/ns/oa#> .
@prefix sio: <http://semanticscience.org/resource/>

@prefix pubann: <http://pubannotation.org/ontology/pubannotation.owl#> .
@base <http://pubannotation.org/projects/NFkB-Gene/> .

# semantic resources
@prefix gene: <http://www.ncbi.nlm.nih.gov/gene/> .
@prefix go: <http://purl.org/obo/owl/GO#> .
@prefix genia: <http://bionlp.dbcls.jp/ontology/geniatask.owl#> .

<http://pubannotation.org> rdf:type prov:SoftwareAgent .

# Original annotations we are trying to model, in JSON:
# {"id":"T13","span":{"begin":1304,"end":1309},"obj":"Protein"}
# {"id":"E1","span":{"begin":1324,"end":1333},"obj":"Positive_regulation"}
# {"id":"R10","pred":"themeOf","subj":"T13","obj":"E1"}

# high-level structure of the Annotation 
# -- here we model the entire Annotation as the provenance of a NanoPublication
:provenance1 {
    #OA part
    <PubMed-1134658-Ann1> a oa:Annotation .
    <PubMed-1134658-Ann1> oa:serializedBy <http://pubannotation.org> .
    <PubMed-1134658-Ann1> oa:hasTarget <PubMed-1134658-0-SR1> .
    <PubMed-1134658-Ann1> oa:hasBody <PubMed-1134658-0-T13> .  
    <PubMed-1134658-Ann1> oa:motivatedBy oa:tagging .
    #Prov part
    <PubMed-1134658-Ann1> prov:generatedOn "20141111" .
    <PubMed-1134658-0-T13> prov:derivedFrom <PubMed-1134658-0-SR1> .  #or do we want this to point to the actual document URL and leave the span to the annotation?
}

# Integrate with Nano-publications
:np np:has-assertion <PubMed-1134658-0-T13>;
# np:has-publicationInfo ::pubinfo;
 np:has-provenance :provenance1
  .

# Other things we can say for NanoPubs
#:pubinfo {
# :np dc:publisher <orcid>;
#}

# The SemanticTag (Body) of the Annotation
# This is the preferred OA representation for semantic tags
# But we're not going to do this for now
#<PubMed-1134658-0-T13> a oa:SemanticTag;
#    foaf:page gene:43769 .

# Note that if we wanted to keep things super simple then we can just forget about SemanticTag and just directly point to the gene ID:
#<PubMed-1134658-Ann1> a oa:Annotation;
#    oa:serializedBy <http://pubannotation.org>;
#    oa:hasTarget <PubMed-1134658-0-SR1>;
#    oa:hasBody gene:43769;  
#    oa:motivatedBy oa:tagging .

# Instead let's stick everything into a NamedGraph, for consistency between both "simple" and "complex" annotations -- and NanoPublications!

<PubMed-1134658-0-T13> {
  <PubMed-1134658-0-SR1> sio:refers-to genia:Protein .
}

# A more complex annotation would look something like this (see a real one below)
#:assertion1 {
# :protein1 :interacts-with :protein 2.
#}

# Details on Target of the Annotation, the text source, including span

<PubMed-1134658-0-SR1> a oa:SpecificResource ;
    oa:hasSource <http://pubannotation.org/pmdocs/1134658.txt> ;  
#TODO: Actually need to deal with division: http://pubannotation.org/pmcdocs/PMC2869309/divs/9.txt
#Could do this using oa:hasScope
    oa:hasSelector <PubMed-1134658-0-S1304-1309> .

<PubMed-1134658-0-S1304-13099> a oa:TextPositionSelector ;
    oa:start 1304 ;
    oa:end 1309 .
#Note: TextPositionSelector assumes normalised text (i.e. HTML/XML tags removed, character entities converted, extra whitespace removed)

# represent relationship to source PMID: <http://www.ncbi.nlm.nih.gov/pubmed/1134658>

<http://pubannotation.org/pmcdocs/1134658.txt>
        foaf:primaryTopic _:1 ; # europepmc.org/articles/PMCID  # alt possibility
    rdfs:comment "something Jin-Dong produces" ;
    dcterms:MediaType 'text/plain;charset="ascii"' ; # or dcterms:FileFormat

<http://www.ncbi.nlm.nih.gov/pmc/1134658> foaf:primaryTopic _:1 .

# Annotation of a relationship involving the above entity -- again wrapped for use with NanoPubs


# First, the Trigger word
:provenance2 {
    #OA part
    <PubMed-1134658-Ann2> a oa:Annotation .
    <PubMed-1134658-Ann2> oa:serializedBy <http://pubannotation.org> .
    <PubMed-1134658-Ann2> oa:hasTarget <PubMed-1134658-0-SR2> . #The span points to the Trigger word in the BioNLP-ST case
    <PubMed-1134658-Ann2> oa:hasBody <PubMed-1134658-0-E1> .  
    <PubMed-1134658-Ann2> oa:motivatedBy oa:tagging .
    #Prov part
    <PubMed-1134658-Ann2> prov:generatedOn "20141111" .
    <PubMed-1134658-0-E1> prov:derivedFrom <PubMed-1134658-0-SR2> .  #or do we want this to point to the actual document URL and leave the span to the annotation?
}

# Integrate with Nano-publications
:np np:has-assertion <PubMed-1134658-0-E1>;
 np:has-provenance :provenance2
  .

# Trigger word span
# {"id":"E1","span":{"begin":1324,"end":1333},"obj":"Positive_regulation"}
# {"id":"R10","pred":"themeOf","subj":"T13","obj":"E1"}

<PubMed-1134658-0-SR2> a oa:SpecificResource ;
    oa:hasSource <http://pubannotation.org/pmdocs/1134658.txt> ;  
#TODO: Actually need to deal with division: http://pubannotation.org/pmcdocs/PMC2869309/divs/9.txt
#Could do this using oa:hasScope
    oa:hasSelector <PubMed-1134658-0-S1324-S1333> .

<PubMed-1134658-0-S1324-S1333> a oa:TextPositionSelector ;
    oa:start 1324 ;
    oa:end 1333 .
#Note: TextPositionSelector assumes normalised text (i.e. HTML/XML tags removed, character entities converted, extra whitespace removed)

<PubMed-1134658-0-E1> {
  <PubMed-1134658-0-SR2> sio:refers-to <R10> . # Should this be some other relation? denotes? sio:represents? introduces?
  <R10> a genia:Positive_regulation .
  <PubMed-1134658-0-T13> genia:themeOf <R10>  .
}

~~~