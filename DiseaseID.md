# Disease ID
## BackGround
* There are several kinds of ID are mapped to many nonclinical databases （e.g. SNOMED-CT, OMIM, Orphanet, MedDRA, MESH Term … ).
 * Each database has each angle and own features, so it’s difficult to gather one terminology.
 * Ideally, if one ID is mapped to single terminology, all of other related ID can be mapped. 
 * However, it’s difficult to all of data convert RDF and maintain, because of license, version, platform.
 * To improve these situations, complete ICD-10 RDFization and mapping UMLS CUI.

### ICD-10 
* ICD-10 - International Statistical Classification of Diseases and Related Health Problems.
  * Developed by WHO.
  * ICD-10 is widely used in clinical and medical statistics and it’s useful in a structured way.
  * It is made for cause of death, so some ID is not suitable for disorder (e.g. diarrhea and enteritis are same ID).
  * ICD-11 will be published 2015.
  * According to the prior information, ICD-11 will modify weak point of ICD-10 and herbal medicines will be added in it.
  * ICD-10 will be used for a while, because ICD-9 is still used for a while, after ICD-10 published.
  * Reference Links
    * BioPortal -  http://purl.bioontology.org/ontology/ICD10CM
    * ICD-10 online versions (2010.ver) —  http://apps.who.int/classifications/icd10/browse/2010/en
    * [ICD-10 download area](http://bit.ly/1GHFJ7N)
    * License — http://apps.who.int/classifications/apps/icd/ClassificationDownloadNR/license.htm

### UMLS CUI
* UMLS — Unified Medical Language System
  * Developed by National Library of Medicine
  * Editor in UMLS gathered several kinds of medical term and organized by editor in NLM.
    * CUI is used for Concepts.
    * LUI is used for standardized name and it also called term.
    * SUI is a mapped ID for each disorder strings.
    * AUI is called Atom and distinguish between disorder terminology.
  * Reference Links
    * UMLS Terminology Services — https://uts.nlm.nih.gov/home.html
    * Using SNOMED CT with the UMLS (PDF) — http://mor.nlm.nih.gov/pubs/pres/20111014-IHTSDO-tutorial.pdf

###Why ICD-10 to UMLS CUI?
* To integrate clinical and non-clinical data more smoothly.
  * e.g. Bio2RDF provides SIDER (Side Effect Resource) RDF and their ID is UMLS CUI.
    * SIDER has a chemical compound information, you can integrate disease and chemical compounds more smoothly.
![Image](https://docs.google.com/drawings/d/1bknuKxQmrg5uZae74-ZF34cxH6PbrnvSuvYGG4q3tmk/pub?w=960&h=720)
* To classify and see non-clinical data from broader concept.
  * ICD-10 has hierarchy, you can see the data from broader concept.
  * If you map ICD-10 ID once (e.g. stomach cancer, bowel cancer), you can ask following questions. 
  * e.g. How many data is related to Diseases of the digestive system?

## Progress
### 2014-11-10
  * BioPortal has developed ICD-10 RDF data (Many thanks to BioPortal!).
  * However some data seems old and some information seems missing.
  * Added missing information based on ICD-10 Version:2010.
  * Completed four digits ID such as B17.9.

![four_digits_venn_diagram](http://www.fastpic.jp/images.php?file=8349581308.png)

  * This is an example for WHO-derived data (a bit fake for license).
    * These 9029 data use ```dcterms:hasVersion  "2010" ``` to distinguish.

```
@prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .
@prefix skos:  <http://www.w3.org/2004/02/skos/core#> .
@prefix umls:  <http://bioportal.bioontology.org/ontologies/umls/> .
@prefix dcterms:   <http://purl.org/dc/terms/> .
@prefix owl:   <http://www.w3.org/2002/07/owl#> .

<http://purl.bioontology.org/ontology/ICD10/B**.*>
        a   owl:Class ; 
        dcterms:hasVersion  "2010" ;
        rdfs:subClassOf    <http://purl.bioontology.org/ontology/ICD10/B**> ;
        umls:cui    "C0**66**"  ; 
        umls:hasSTY        <http://purl.bioontology.org/ontology/STY/T***> ;
        umls:tui        "T047" ;
        skos:notation       "B**.*" ;
        skos:prefLabel       "...viral hepatitis..."@en .
```
 * 1084 BioPortal-derived data use ```rdfs:comment``` and added information like this.
   * If you know more good solutions, please let us know.
```
<http://purl.bioontology.org/ontology/ICD10/C*3.*> rdfs:comment "Deleted prior to Version:2010" .
``` 
### 2014-11-11
  * Confirm 4 digits data. -> OK!
  * To distinguish other classes, added classification information.
    * If you know more good solutions, please let us know.
```
prefix skos: <http://www.w3.org/2004/02/skos/core#>
prefix owl:  <http://www.w3.org/2002/07/owl#>
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
prefix xsd: <http://www.w3.org/2001/XMLSchema#>
prefix umls: <http://bioportal.bioontology.org/ontologies/umls/>
prefix bf: <http://bibframe.org/vocab/>

insert {?s bf:classification "four-character_subcategories".}
where
{ ?s skos:notation ?id.
         FILTER (STRLEN(?id) = 5)  }
```
  * Try 3 digits (e.g. A09).

### 2014-11-12
  * Confirm the four digits data again.
    * 1042 data have no rdfs:subClassOf, so added them.
```
prefix bf:    <http://bibframe.org/vocab/> 
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> 
prefix skos:  <http://www.w3.org/2004/02/skos/core#> 
prefix umls:  <http://bioportal.bioontology.org/ontologies/umls/> 
prefix dcterms:   <http://purl.org/dc/terms/> 
prefix owl:   <http://www.w3.org/2002/07/owl#> 

insert { ?s rdfs:subClassOf ?parenturi.}
where {
?s skos:notation  ?id.
OPTIONAL{?s rdfs:subClassOf ?parent.}
FILTER(!bound(?parent))

 BIND(substr(?id,0,4) as ?parentid)
 BIND (URI(CONCAT("http://purl.bioontology.org/ontology/ICD10/",?parentid)) as ?parenturi)
 FILTER (STRLEN(?id) = 5)

}
```

  * Check the three digits data.

![three digits diagram](http://www.fastpic.jp/images.php?file=3016626632.png)

  * Added these WHO only data and all of them are added dcterms:hasVersion  ”2010”.
  * Confirm the hierarchy gap.
    * There are 3 patterns in the ICD-10 hierarchy.
    * Confirm the patterns and correspondence ID.
    * IDs shown below are the example.

![hierarchy between ID](http://www.fastpic.jp/images.php?file=7276441772.png)

 * Added dcterms:hasVersion "2010" and bf:classification  "three-character_categories" to all three digits data.
```
prefix bf:    <http://bibframe.org/vocab/>
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
prefix skos:  <http://www.w3.org/2004/02/skos/core#>
prefix umls:  <http://bioportal.bioontology.org/ontologies/umls/>
prefix dcterms:   <http://purl.org/dc/terms/>
prefix owl:   <http://www.w3.org/2002/07/owl#>

insert {?s  dcterms:hasVersion  "2010";
bf:classification  "three-character_categories".}
where {
?s skos:notation  ?id.
FILTER (STRLEN(?id) = 3 )
}
```
### 2014-11-13
  * Move to seven digits (e.g. A00-B99)
  * Ignore the hierarchy first and check the difference between BioPortal.
  * Before that, cut the after the decimal point based on WHO data.
    * e.g. A00-A09.9 -> A00-A09
  * Just cut after the decimal point skos:notation ?id.
```
prefix bf:    <http://bibframe.org/vocab/>
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
prefix skos:  <http://www.w3.org/2004/02/skos/core#>
prefix umls:  <http://bioportal.bioontology.org/ontologies/umls/>
prefix dcterms:   <http://purl.org/dc/terms/>
prefix owl:   <http://www.w3.org/2002/07/owl#>

delete {?s skos:notation ?id.}
insert {?s skos:notation ?whoid.}
where {
?s skos:notation  ?id.
FILTER (STRLEN(?id) = 9 )
BIND(substr(?id,0,8) as ?whoid)
}
```
   * Modify the subjects.
```
prefix bf:    <http://bibframe.org/vocab/>
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
prefix skos:  <http://www.w3.org/2004/02/skos/core#>
prefix umls:  <http://bioportal.bioontology.org/ontologies/umls/>
prefix dcterms:   <http://purl.org/dc/terms/>
prefix owl:   <http://www.w3.org/2002/07/owl#>

delete {?s ?p ?o.}
insert {?whouri ?p ?o.}
where {
?s skos:notation  ?id;
?p ?o.

BIND(substr(?id,0,8) as ?whoid)
BIND (URI(CONCAT("http://purl.bioontology.org/ontology/ICD10/",?whoid)) as ?whouri)
FILTER (STRLEN(?id) = 7 )

}
```
   * Modify the object of rdfs:subClassOf
```
prefix bf:    <http://bibframe.org/vocab/>
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
prefix skos:  <http://www.w3.org/2004/02/skos/core#>
prefix umls:  <http://bioportal.bioontology.org/ontologies/umls/>
prefix dcterms:   <http://purl.org/dc/terms/>
prefix owl:   <http://www.w3.org/2002/07/owl#>

delete{?s rdfs:subClassOf ?parent.}
insert {?s rdfs:subClassOf ?whoparent.}
where {
?s skos:notation  ?id;
rdfs:subClassOf ?parent.

BIND(substr(str(?parent),44,10) as ?parentid)
BIND(substr(str(?parent),44,7) as ?parentshortid)
BIND (URI(CONCAT("http://purl.bioontology.org/ontology/ICD10/",?parentshortid)) as ?whoparent)
#OPTIONAL{?s bf:classification ?class.}
FILTER (STRLEN(?parentid) = 9 )
}
```
 
  * 23 seven-digits are missing, 4 seven-digits were mistaken.
   * Complement and modify them.

### 2014-11-14
  * Check the missing rdfs:subClassOf.
    * Complemented the data.
![Schema Image](https://docs.google.com/drawings/d/1vJs907QouxSgx1FXwaeDbOdeUi0Ltais16BRrB0PWD0/pub?w=960&h=720)

### Future work
  * Integrate ICD-10 RDF and experimental Data.
  * Report BioPortal and share the results.
  
### References

 * [DiseaseID on SPARQLTHON.](http://wiki.lifesciencedb.jp/mw/DiseaseID) (Japanese)