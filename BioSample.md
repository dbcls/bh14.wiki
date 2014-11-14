Metadata accompanying to the DNA sequences (genome, metagenome, host conditions for pathogens, etc.) in the DDBJ/EBI/NCBI BioSample DB.

##Day 2

Number of BioSample ID in each DB.
* SAMN = NCBI BioSample
* SAMD = DDBJ BioSample
* SAME = EBI BioSample

These samples are unique among three BioSample DBs.

### NCBI BioSample DB (Nov. 10) 
* SAMN= 2,565,639 
* SAMD=   13,045
* SAME=  230,838

### EBI BioSample DB (May 06, SPARQL endpoint)   
* SAMN= 306,702
* SAMD=        0
* SAME= 2,722,371 

Example of BioSample URI in each DB

SAMD00005257
* NCBI= [[http://www.ncbi.nlm.nih.gov/biosample?term=SAMD00005257]]
* DDBJ= [[http://trace.ddbj.nig.ac.jp/BSSearch/biosample?acc=SAMD00005257]]
* EBI= No sample found

SAMN00000002
* NCBI= [[http://www.ncbi.nlm.nih.gov/biosample?term=SAMN00000002]]
* DDBJ= No sample found
* EBI= No sample found

SAMEA712817
* NCBI= [[http://www.ncbi.nlm.nih.gov/biosample?term=SAMEA712817]]
* DDBJ= No sample found
* EBI= [[http://www.ebi.ac.uk/biosamples/sample/SAMEA712817]]

##Last Day
We have converted DDBJ BioSample XML data to RDF.

Example of original XML file
     

Example of generated RDF file
     

Most of attributes are literal.

We need to align these literal to some ontologies/vocabularies to clarify concepts of the attributes.
 