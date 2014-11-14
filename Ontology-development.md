# PIERO reaction ontology - data curation and tool development 
(Mas Kot, T Toki, mol, Yosuke, Erick [interested])
  * http://reactionontology.org/
     * Where can I find the reactions ontology? I mean the file itself?
     * I am afraid only ttl files are available at this moment at the bottom of http://reactionontology.org/ 
     * And the SPARQL endpoint is at http://www.genome.jp/sparql/reactionontology
     * Will be presented at the upcoming GIW conference in Tokyo http://www.jsbi.org/giw2014/list-of-accepted-papers/
     * Will be published as a paper soon (Dec 2014).
  * The issues (Day 1)
    * header unification (piero: -> transformation:)
    * Manual curation is a daunting task. We would like to do something.
      * Visualize it for easier curation?
      * rule of file separation
        * A file per class
        * A file per class-class relationship
    * Useful tools? Genes to the transformation terms? Any others?
  * The issues (Day 2)
    * File separation was done.
    * Would visualization using KEGG BRITE format and KegHier help curation?
        * http://www.kegg.jp/kegg/download/kegtools.html
    * Would visualization using Cytoscape help curation?
        * <img src="https://dl.dropboxusercontent.com/u/17348116/cyto-transformation.png">
  * The issues (Days 3-4)
    * Continuous data curation
    * Joint KEGG BRITE representation

### Summary (Day 5)
  * PIERO reaction ontology to extract "partial" characteristics from enzymatic reaction formula (not from proteins), which is independent from EC nomenclature. 
  * PIERO Ver0.3 Schema <img src="https://dl.dropboxusercontent.com/u/17348116/piero20141112_v0.3rel-01.png"> Just a future plan of PIERO. Not all have been implemented at this moment.
  * TopPage: http://dev.genome.jp/reactionontology/
  * Virtuoso: http://dev.genome.jp/reactionontology/sparql/
  * GitHub: http://github.com/piero-ontology/piero
  * d3sparql: http://web.kuicr.kyoto-u.ac.jp/supp/moriya/piero/schema/d3s-piero.html
  * Developing stanzas using PIERO ontology (e.g. for pathway analysis) ![](http://web.kuicr.kyoto-u.ac.jp/~moriya/ex.png)
  * If interested, contact to Mas Kot (the paper will be published next December)

# Inter-species interaction ontology - data survey and ontology design 
(Mas Kot, AI, Sayaka, T Toki, Erick [interested])
  * Mainly focusing on chemical ecology, e.g., insect-plant chemical interactions
    * InsectInDB: Insect Interaction Database http://insect-plant.org/
    * Will be published soon.
  * The issues: extending to wider range of interactions
    * Literature collection and survey (found about 160 papers)
    * What kind of interactions?
      * insect-insect interactions
      * insect-plant interactions
      * insect-microbe interactions
      * plant-microbe interactions
      * insect-plant-microbe interactions
  * Proposed data structures
    * [Species A] [predicate] [Species B].
    * [Species A] [predicate] [Species B], mediated by [Chemical substance C].
      * => [Species A] [predicate] [Species B]. [Species B] synthesizes [Chemical substance C]. [Species A][predicate][Chemical substance C]
    * [Species A] [predicate] [Chemical substance C].
    * [Chemical substance C] [predicate] [Species B]. 
  * Proposed predicates
    * (Species A) eats (Species B).
    * (Species A) is parasitic on (Species B).
    * (Species A) lives in symbiosis with (Species B).
      * (Species A) lives in symbiosis in the cell of (Species B).
      * (Species A) lives in symbiosis in the gut of (Species B).
    * (Species A) is often found on (Species B).
    * (Species A) pollinates (Species B).
    * (Species A) cultivates (Species B).
    * (Species A) competes with (Species B).
    * (Species A) mimics (Species B).
    * (Species A) takes care of (Species B).
    * (Species A) gives body fluid to (Species B).
    * (Species A) kills the male of (Species B).
    * (Species A) zombifies (Species B).
    * (Species A) synthesizes (Chemical substance C).
    * (Species A) degrades (Chemical substance C).
    * (Species A) secretes (Chemical substance C).
    * (Chemical substance C) is a semiochemical for (Species A).
      * (Chemical substance C) is poisonous to (Species A).
      * (Chemical substance C) is an attractant of (Species A).
      * (Chemical substance C) is a repellent for (Species A).
      * (Chemical substance C) is a sex pheromone of (Species A).
      * (Chemical substance C) is an elicitor for (Species A).
    * Any others?
  * The issues (Day 2)
    * Useful websites (thanks Erick)
      * https://www.nceas.ucsb.edu/interactionweb/resources.html
      * http://www.phi-base.org/
    * Literature survey
      * insect-insect interaction: 1 paper
      * insect-plant interaction: 43 papers (or reviews)
      * insect-microbe interaction: 8 papers (or reviews)
      * plant-microbe interaction: 2 papers (or reviews)
      * insect-plant-microbe interaction: 5 papers (or reviews)
  * The issues (Days 3-4)
    * you may find additional support through these persons:
      * http://www2.unine.ch/ethol/page-5883.html
      * http://scholar.google.ch/citations?user=gqNipEUAAAAJ&hl=en
    　* Thanks a million! :)
    * Analysis of insect-chemical-plant relationships using InsectInDB and Pherobase
      * Mapping of food-web networks and pollination networks onto this tripartite graph needs species data standardization (such as using NCBI taxonomy IDs). 

### Summary (Day 5)
  * Literature survery (about 160 until now) for chemical ecology papers and reviews.
  * food-web networks, pollinator networks, etc.
  * The InsectInDB food-web network (gray lines) and the corresponding Pherobase semiochemical network (pink and green lines) 
    <img src="https://dl.dropboxusercontent.com/u/17348116/InsectInDB-Pherobase.png">
  * Standardization of species names and compound names is needed.
  * Seeking for the case where insects enzymatically modify plant metabolites using this data source.
  * Preparing for the paper
  * Making links to SRA and PubChem
  * Should link to behavior ontology? 

## Ontology Mapping / Extension 
(Jung-jae)
* find overlaps between BioPortal/OBO ontologies 
(..., …, …, …, Erick [interested])
* extend ontologies using ontology mapping/learning

## Work on the FALDO paper 
(Peter) 
  * http://biorxiv.org/content/early/2014/02/02/002121 (preprint) 
  * https://github.com/JervenBolleman/FALDO-paper (LaTex source)
  * Pull request to clarify representing INSDC compound locations https://github.com/JervenBolleman/FALDO-paper/pull/29 - see also the RDF Summit held May 2014 in Japan, https://github.com/dbcls/rdfsummit/wiki

## Back to the top
https://github.com/dbcls/bh14/wiki