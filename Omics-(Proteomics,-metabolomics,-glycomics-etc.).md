# Omics (Proteomics, metabolomics, glycomics etc.) [Resume](https://drive.google.com/file/d/0B6j-b00bvv33MG5ZVTJuRVN0WGs/view?usp=sharing)

## G4-1. Metabolomics data standardisation
Members: Kazuharu Arakawa (gaou@sfc.keio.ac.jp)
         Hidetoshi Itaya  (celery@g-language.org)

 * introductory slide for wrap-up https://www.dropbox.com/s/dmcf9xl3j0lgb06/biohack.pdf?dl=0

   * Review of file standards for metabolomics data.

   * We started to implement the exporter from keio metabolimics data from excel files to mzTab files.  
   
   * Coding Session:

     -> trying to  map text to control vocabulary terms. Possible solutions is interaction by command line for the 
       users. 
   * Conversion of metabolomics data (Keio IAB standard Excel format, and output of Keio MasterHands software) to mzTab is complete. Gives warnings, but passes mzTab checker without error. (Source code is closed.)

     -> [Here](https://www.dropbox.com/s/1iuqtfvcfzykx0k/sample.txt?dl=0) is a sample data containing metadata + 10 rows of small molecule peaks.

   * Plan to develop a command line tool to add annotations about molecules from various databases:
* KEGG, ChEMBL, CAS, PubChem IDs
* SMILES, InChI formulae
* Rhea reactions?
* KEGG Pathway, BRITE hierarchy?

  * Perl annotation script takes mzTab file and looks for the "opt_global_kegg" field.
    -> Source code is available as a [public gist](https://gist.github.com/ktnyt/a0053d5699d194edd3a9).

    -> [Here](https://www.dropbox.com/s/adrs8pvjb9l47d0/sample_annotated.txt?dl=0) is an annotated version of the sample data above.
    * From the KEGG Compound ID, retrieves KEGG cross reference info with KEGG REST API.
      * BRITE, Pathway, Drug, Disease
    * KEGG Compound ID is converted to ChEBI and ChEMBL IDs with LinkDB SPARQL EP
    * ChEBI ID is searched in Reactome and MetaCyc to retrieve more pathways (Not finished yet)
    * ChEMBL ID is queried to ChEMBL SPARQL EP to annotate compound properties
      * InChI Key
      * SMILES
      * Molecular Formula

  * Table of ID conversion/annotation schemes:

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
| ChEBI         | MetaCyc API     | MetaCyc Compound  |

  * Things to do
    * Use CV terms for optional mzTab field if possible
    * Reactome pathways are organism specific?
      * Redundant when annotated
    * Create software to perform simple analysis pipeline
      * Apply pathway enrichment analysis based on mzTab metadata
      * A [quick demo movie](https://www.dropbox.com/s/qt4jx4egsz99wjy/enrichment_demo.mov?dl=0) showing the enrichment analysis of pathway categories.
  * A sample [TogoDB Database](http://togodb.org/db/mztab_sample) and its SPARQL Endpoint (http://togodb.org/sparql/mztab_sample) is available for access.
  * Sample R code for 3D graph
```
library(scatterplot3d) 
x=read.delim("hoge.tab")
attach(x)
scatterplot3d(exp_mass_to_charge,retention_time,opt_assay.1._Rel_Area, pch=16, highlight.3d=TRUE, type="h", main="assay 1")
```
https://dl.dropboxusercontent.com/u/429864/3dplot.png

  * Sample G-language code for PCA
```
G > @one = readFile("cut -f 45 hoge.tab | sed \"s/null/0/g\"", 1); shift @one
G > @two = readFile("cut -f 46 hoge.tab | sed \"s/null/0/g\"", 1); shift @two
G > @three = readFile("cut -f 47 hoge.tab | sed \"s/null/0/g\"", 1); shift @three
G > @four = readFile("cut -f 48 hoge.tab | sed \"s/null/0/g\"", 1); shift @four
G > pca(\@one, \@two, \@three, \@four,\@one, \@two, \@three, \@four, -category=>["A", "A", "T", "T", "A", "A", "T", "T"])
                             PC1       PC2      PC3         PC4          PC5
Standard deviation     0.2695456 0.1990142 0.079776 1.27281e-16 2.863227e-17
Proportion of Variance 0.6124700 0.3338800 0.053650 0.00000e+00 0.000000e+00
Cumulative Proportion  0.6124700 0.9463500 1.000000 1.00000e+00 1.000000e+00
                                PC6
Standard deviation     1.147997e-17
Proportion of Variance 0.000000e+00
Cumulative Proportion  1.000000e+00

[PC1 Top 10 Factors]
 Factor7 Factor71 Factor59 Factor22 Factor46  Factor1 Factor94 Factor35 
  -0.563   -0.284   -0.281   -0.262   -0.228   -0.211   -0.207   -0.204 
Factor16 Factor27 
  -0.175   -0.162 

[PC2 Top 10 Factors]
 Factor7 Factor22 Factor46  Factor6 Factor27 Factor71 Factor35 Factor59 
   0.704    -0.27   -0.251    0.229    0.218   -0.207     -0.2   -0.165 
Factor63 Factor48 
  -0.136   -0.126 
```
https://dl.dropboxusercontent.com/u/429864/pca.png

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
     
     -> Testing web services..** (http://data.dbcls.jp/~kawano/pride2rdf/PXD001328_part.ttl)
     
      -> Working in first version of PRIDE2RDF

      -> PRIDE RDF in Virtuoso server (http://data.togotable.dbcls.jp/sparql) [example](http://data.togotable.dbcls.jp/sparql?default-graph-uri=&query=SELECT+?protein%0D%0AWHERE+%7B%0D%0A%3Chttp://www.ebi.ac.uk/pride/archive/projects/PXD001328/assays/39777%3E+?p+?o+.+%0D%0A?o+%3Chttp://www.ebi.ac.uk/pride/rdf/accession%3E+?protein+.%0D%0A%7D%0D%0ALIMIT+10%0D%0A&format=text/html&timeout=0&debug=on)

Example SPARQL query: identified proteins in an experiment
 ```
SELECT ?protein
WHERE {
<http://www.ebi.ac.uk/pride/archive/projects/PXD001328/assays/39777> ?p ?o . 
?o <http://www.ebi.ac.uk/pride/rdf/accession> ?protein .
}
LIMIT 10
 ```

# Discussions about new PROJECt The proteomics expression database project:
  https://docs.google.com/document/d/1mRW3U3k_cHHMvc6CZJljzfWeA1lpMUU4Ppa-pZOMtIw/edit?usp=sharing


 