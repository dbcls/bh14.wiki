[working document](https://docs.google.com/document/d/1mYa5zp63ILC2eXWowBD6cXKO-mRXaE1uMY6yxadXYds/edit?usp=sharing)

[final slides](https://docs.google.com/presentation/d/1Ya-ekpy3tnDnAqD6tPKjjqMHaw_IoRG_vpo0J3VGwp4/edit?usp=sharing)

## Aim 1: Methods for capturing the provenance of assertions

people: Evan, Tore, Michel, Shuichi [interested], Sayaka [interested], Yasunori, Takatomo [interested], Atsuko

* description of nanopublication collection model (Michel)
* Comparison of 3 models: singleton property (RDF), nanopublications (RDF graphs), SIO approach (OWL) -- (Evan, Tore, Michel)
  * identification of evaluation criteria 
  * SPARQL template queries to populate models
  * Generate example data from PubChem, DrugBank, etc
  * develop tools to execute evaluation
* Materials for discussions
  * [SPARQL queries to obtain statistics of an endpoint.](https://gist.github.com/yayamamo/8052bd4620c1c58adff8)
  * [SPARQL interface to search the obtained statistics.](http://tm.dbcls.jp/tdp/)
  * [SPARQL queries for SPARQL Builder metadata](https://github.com/dbcls/bh14/wiki/Metadata-for-current-SPARQL-Builder-system)
* Modelling linksets in Ensembl RDF (Simon, Leyla)
  * Example query and visualisation with D3 http://www.ebi.ac.uk/~jupp/d3sparql/d3sparql-sankey.html

## Aim 2: Approaches to RDF Data Publication
 * [https://github.com/dbcls/bh14/wiki/Ten-simple-rules-for-publishing-RDF-for-the-Life-Sciences](Ten simple rules for publishing RDF for the Life Sciences) 

 * Identifier Types and Mappings
  * Identifiers.org + EDAM (Sarala)([working document](https://github.com/dbcls/bh14/wiki/Identifiers.org-working-document))
  * Ensembl identifier types (Simon)
    * Working spreadsheet of identifiers types and identifiers.org type mapping 
    * Ensembl id representation updated to use SIO identifier pattern e.g

~~~
     ensembl:ENSG00000139618 a obo:SIO_000985 . # (protein coding gene)
     ensembl:ENSG00000139618 sio:'has-attribute' [ sio:has-value "ENSG00000139618" .
                                                   a <http://idtype.identifiers.org/ensembl>,
                                                   <http://edamontology.org/data_1027> ]
~~~
 
https://docs.google.com/spreadsheets/d/1TqkjD3FK7PGimpnnKobkEqNjleJuSjwkmwysLAsp7lU
  * Linkset extraction (Leyla)
  * [PDB2UniProt](PDB2UniProt)  (Akira)
    * The goal is to provide residue-by-residue correspondence between PDB and UniProt entries in RDF.
    * Studied PDBe's SIFTS (http://www.ebi.ac.uk/pdbe/docs/sifts/).
      * Found out SIFTS (XML) is written in such a way that we CANNOT take advantage of XML! Wrote e-mail (i.e., complaints) to Sameer (PDBe).
    * Experimental addition of pdbx_poly_seq_scheme category to wwPDB/RDF.
    * Studied FALDO and how to combine SIFTS and wwPDB/RDF using FALDO.
    * See [PDB2UniProt](PDB2UniProt) ...
 * Plans and Experiments (Tazro, Tore, Jean-Luc, Michel)
    * Review of relevant ontologies (ongoing)
    * Discussed use of FAIRPort
    * Agreed on working plan
        * High level schema for study plan + study
        * Example study plan
        * Prototyping tool
 * RDFization of life science data
  * Glycoinfo - linking molecular structure (molecule + residue) (Issaku)
  * PDBj-RDF <-> glycoinfo.org (plan: http://glycoinfo.org/rdf/glycan/inchikey/MNQZXJOMYWMBOU-VKHMYHEASA-N)
  * Nikkakji-RDF (Tatsuya)(ref. http://goo.gl/kSYiqA ) <-> glycoinfo.org (plan: InChI, InChIKey, WURCS, Accession Number)
  * PubChem, ChEMBL
  * GlyTouCan: Glycan Structure Repository
  * RefEx (Shuichi) [[RefEx]]
 * Use cases
  * Bio2RDF query examples (Michel)
  * RDF for drug discovery (Kaz & Daisuke)

## Aim 3: SPARQL endpoint auto-documentation
 * tools to generate VoID dataset and service descriptions (Leyla, Atsuko[interested, see also G8])
 * tools to generate HTML reports
   * rendering of dataset description
     e.g. http://download.bio2rdf.org/release/3/affymetrix/affymetrix.html 
   * graphical visualization of intra and inter-dataset connectivity
     e.g. http://openbiocloud.org/openbiocloud/dataspaces/1
     e.g. http://biohackathon.org/d3sparql/ 
   * activity report 