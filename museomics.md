Previous topics (in Japanese): https://sites.google.com/site/museumbioinfo/meetings/201410xx

Other related resource (in Japanese): https://sites.google.com/site/museumbioinfo/personal/jinbo/meeting201410


## progress
* day1: listing related resource and ontology
* day2: checking geography ontology (isotope, soil, environment, etc)
* day2: understanding ontology mapping between biology and geology
* day3: listing metadata and data structure [here: ver2](https://docs.google.com/drawings/d/1U7dhA8cWq-bbedNiZia88fHtXOgALCr_9EUveitjM0Y/edit?usp=sharing)
* day3: trying to extract attributes from references via BioSample ID or Taxonomy ID 

## Topics
### integration of ancient biomolecular data and archeological records 

* example data structure of biomolecular archeology (including archeological records, morphology, and biomolecular resource): https://docs.google.com/drawings/d/1U7dhA8cWq-bbedNiZia88fHtXOgALCr_9EUveitjM0Y/edit  (Hiromi)

construction of internal/public database for paleogenomics analyses
*  making web format
* connecting sample information (meta data) to molecular databases (SRA, Genbank, PRIDE, etc.)

making a database from literature for missing resource (Takeru)
* isotope for dating, migration history, and diet. 
* lipid (low priority)

## Related Resource
### examples of ancient Biomolecular data
* ancient proteomics: Human dental calculus LC-MS/MS from ProteomeXchange http://proteomecentral.proteomexchange.org/cgi/GetDataset?ID=PXD000412
* ancient genome(bioproject): http://www.ncbi.nlm.nih.gov/bioproject/18309
* ancient DNA (genbank):http://www.ncbi.nlm.nih.gov/nuccore/NC_007596.2
* taxonomy ID (extinct):  http://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=63221
* DNA / meta barcoding
* lipid (Craig OE et al. Nature, 2013) http://www.nature.com/nature/journal/v496/n7445/full/nature12109.html
* isotope  http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0020834

### ontology of archeology
* "Semantic Technologies for Archaeological Resources (University of Glamorgan)" (PDF)  http://www.iskouk.org/conf2009/presentations/vlachidis_ISKOUK2009_presentation.pdf
* CRM
* CRM-EH (University of South Wales): http://hypermedia.research.southwales.ac.uk/kos/CRM/
* SKOS
* Attributes of BioSample: http://trace.ddbj.nig.ac.jp/biosample/attribute.html?all=all

### ontology of morphology
* Vertebrate Skeletal Anatomy Ontology: http://www.obofoundry.org/cgi-bin/detail.cgi?id=vertebrate_skeletal_anatomy 
* Paper: Bard JBL. Front. Genet., 2012 "The AEO, an ontology of anatomical entities for classifying animal tissues and organs" http://journal.frontiersin.org/Journal/10.3389/fgene.2012.00018/full

### making example data
extracting extinct species from Taxonomy ID

`cat citations.dmp |grep "extinct"`



