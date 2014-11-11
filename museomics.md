Previous topics (in Japanese): https://sites.google.com/site/museumbioinfo/meetings/201410xx

Other related resource (in Japanese): https://sites.google.com/site/museumbioinfo/personal/jinbo/meeting201410


## progress
* day1: listing related resource and ontology
* day2: checking geography ontology (isotope, soil, environment, etc)
* day2: understanding ontology mapping between biology and geology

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
* "Semantic Technologies for Archaeological Resources" (PDF)  http://www.iskouk.org/conf2009/presentations/vlachidis_ISKOUK2009_presentation.pdf
* CRM
* CRM-EH: http://hypermedia.research.southwales.ac.uk/kos/CRM/
* SKOS
* Attributes of BioSample: http://trace.ddbj.nig.ac.jp/biosample/attribute.html?all=all

### ontology of morphology
* Vertebrate Skeletal Anatomy Ontology: http://www.obofoundry.org/cgi-bin/detail.cgi?id=vertebrate_skeletal_anatomy 
* Paper: Bard JBL. Front. Genet., 2012 "The AEO, an ontology of anatomical entities for classifying animal tissues and organs" http://journal.frontiersin.org/Journal/10.3389/fgene.2012.00018/full

### making example data
extracting extinct species from Taxonomy ID

`[mhiromi@t265 20141111]$ cat citations.dmp |grep "extinct" |head -n 1`
`2428	|	extinct	|	0	|	0	|		|	This taxon is extinct.	|	3409 8367 8810 8811 8812 8813 8815 8817 8818 9273 9274 9275 9619 13140 13266 20678 27444 27445 37185 37348 37349 39051 39053 39097 46906 48784 54365 54366 54497 54500 54568 63221 63631 89250 89252 92648 92649 94623 103864 107030 115942 126429 126594 136415 136416 147464 147466 147494 148923 166505 173935 180174 180175 180176 180177 180178 180214 184920 187118 187131 187132 187133 187134 187135 188536 192211 201716 201717 216181 216182 222862 222863 223567 227165 227166 230979 230980 237965 239969 239970 251093 251094 251263 268291 272462 304335 307641 314500 328612 330636 330637 330638 330639 330640 330944 339609 339612 339614 363571 363578 363579 363580 379504 386524 399178 399386 402889 436488 436493 436494 436495 475185 518689 518691 518692 523820 523821 523822 523824 523825 544298 551196 570941 570942 570943 572098 572099 572104 572105 572106 577682 643742 643744 643745 643746 647690 647691 656807 659069 665113 686441 693865 703559 703571 703576 741158 748141 748142 867393 867394 943952 948961 1027716 1211275 1211276 1225530 1225531 1295174 1415635 1425170 1453604 1503129 1513476 1523245 1524889 1530197 1542469 1542494 1543223 1563124 1563125 1563126 1566623 	|`

