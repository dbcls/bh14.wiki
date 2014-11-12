## Goal
SPARQL Builder is an interactive system to support users to write a SPARQL query. 
To assist SPARQL query construction, we use a labeled and weighted multigraph 
whose nodes correspond to classes and edges correspond to predicates.
To construct such graph, we uses "SPARQL Builder Metadata" 
that is a metadata for SPARQL endpoint and its dataset.
The goal of this page is to extract required vocabularies .

## Vocabularies for Required Metadata

* From SPARQL 1.1 Service Description (sd:)
  * predicates
    * sd:endpoint
  * classes
    * sd:Service
    * sd:Dataset
* From VoID (void:)
* From refs, rd.
* Original vocabulary (sbm:)
  * predicates
    * sbm:subjectClass
    * sbm:objectClass
    * sbm:objectDatatype
    * sbm:crawlStartTime
    * sbm:crawlStartTime
    * sbm:crawlEndTime
  * classes
    * sbm:ClassRelation
    * sbm:CrawlLog

## References

* SPARQL Builder Metadata Specification
* SPARQL 1.1 Service Description
* VoID