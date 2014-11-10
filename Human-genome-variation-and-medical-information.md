# Standardization of RDF of human genome/variation and related resouces
 * human genome/variation (cont. from RDF summit)<br>
  -> Current Ensembl schema<br>
* Current Ensembl schema: [http://tinyurl.com/mofwur4](http://tinyurl.com/mofwur4)
Captures relationships between genes, transcripts, proteins, genomic regions

  -> RDF version of Ensembl variation 
* Current Ensembl variation schema: [https://docs.google.com/drawings/d/1rNMPYPZlWlIhbdhE6GdNrU5-g2F2YpA_wLLsipAzSNs/edit](https://docs.google.com/drawings/d/1rNMPYPZlWlIhbdhE6GdNrU5-g2F2YpA_wLLsipAzSNs/edit)


 * human genome annotations/modifications 

# Efforts to integrate variant information
* [http://myvariant.info/](myvariant.info)
Combines all information from many sources, linked to genomic location
dbnsfp (84,586,164)
dbsnp (13,392,111)
clinvar (169,475)
mutdb (420,246)
gwassnps (15,030)
cosmic (1,024,759)
docm (1,119)
snpedia (5,905)
EMVClass (12,066)

# Clinical annotation of Variants

## Existing databases & tools
### Databases
* NCBI ClinVar 
* [omim.org](http://omim.org/) (just gene-disease)
* Leiden Open Variant Databases (LOVD) e.g. the Human Variome Project InSiGHT databases: [http://insight-group.org/variants/database/](http://insight-group.org/variants/database/)

### Tools
* AnnoVar variant annotation tool: [http://www.openbioinformatics.org/annovar/](http://www.openbioinformatics.org/annovar/)

## Representation of Clinically-relevant concepts

 * phenotype
   * phenotype - human phenotype ontology, mammalian phenotype ontology
    * disease - ICD-10, UMLS, Orphanet, OMIM, Disease Ontology, Mesh Term…
    * see [Monarch Initiative](http://monarchinitiative.org/)
 * exposure -- PhenX toolkit 
 * clinical test measurements (including MRI test) 
  * drug taking -- WHO ATC
  * lifestyle -- smoking, alcohol intake, food frequency, ...  
  * usecases
   * hypertension due to pregnancy(Considered disease specific data integration. Structuring knowledge about the disease is required firstly?)
  * Relation with clinical models/archetypes used in Electronic Healthcare Records * Relation with clinical models/archetypes used in Electronic Healthcare Records

# Transcription start site representation (Shin & Yusuke)