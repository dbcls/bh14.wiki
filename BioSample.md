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

entries: 14,362 (samples)

triples: 252,527


Example of original XML file
```XML
<BioSample access="public" publication_date="2014-04-07T00:00:00+09:00" last_update="2014-09-25T09:58:01+09:00">
                <Ids>
                        <Id is_primary="1" namespace="BioSample">SAMD00000001</Id>
                </Ids>
                <Description>
                        <SampleName>Bradyrhizobium sp. DOA9</SampleName>
                        <Title>MIGS Cultured Bacterial/Archaeal sample from Bradyrhizobium sp. DOA9</Title>
                        <Organism taxonomy_id="1126627">
                                <OrganismName>Bradyrhizobium sp. DOA9</OrganismName>
                        </Organism>
                </Description>
                <Owner>
                        <Name url="-----">Tokyo University of Agriculture and Technology</Name>
                </Owner>
                <Models>
                        <Model>MIGS.ba</Model>
                </Models>
                <Attributes>
                        <Attribute attribute_name="strain">DOA9</Attribute>
                        <Attribute attribute_name="biome">grassland</Attribute>
                        <Attribute attribute_name="collection_date">N/A</Attribute>
                        <Attribute attribute_name="feature">grassland</Attribute>
                        <Attribute attribute_name="geo_loc_name">Thailand</Attribute>
                        <Attribute attribute_name="lat_lon">N/A</Attribute>
                        <Attribute attribute_name="material">soil</Attribute>
                        <Attribute attribute_name="project_name">Genetic diversity of Bradyrhizobium strains isolated from root nodules of Aeschynomene americana</Attribute>
                        <Attribute attribute_name="isol_growth_condt">22752179</Attribute>
                        <Attribute attribute_name="num_replicons">2</Attribute>
                        <Attribute attribute_name="ref_biomaterial">22752179</Attribute>
                        <Attribute attribute_name="biotic_relationship">symbiont</Attribute>
                        <Attribute attribute_name="specific_host">Aeschynomene americana</Attribute>
                        <Attribute attribute_name="bioproject_id">PRJDB1640</Attribute>
                        <Attribute attribute_name="locus_tag_prefix">BDOA9</Attribute>
                </Attributes>
                <Links>
                        <Link label="pubmed" type="db_xref">22752179</Link>
                </Links>
        </BioSample>
```
Example of generated RDF file
```XML
<http://identifiers.org/biosample/SAMD00000001>
        rdf:type insdc:BioSample ;
        rdfs:label "Bradyrhizobium sp. DOA9" ;
        rdfs:comment "MIGS Cultured Bacterial/Archaeal sample from Bradyrhizobium sp. DOA9" ;
        insdc:organism "Bradyrhizobium sp. DOA9" ;
        obo:RO_0002162 <http:identifiers.org/taxonomy/1126627> ; #RO:in taxon
        owl:sameAs <http://trace.ddbj.nig.ac.jp/BSSearch/biosample?acc=SAMD00000001> ;
        owl:sameAs <http://www.ebi.ac.uk/ena/data/view/SAMD00000001> ;
        owl:sameAs <http://www.ncbi.nlm.nih.gov/biosample?term=SAMD00000001> ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/model>      "MIGS.ba" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/owner>      "Tokyo University of Agriculture and Technology" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#strain>  "DOA9" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#biome>   "grassland" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#collection_date> "N/A" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#feature> "grassland" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#geo_loc_name>    "Thailand" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#lat_lon> "N/A" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#material>        "soil" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#project_name>    "Genetic diversity of Bradyrhizobium strains isolated from root nodules of Aeschynomene americana" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#isol_growth_condt>       "22752179" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#num_replicons>   "2" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#ref_biomaterial> "22752179" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#biotic_relationship>     "symbiont" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#specific_host>   "Aeschynomene americana" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#bioproject_id>   "PRJDB1640" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/attributes#locus_tag_prefix>        "BDOA9" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/access>     "public" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/publication_date>   "2014-04-07T00:00:00+09:00" ;
        <http://ddbj.nig.ac.jp/ontologies/biosample/last_update>        "2014-09-25T09:58:01+09:00" ;
        dcterms:identifier      "BioSample:SAMD00000001" ;
        dcterms:identifier      "pubmed:22752179" ;
```    

Most of attributes are literal.

We need to align these literal to some ontologies/vocabularies to clarify concepts of the attributes.
 