# Linked Coral Data (LinCD)

Back to [[ Other organisms (not Homo sapiens) metadata ]]

## Participants

* Non-human organism group (esp. Takeshi Kawashima, Michel, Robert)

## Aim
Generate a linked semantic resource with information about corals, including
* coral traits and biodiversity
* coral genetics/genomics
* environmental information
* (coral disease)

## State of the project
* generate basic ontology/datamodel -> (partially) done
* import taxonomic data -> todo
* import reef data and reef composition -> started
* import genomic data -> todo
* import environmental data -> partially done
* import disease and coral bleaching information -> partially done
* add metadata and structure to ontology -> started

Results: 
* http://aber-owl.net/aber-owl/coral/coral.ttl (132,526 triples)
* Output ontology at https://github.com/leechuck/coro/raw/master/coro.owl
* Github repo available at https://github.com/leechuck/coro

## Todo
* ontology: add definitions, axioms, better structure, integration with other ontologies (GO, EnvO)
* ontology: coral anatomy ontology
* ontology: coral trait ontology
* ontology: organism interactions (symbiosis, ...)
* data: cleanup, fix typos
* data: linked geodata
* data: linked taxon data
* data: add molecular information (per taxon)
* data model: GBIF

## Overview of resources
### General
* Reefbase: http://www.reefbase.org/main.aspx: per-country information about coral reefs (location and structure), coral reef fish, and threats to coral reefs
* Coral Disease Database: http://coraldisease.org/diseases Manually curated database of coral diseases
* Coral Reef Temperature Anomaly Database (CoRTAD): http://www.nodc.noaa.gov/sog/Cortad/ contains a collection of sea surface temperature (SST) and related thermal stress metrics
* Coral Data of the world: http://www.ncdc.noaa.gov/data-access/paleoclimatology-data/datasets/coral-sclerosponge stable isotope and trace metal analyses from corals located around the globe
* ReefLink Database: http://www.epa.gov/ged/coralreef/ a whole-system model of interactions between human society and coral reefs
* Coral Trait Database: http://coraltraits.org/ compilation of scleractinian coral life history trait, phylogenetic and biogeographic data
* Reef Record DB: http://globalreefrecord.org/home_scientific has videos of coral reefs, at multiple points in time so that changes become visible
* to check: COML: http://www.comlsecretariat.org/
* OBIS: Oceanic Biogeographic Information System http://iobis.org/home
* List of coral and marine biodiversity data: http://data.unep-wcmc.org/

### Molecular data
* http://edwards.sdsu.edu/CoralDB/ bunch of sequence data from various coral species
* http://sequoia.ucmerced.edu/SymBioSys/ EST database for corals
* http://cnidarians.bu.edu/PocilloporaBase/cgi-bin/index.cgi Pocillopora transcriptomics
* http://bioserv7.bioinfo.pbf.hr/Zoophyte/registration/login.jsp Coral Proteomics

### Terminologies, vocabularies, ontologies
* Semantic Reef: http://eresearch.jcu.edu.au/projects/previous/semantic-reef seems to be mainly text description of an ontology (or an intended ontology); could not find link to OWL file
* Coral Anatomy Ontology: none, but there is a start on Ctenophores at https://raw.githubusercontent.com/cmungall/ctenophore-ontology/master/src/ontology/cteno-edit.owl

### Misc
* Course on coral genomics: http://cdhc.noaa.gov/education/coral_genomics.aspx
* Sealife Base: http://www.sealifebase.org/
* Fishbase: http://www.fishbase.org/
* PaleoDB: http://fossilworks.org/

# Data availability
* Coral Reef Temperature Anomaly Database (CoRTAD): ftp://ftp.nodc.noaa.gov/pub/data.nodc/cortad/
* Coral Data of the world: ftp://ftp.ncdc.noaa.gov/pub/data/paleo/coral/
* Coral Traits: http://coraltraits.org/download
* Reefbase
  * GeoInformation: http://www.reefbase.org/gis_maps/datasets.aspx


# Linked Coral Data

* Github repo available at https://github.com/leechuck/coro
* Output ontology at https://github.com/leechuck/coro/raw/master/coro.owl