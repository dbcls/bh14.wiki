# Human genome/variation (cont. from RDF summit)<br>
 * Human genome
  * Current Ensembl schema: [http://tinyurl.com/mofwur4](http://tinyurl.com/mofwur4)<br>
captures relationships between genes, transcripts, proteins, genomic regions
 * Human variation
  * Current Ensembl variation schema: [https://docs.google.com/drawings/d/1rNMPYPZlWlIhbdhE6GdNrU5-g2F2YpA_wLLsipAzSNs/edit](https://docs.google.com/drawings/d/1rNMPYPZlWlIhbdhE6GdNrU5-g2F2YpA_wLLsipAzSNs/edit)
  * SPARQL endpoint running on Amazon EC2 server 
  * Example ttl file for all variants on BRCA2 gene here http://www.ebi.ac.uk/~jupp/downloads/human_77_variation.ttl.gz
  * [Wrap up session slides](https://www.dropbox.com/s/8hd6v3bazuu8i17/wrap_up.pptx?dl=0)

Example queries
~~~

Ex 1. Get all variants for a given transcript

PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX ensemblvar: <http://rdf.ebi.ac.uk/terms/ensemblvariation/>

SELECT ?variant ?type_label ?allele ?type WHERE {
?gene_variant obo:so_overlaps ?transcript .
?allele ensemblvar:has_variant_effect ?gene_variant . 
?variant ?hasallele ?allele .
?variant a ?type .
?type rdfs:label ?type_label .
}

Ex 2. Get all variants for range on chromosome 13:32300000-32400000

PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX faldo: <http://biohackathon.org/resource/faldo#>

SELECT ?variant ?chromosome ?begin ?end WHERE {
 ?variant faldo:location ?location .
 ?location faldo:reference ?ref . 
 ?ref rdfs:label ?chromosome . 
 ?location faldo:begin [  faldo:position ?begin ] . 
 ?location faldo:end [  faldo:position ?end ] .
 FILTER (?begin >= 32300000) .
 FILTER (?end <= 32400000) .
 VALUES ?ref {<http://rdf.ebi.ac.uk/resource/ensembl/77/chromosome:GRCh38:13>}
}

3. Federated query from ensembl (http://wwwdev.ebi.ac.uk/rdf/services/ensembl/sparql), get variants for a given gene (ENSG00000139618)

PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX ensembl: <http://rdf.ebi.ac.uk/resource/ensembl/>
PREFIX ensembltranscript: <http://rdf.ebi.ac.uk/resource/ensembl.transcript/>
PREFIX ensemblvar: <http://rdf.ebi.ac.uk/terms/ensemblvariation/>
PREFIX ensemblterms: <http://rdf.ebi.ac.uk/terms/ensembl/>

SELECT DISTINCT ?transcript ?id ?variant_label ?allele_label ?consequence ?type_label ?clinsig ?pheno WHERE {

 # query human data only
 GRAPH <http://rdf.ebi.ac.uk/dataset/ensembl/76/9606> {
   ?transcript obo:SO_transcribed_from ensembl:ENSG00000139618 ;
               dcterms:identifier ?id .
 }
 SERVICE <http://local:8890/sparql> {
	?gene_variant obo:so_overlaps ?transcript .
    ?gene_variant a ?consequence .
    ?variant ensemblvar:has_clinical_significance ?clinsig . 
	?allele ensemblvar:has_variant_effect ?gene_variant . 
	?variant ?hasallele ?allele .
    ?allele rdfs:label ?allele_label .
    ?variant rdfs:label ?variant_label .
	?variant a obo:SO_0001483 .
	?consequence rdfs:label ?type_label .
    ?variant ensemblvar:has_source "dbSNP" .
    ?variant ensemblvar:has_phenotype_annotation ?pheno .
   }
}

~~~

# Human genome annotations/modifications 
 * Ensembl HGVS Sparql endpoint<br>
GENE:HGVSvariant
```
> http://192.168.0.173:3001/vep/human/hgvs/BRCA2:c.8332-1603delT?content-type=application/json
[{"assembly_name":"GRCh38","end":32368799,"seq_region_name":"13","strand":1,"transcript_consequences":[{"hgnc_id":17318,"strand":1,"gene_symbol":"RXFP2","transcript_id":"ENST00000380314","gene_id":"ENSG00000133105","biotype":"protein_coding","gene_symbol_source":"HGNC","consequence_terms":["intron_variant","feature_truncation"]},{"hgnc_id":17318,"strand":1,"gene_symbol":"RXFP2","transcript_id":"ENST00000298386","gene_id":"ENSG00000133105","biotype":"protein_coding","gene_symbol_source":"HGNC","consequence_terms":["intron_variant","feature_truncation"]}],"id":null,"most_severe_consequence":"intron_variant","allele_string":"T/-","start":32368799}]
```

# Efforts to integrate variant information
* [http://myvariant.info/](http://myvariant.info)<br>
Combines all information from many sources, linked to genomic location<br>
dbNSFP (84,586,164), dbSNP (13,392,111), ClinVar (169,475), MutDB (420,246), GWASsnps (15,030), COSMIC (1,024,759), docm (1,119), SNPedia (5,905), EMVClass (12,066)
* [H-InvDB](http://www.h-invitational.jp/) and converted to RDF
 * SPARQL end point: http://h-invitational.jp/sparql/hinv/ (dysfunctional)
 * https://kaigi.org/jsai/webprogram/2013/pdf/471.pdf
 * current [OWL file](http://www.cloud.teu.ac.jp/public/BTF/murakamikh/hinv/index.html) 
* [GEMINI](https://github.com/arq5x/gemini) -- a database framework that associates variant calls with many sources of variant annotations. The [variant table schema](http://gemini.readthedocs.org/en/latest/content/database_schema.html#the-variants-table) defines all of the associated annotations and [scripts automate the retrieval and preparation of these inputs](https://github.com/arq5x/gemini/tree/master/gemini/annotation_provenance).
* Ensembl variation data definition is [here](http://asia.ensembl.org/info/genome/variation/index.html).  
 * ["source" comes from several databases](http://asia.ensembl.org/info/genome/variation/sources_documentation.html).  
 * [KEGG medicus](http://www.kegg.jp/kegg/medicus.html) may be the one clinical annotation database.  

# Clinical annotation of variants

## Existing databases & tools
### Databases
* NCBI ClinVar -- 
   the relationships among human (genetic) variations and phenotypes (human health status), with supporting evidence.
  * [TOP] http://www.ncbi.nlm.nih.gov/clinvar/
  * [HELP] http://www.ncbi.nlm.nih.gov/clinvar/docs/help/
* [OMIM](http://omim.org/) (just gene-disease)
* Leiden Open Variant Databases (LOVD)
  * Human Variome Project InSiGHT databases: [http://insight-group.org/variants/database/](http://insight-group.org/variants/database/)
* HGMD (commercial, but widely used) -- plan of RDFization in Tohoku Medical Megabank
* Thomson Reuters Gene Variant Database (GVDB) (commercial)

### Tools
* AnnoVar variant annotation tool: [http://www.openbioinformatics.org/annovar/](http://www.openbioinformatics.org/annovar/)

## RDFization of existing databases
* NCBI ClinVar 
* Thomson Reuters GVDB (commercial) -- completion of RDFization in Tohoku Medical Megabank but revision is required. (Shigemoto-san, Takano-san, Soichi)
 * sharing current Ensembl variation schema: [https://docs.google.com/drawings/d/1rNMPYPZlWlIhbdhE6GdNrU5-g2F2YpA_wLLsipAzSNs/edit](https://docs.google.com/drawings/d/1rNMPYPZlWlIhbdhE6GdNrU5-g2F2YpA_wLLsipAzSNs/edit) -- variant-disease model is now missing.
 * [GVDB variation schema](https://docs.google.com/drawings/d/1dPQPktjwHrgJ9szVvVVL4hssNLeIphESrduCYhgmroc/edit?usp=sharing)
 * [GVDB variation Graph (Phenotype)](https://docs.google.com/presentation/d/1tDJoffuG9XTWYBHy1pvMxgGj6ZSRxYEt85fV48V5mhA/edit?usp=sharing)
 * RDFization of Thomson Reuters GVDB
 * Usecase of RDF of Thomson Reuters GVDB
   * find shared variations among disease?<br>
     8 shared variations were found by using part of Thomson Reuters GVDB RDF and SPARQL.
    * find related variations from specific disease?<br>
     53 variations which is related to specific disease were found.

## Representation of clinically-relevant concepts

 * Phenotype
  * Phenotype -- human phenotype ontology, mammalian phenotype ontology<br>
     planning Japanese version of human phenotype ontology (Soichi with Peter).
  * [Disease](https://github.com/dbcls/bh14/wiki/DiseaseID) -- ICD-10, UMLS, Orphanet, OMIM, Disease Ontology, Mesh Term …<br>
  * see [Monarch Initiative](http://monarchinitiative.org/)
 * Exposure
   * PhenX toolkit 
 * Clinical test measurements (including MRI test) 
 * Drug taking -- WHO ATC
 * Lifestyle -- smoking, alcohol intake, food frequency, ...  
 * Usecases
   * Preeclampsia (Satoshi, Soichi) 
   <br>To structure knowledge about preeclampsia ,classifying relationships of factors associated with pre-eclampsia.
   <br>[Current RDF schema](https://docs.google.com/drawings/d/1OYeWxW6rMQE9tXRRDOw1x0PAMWfxsq8btM0q3rL6Jp8/edit?usp=sharing) and [attributes for predicates](https://docs.google.com/drawings/d/1QxfZX3FFpIuntnf7uSFgBXCKwLFrU2jnEuWs5hFtJ3U/edit?usp=sharing) for representing concepts about pre-eclampsia.
  * Relation with clinical models/archetypes used in Electronic Healthcare Records. Checking related existing models in [openEHR](http://www.openehr.org/ckm/) and [CIMI](http://www.clinicalelement.com/cimi-browser/).
  * For checking the infomation of hereditary disease via genetic diagnosis.(Onami) -> constructing disease search  

# Transcription start site representation (Riu & Shin & Yusuke)
 * Construction of RDF scheme for TSS information
 * DBTSS: DataBase of Transcription Start Sites (http://dbtss.hgc.jp)
   * DBTSS provides TSS information

   * One gene may have several TSSs.
   * A TSS shows tissue specificity.

   * Experimentally validated 5’-end clones
     * Oligo-capping method
     * CAP-trapper method

   * What we need for TSS information for construction of RDF scehme.
     * Corresponding gene (NM_000546) -->
     * Promoter ID (3)  -->
     * Taxonomy (9606)  -->
     * Version of the genome (hg19)  -->
     * Orientation(-)  -->
     * Position(7531531)  -->
     * Tissue, source, origin(HEK293)  -->
     * TSS version(1.0)  -->
     * Representative TSS(1)  -->

  * An idea of RDF scheme
    * prefix:dbtss <http://dbtss.hgc.jp/>

    * http://dbtss.hgc.jp/HEK293/hg19-chr3:7531531-:1::
        * _Blank
        *    Frequency		3
        *    Represent 		1
        * _Blank
        *    Frequency		5
        *    Represent		0

　* There is an entry,"TSS" in SO.
 
　* We decided the scheme for TSS information
  https://docs.google.com/drawings/d/1chkDEfMZSufK_cebLHkrnH0X9s1gXfi2y5u4w4ZTHVo/edit?usp=sharing

  * our results
    * sample data
       * https://drive.google.com/file/d/0B8kt8D1vgvi1MU5ycElJU2JIR1k/view?usp=sharing
    * ontology
       * https://drive.google.com/file/d/0B8kt8D1vgvi1UlNBQVpYSVJ1UzA/view?usp=sharing
    * RDF schema diagram
       * https://drive.google.com/file/d/0B8kt8D1vgvi1SXh1OHNmX2VSWWM/view?usp=sharing

# Brief Summary
* **Simon, Will, James** (EBI)
 * Development of Ensembl genome/variation RDF schema
 * RDFization of Ensembl genome/variation
 * Setup of SPARQL endpoint running on Amazon EC2 server
* Karin (Univ Melbourne)
 * Development of UCSC genome browser track of NLP-derived variant annotations
* Soichi (ToMMo), **Shigemoto-san**, Takano-san
 * Knowledge database in Tohoku Medical Megabank Organization (ToMMo)
 * RDFization of Thomson Reuters GVDB
 * SPARQL search and graph visualization
 * Planning to revision of Thomson Reuters GVDB RDF
* Muzuno-san (Tohoku Univ School Med), Soichi (ToMMo)
 * Development of preeclampsia knowledge RDF schema 
 * Planning to RDFization of preeclampsia knowledge
 * To be imported to knowledge database in Tohoku Medical Megabank Organization (ToMMo)
* **Ito-san** (NIBIO)
 * Revision of ICD-10 RDFs provided by BioPortal with mapping to WHO ICD-10 XML
* **Yamashita-san** (ToMMo), Kawano-san (DBCLS), Komiyama-san (Univ Tokyo)
 * Development of DBTSS RDF schema
* Kawamoto-san (DBCLS / Kinki Univ), Onami-san (NBDC)
 * Generating documents for genetic counselor by using cross-search on life science database.
* Murakami (TUT)
 * Extension of H-InvDB (RDFization of human gene database)
 * Study of ClinVar (DB of relationships among genotype/phenotype)

# Members
* Soichi Ogishima
* Karin Verspoor
* James Malone
* Will McLaren
* Simon Jupp
* Katsuhiko Murakami
* Riu Yamashita
* Shin Kawano
* Yusuke Komiyama
* Jun-ichi Onami
* Shoko Kawamoto
* Yasumasa Shigemoto
* Ryoji Takano
* Satoshi Mizuno
* Please put your name!