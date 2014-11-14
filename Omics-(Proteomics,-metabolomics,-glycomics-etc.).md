## G4-1. Metabolomics data standardisation
Members: Kazuharu Arakawa (gaou@sfc.keio.ac.jp)
         Hidetoshi Itaya  (celery@g-language.org)

 * introductory slide for wrap-up https://www.dropbox.com/s/dmcf9xl3j0lgb06/biohack.pdf?dl=0

   * Review of file standards for metabolomics data.

   * We started to implement the exporter from keio metabolimics data from excel files to mzTab files.  
   
   * Coding Session:

     -> trying to  map text to control vocabulary terms. Possible solutions is interaction by command line for the 
       users. 
   * Conversion of metabolomics data (Keio IAB standard Excel format, and output of Keio MasterHands software) to mzTab is complete. Gives warnings, but passes mzTab checker without error.

     -> [Here](https://www.dropbox.com/s/1iuqtfvcfzykx0k/sample.txt?dl=0) is a sample data containing metadata + 10 rows of small molecule analyses results.

   * Plan to develop a command line tool to add annotations about molecules from various databases:
* KEGG, ChEMBL, CAS, PubChem IDs
* SMILES, InChI formulae
* Rhea reactions?
* KEGG Pathway, BRITE hierarchy?

  * Perl annotation script takes mzTab file and looks for the "opt_global_kegg" field.
    -> Source code is available as a [public gist](https://gist.github.com/ktnyt/a0053d5699d194edd3a9). Help text from the script:

```
mztab_annotate.pl - Annotate mztab file according to provided metadata
 
Usage:
  perl mztab_annotate.pl [options] [--input] <input> [--output] <output>
 
Options:
  --force        Force overwrite the input file.
 
  --input        Input mzTab file.
 
  --output       Name of mzTab output file. Defaults to STDOUT.
 
  --verbose      Execute in verbose mode.
```

    -> [Here](https://www.dropbox.com/s/adrs8pvjb9l47d0/sample_annotated.txt?dl=0) is an annotated version of the sample data above.
    * From the KEGG Compound ID, retrieves KEGG cross reference info with KEGG REST API.
      * BRITE, Pathway, Drug, Disease
    * KEGG Compound ID is converted to ChEBI and ChEMBL IDs with LinkDB SPARQL EP
    * ChEBI ID is searched in Reactome and MetaCyc to retrieve more pathways (Not finished yet)
    * ChEMBL ID is queried to ChEMBL SPARQL EP to annotate compound properties
      * InChI Key
      * SMILES
      * Molecular Formula

| Origin        | Service         | Destination       |
|---------------|-----------------|-------------------|
| KEGG Compound | KEGG REST API   | KEGG BRITE        |
| KEGG Compound | KEGG REST API   | KEGG Pathway      |
| KEGG Compound | KEGG REST API   | KEGG Drug         |
| KEGG Compound | KEGG REST API   | KEGG Disease      |
| KEGG Compound | LinkDB EP       | ChEMBL            |
| KEGG Compound | LinkDB EP       | ChEBI             |
| ChEMBL        | EBI ChEMBL EP   | InChI Key         |
| ChEMBL        | EBI ChEMBL EP   | SMILES            |
| ChEMBL        | EBI ChEMBL EP   | Molecular Formula |
| ChEBI         | EBI Reactome EP | Reactome Pathway  |
| ChEBI         | MetaCyc API     | MetaCyc Compound  |

  * Things to do
    * Use CV terms for optional mzTab field if possible
    * Reactome pathways are organism specific?
      * Redundant when annotated
    * Create software to perform simple analysis pipeline
      * Apply pathway enrichment analysis based on mzTab metadata
  * A sample [TogoDB Database](http://togodb.org/db/mztab_sample) and its SPARQL Endpoint (http://togodb.org/sparql/mztab_sample) is available for access.

## G4-2. PROXI Specification

   * Definition of ontologies and PSI formats to be use. (https://github.com/psi-proxi) 

   * Coding session:

     -> Definitions of the schemas for spectra, peptide and protein sharing. Tested of the Pride and GPMDB services
        data using the current schema and they are fully complaint the schemas. Entities already defined (https://github.com/psi-proxi/schemas):
          -> Spectrum
          -> Protein
          -> Peptide 
          -> Ontology Term 
    
      -> Starting with Solr implementation (https://github.com/psi-proxi/server)

## G4-3. RDF representation of Protein Expression databases.
   
   * List of Protein Expression Databases with web services.

     -> GPMDB (http://wiki.thegpm.org/wiki/GPMDB_REST)
    
     -> nextProt (http://www.nextprot.org/rest/)

     -> PRIDE (http://wwwdev.ebi.ac.uk/pride/ws/archive/)

   * GPMDB to RDF to be map Protein Expression data in TOGO Genome Project. 
      
     -> Testing web services..** (Done)
    
     -> First version of the GPMDB2RDF tool to retrieve protein expression data. **(Done)**
     
     -> working in how to to plug the RDF of protein expression inside TOGO Genome Project.

   * Working in the PRIDE2RDF using the current PRIDE Web-services (high-priority).
     
     -> Testing web services..** (http://data.dbcls.jp/~kawano/pride2rdf/PXD001328_part.nt)
     
      -> Working in first version of PRIDE2RDF

# Discussions about new PROJECt The proteomics expression database project:
  https://docs.google.com/document/d/1mRW3U3k_cHHMvc6CZJljzfWeA1lpMUU4Ppa-pZOMtIw/edit?usp=sharing


 