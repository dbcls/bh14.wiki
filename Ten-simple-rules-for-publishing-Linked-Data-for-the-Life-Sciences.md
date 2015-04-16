**Tentative title:** _Ten simple rules for publishing Linked Data for the Life Sciences_

**Authors:** Erick Antezana, Robert Hoehndorf, Leyla Jael García Castro, Jerven Bolleman, James Malone, Simon Jupp, Sarala Wimalaratne, Michel Dumontier, BioHackthon 2014 participants
 
#Before adding your rule:#

**Everybody** is invited to edit this page and add comments on this page. We expect to finish soon (before the summer holidays 2015) the edition of this document. The BH2013 and BH2014 manuscript is now available for everybody's consideration. Some bits of this page will be reported there (if not all).

* Use this wiki to collect ideas(rules) for a 10-simple-rules paper on publishing RDF (do not forget to add your name/contact details!)
* We aim at publishing these rules in PLoS CB
* Try to follow the 10 rules paper series style: http://www.ploscollections.org/downloads/TenSimpleRulesCollection_Small.pdf
* There may be some overlap with the "Ten Simple Rules for Providing a Scientific Web Resource" paper.
* If you do not agree with a rule, please elaborate why you disagree.
* In case you find your rule already in the proposal, please merge it with your proposal
* Rules should be *simple* and focused on Life Science data; avoid technicalities
* The current strategy (April 2015) to get the rules: identify 10 keywords (see list below) around which the rules will be spelled out.

#Keywords#
- 1. interoperability
- 2. accessibility
- 3. shareability
- 4. sustainability
- 5. reproducibility
- 6.
- 7.
- 8.
- 9.
- 10.

#Introduction#

Linked Data has become one of the many standard ways of sharing biological data [ref]. Major data resource providers, such as UniProt [ref], PDBj [ref], KEGG [ref], PubChemRDF [ref], CheMBL [ref] [EBI RDF]( http://www.ebi.ac.uk/rdf/platform) have made their data available in a linked data form (typically in RDF) since more than 5 years ago [_Note NCBI is also looking into RDF_]. Despite the life science community has a large interest in having data available in the form Linked Data requires, the heterogeneity of ways in which the data providers publish their data conflicts in many ways with the actual linked data aims [refs]. Here, we propose a list of 10 rules aiming to alleviate the extra burden created by the linked data providers for the computational life scientists and in general the linked data consumers. This set of rules are the result of several years of practical experience in providing and modelling linked data resources for the life science as well as making use of them.

#Possible Rules#
[_note: the rules order and numbering should be fixed_]

* **1 Have a use-case before starting** Firstly, converting data from one format to another is the hobby of most of bioinformaticians for many good reasons (e.g. my system is not able to digest that new piece of data so I need to translate it before integrating it for performing further data analysis). Before embarking on yet another conversion exercise, you should think about why you need such a conversion and how you and your potential users plan to use the result. If no clear motivation comes up, then why polluting the data space and making the "big data" even bigger. Secondly, if you are not converting or translating data from an available resource, you fall under the rare category of pure linked data providers (congratulations!); however, you still need a motivation expressed in terms of use-cases which drives your research and the potential use of your data.

* **2 publish the scheme of your data** You have probably heard already that a picture is worth a thousand words. The best way to invite scientists to explore and make use of your data is by giving them a radiography thereof; think of it as the common "Getting started" section offered by software projects or like the booklets you get when you buy a new home appliance. Having the data scheme will enable immediate exploration without getting frustrated by fetching no results while blindly trying querying your data. A good scheme should contain all the necessary components needed to be able to browse your data.

* **3 make your data available through a SPARQL endpoint** SPARQL can be used to query graphs and sets of triples as used in RDF datasets. Making RDF data available through a SPARQL endpoint ensures that users can (easily/directly) query the data without requiring them to download your data and setting up a triple store. In such a way, users can access subsets of the data which satisfy some defined query conditions.

* **4 provide a set of representative queries on how to use your data in natural language along with the corresponding SPARQL query** Having a series of example queries to navigate through the data will improve enormously its consumability. Typically, examples should go from simple queries, with a few sentences, to complex ones, in which you demonstrate not only how rich your data is but also the benefits of using it. Every example should come along with an short description about the purpose of the query as well as the expected results. Avoid duplicated queries or very similar queries.

* **5 Link to other datasets by using their URIs (and don't make your own!)** We all love to create our own identifiers for various reasons and we are always able to find excellent excuses to do it so; however, this selfish behaviour should be stopped. Adding new identifiers pollutes the RDF space. If you have already released such type of identifiers, clean your data in the next release. (May be some guidelines for this as well - For example, canonical URIs should be used when existing databases, already provide stable URIs. In cases where no canonical URIs are provided by external resources, the Identifiers.org registry of scientific identifiers should be used to provide a referencing URI.)

* **6 Communicate your data release cycle properly.** If possible, fix a release schedule so your users will know when to expect changes. Data model updates are inevitable, as the world evolves, so will your model and data; however, try as much as possible to keep your model stable. Whenever a new release introduces changes in your dataset model, make sure to communicate in advanced those changes, at least one release before. [suggest release tools]

* **7 Test and validate your dataset to ensure the new version will not break!** As a data provider, you are expected to regularly produce new versions of your data. Your data consumers will typically have established infrastructures making use of your data (e.g., annotation pipelines). They will not be happy if the latest version of the data includes changes which break their systems. A set of queries and the expected results should be provided to minimise such an impact on your users systems. When you extend your dataset, always make sure that the original use-cases are still supported: your user-base will center around these use-cases! You do not want to break your users' production pipelines and lose consumers, do you? Also, you should validate RDF files to ensure the users use it without getting errors** Before releasing publicly your RDF data, make sure it passed your tests so that users don't get angry by discovering inconsistent RDF. Validation should not only involve syntactical checks but also semantic checks.

* **8 Define the scope of your dataset and the use-cases it should support** Data consumers expect a description of the scope and coverage of your data, it should be explicitly stated which domain and subdomains your data relates to. Use-cases complement such description and make the scope even clearer. [give examples of scopes and use cases]

* **9 Provide a license and a way to cite your resource** It has to be clear how your data could be used . Also, you might be interested in getting recognition about your work, so a way to cite it will be great to have (either a publication, url in sourceforge, GitHub supported DOI, etc.)

* **10 Have a strategy for long-term sustainability** Nothing is more annoying than a valuable dataset (or SPARQL endpoint) that is no longer maintained, but which is used in a variety of applications and tools. When you publish a dataset, you should consider early on what will happen a few years down the line when you are busy with other projects, have moved to a new job as tenured professor or in industry, etc.

- Option 1: get long-term funding for the resource which allows hiring staff for fixing problems and curating data.

- Option 2: In the absence of long-term funding: make your dataset a community resource EARLY ON; build a community around the idea that the data is created by the community, for the community, and that you are "stewarding" the data for the community. Release the code you developed around the resource early on. Pointer: Bio2RDF

- Option 3: Provide ideas and incentives to institutes and/or industry to start hosting RDF stores and
SPARQL endpoints for public biomedical data as a free software managed service. This actually is plumbing and should not be managed by academic research groups.

* **11 allow your data to be converted in other formats** Not everybody and every application can/wants to handle RDF. Set up converters (through SPARQL?) to make your data available in other formats. Note: This rule is hardly the responsibility of data providers. SPARQL (a.o.) provide XML which can be transformed into 'anything'.

* **12 Publish your data as RDF in a public container, preferably with a SPARQL end point**

* **13 Always use existing URI identifiers for (non-internal) linked data**

* **14 Re-use existing ontologies and provide an RDF schema for download**

* **15 Use translators such as SADI and parsers to convert live and existing data to RDF**

* **16 Put parsers and unit test into public repositorise and abide by the [small tools manifesto]**(https://github.com/pjotrp/bioinformatics) 

* **17 When you have SPARQL make it available through VoID service descriptions (SD)**

* **18 Provide examples of use on a public website**

* **19 Provide persistent and derefenceable URIs**

* **21 Provide a way to cite your resource through a digital object identifier (DOI)**

* **22 Use shared reference ontologies where possible**

* **23 Maintain release cycle with source**

* **24 Maintain stable identifiers for the same entities over time**

* **25 Minimise blank nodes** <- too technical

* **26 Documentation and examples are critical**

* **27 Do not reinvent the wheel (or original)** Creating new URI’s should be prevented. Instead, link to other sources. This will not only lead to lowered redundancy (and thus better performance) within the databases, but will also follow the general thought of RDF: linking data-sources together.

* **28 Be clear and understandable** Provide a fully-covered schema and textual description of your data. Keep in mind that not all users are RDF-gurus (yet): do not overcomplicate! Keep an up-to-date log of (planned) updates and/or changes.

* **29 Keep it alive** There is nothing worse then finding out that the data you want to use is outdated. Maintain and regularly update your RDF-data appropriately.

* **30 Have a nice end** While most of the work will/should be done via the terminal, practice shows that a working web-based (SPARQL-)interface has value. Combine this with (D3-based) interactive graph-visualisation and RDF-conversion for optimal use.

* **31 Publish or perish** Like any other resource or result: publish it! Provide users of your data with clear citing instructions.

* **32 Show and tell** Provide users usage-examples in order to let them fully take advantage of your data.

* **33 Keep it open** Use open-source licences and repositories for both the data and the accompanying software and text.


***



#More ideas and thoughts#

JM: So these articles are intended for a general audience but specific to the topic in hand. Anything which can generally apply such as get funding to keep it going or don't let the API go down are out of scope/na for the article; this applies to all resources (even if sparql endpoints are one of the worst offenders). 

LJGC: Not sure about rule 7. This is not particular for RDF data publication but for any data publication. It actually comes before publishing, when you are designing you data model. JB: not sure about rule 7 either due to practical reasons -- how would you test & validate a dataset? Check RDF syntax (note that Turtle, N-triples and N-quads have subtle differences)? Checking a data model (should be done before publishing, as LJGC noted)? The latter is particularly tricky (Bio2RDF pushes corrections occasionally, i.e. would it fail #7? PubChemRDF required talking to Evan about validity, because I could swear there was an error, but it turned out to be a deliberate design choice -- how would that be dealt with #7?)

* provide a VoID dataset description 
 -> see HCLS profile
* make your scripts open source and free for others to modify and improve
 -> see Bio2RDF
  * this seems to be focused on a rather narrow use-case; who publishes scripts behind a database?
-> nobody

* include the following rdf:type, rdfs:labels, rdfs:comment, owl:versionInfo, terms:license, ...

* Follow the "Linked Data Principles" (see http://tomheath.com/papers/bizer-heath-berners-lee-ijswis-linked-data.pdf). The next three can be covered by those principles:
** use persistent URIs 
** provide dereferenceable URIs
** Rule 4 would also be part of these principles

* michel thoughts: https://docs.google.com/document/d/1YgQabYiZio1RB2wxEvMlV8gXY9dxZ5C6LHzqFM-pxts/edit

* consider use of URIs, blank nodes, or UUID

* **Provide a way to obtain a subset (subgraph) of RDF triples.** UniProt provides a away to export the subset by searching with a Keyword (like TaxID=9606) in RDF format. Sometime released whole RDF files are too large to handle in personal computer.

* about Rule 1 above:

  * this would be an ontology and could (should?) be published in OWL? -- RH
  * once the data author builds an owl file, showing the scheme can be easily such as using http://www.essepuntato.it/lode/ etc. -- YY

* Bio-databases often have a colon-separated ID system like {NAMESPACE}:{CODE}, cf pmid:1234567. Such IDs are sometime included as <code>\<pmid:1234567\></code> in Turtle formatted RDF file by using ad-hoc scripts, then we got errors to process it in RDF stores.
* there are two components to this rule: one is about URIs for entities, the other for URIs for predicates/relations

* More on Rule #1

I think Rule #1 one should be: Publish all relevant data and analysis results as RDF. Raw binary data should be uploaded in public repositories and referenced in RDF. The RDF schema should be provided to make
use of this data easier for others. Tools like SADI can be used to convert live information to RDF (Pjotr Prins).

If rule 1 refers to ontologies, it should mention reusing already existing ontologies/schemes/vocabularies for enhancing interoperability (Mikel Egaña Aranguren).

* More on Rule #2

The problem with a SPARLQ endpoint is that the underlying architecture is notoriously flaky. Current tools used in academia lead to hung and crashing systems when graph-walks run out of RAM (for example). Note the E-mail sent by Michel today. Until we have either better FOSS SPARQL solutions, or we start using real managed and monitored services I think we can not suggest that *everyone* hosts a SPARQL end point. I, for one, won't do that (Pjotr Prins). JB, adding to Pjotr's comment: it might also be unaffordable to provide a SPARQL endpoint -- using a public data dump s.a. figshare might be a cheap and no-maintenance alternative.

SPARQL endpoints for "Big Data" scale datasets have certainly performance problems, and not all the labs have the budget to buy the necessary hardware for providing SPARQL endpoints with reasonable up-times. Two alternatives to "normal" SPARQL endpoints can be mentioned within this rule (Mikel Egaña Aranguren):
- Using SADI to encapsulate the access to the triple store, as the OpenLifeData2SADI project does for Bio2RDF (https://github.com/wilkinsonlab/OpenLifeData2SADI). 
- Using Linked Data Fragments (LDF) to "move the burden to the client" (http://linkeddatafragments.org/).

I completely agree with the scalability issue, and see an additional good practice which helps solve it. "Think about / try to anticipate user queries and enable sensible sub queries to reduce load on the system" (jdeligt)

* More on Rule #3

Documenting SPARQL queries defeats the purpose of the semantic web. If you ask people to do this NO ONE will publish RDF. Also in rule #1 we ask a schema. RDF allows for data and schema discovery, that is one of the major selling points. So let's not have people do double work. A few examples is fine (of course), but it should never be a requirement. Actually I think an RDF schema is also optional, but that is me, you can ignore that (pjotrp).

* More on Rule #4

Ontologies allow for remapping identifiers. I think it is fine to use your own internal identifiers and afterwards map them to match outside resources (pjotrp).

Also, if you are going to create your own identifiers, how about using identifiers.org (or similar)? (Mikel Egaña Aranguren)

* More on Rule #5 and #6

I think these two rules are somewhat contrived and look more like software development rules. Not saying they should not be rules, but we should rethink it in terms of the data provider, rather than the data-consumer (pjotrp).

--> indeed, rules shouldn't be that technical but strategic

* More on Rule #6 

In research reproducibility is key. I think this could be part of rule 6, i.e.; Always ensure that old versioned graphs remain available to ensure reproducibility (jdeligt).

--> true!

***
Great initiative! Personally, I think there's some merit in keeping the rules from being purely about software/datasource-development. This will enlarge the target-group (i.e. a little bit less CS, a little bit more life science).

Robin's list:

1. Do not reinvent the wheel (or original): Creating new URI’s should be prevented. Instead, link to other sources. This will not only lead to lowered redundancy (and thus better performance) within the databases, but will also follow the general thought of RDF: linking data-sources together.

1. Be clear and understandable: _Provide a fully-covered schema and textual description of your data. Keep in mind that not all users are RDF-gurus (yet): do not overcomplicate! Keep an up-to-date log of (planned) updates and/or changes._

1. Keep it alive: _There is nothing worse then finding out that the data you want to use is outdated. Maintain and regularly update your RDF-data appropriately._

1. Have a nice end: _While most of the work will/should be done via the terminal, practice shows that a working web-based (SPARQL-)interface has value. Combine this with (D3-based) interactive graph-visualisation and RDF-conversion for optimal use._

1. Publish or perish: _Like any other resource or result: publish it! Provide users of your data with clear citing instructions._

1. Show and tell: _Provide users usage-examples in order to let them fully take advantage of your data._

1. Keep it open: _Use open-source licences and repositories for both the data and the accompanying software and text._
***
JM, SJ:

1. Use shared reference ontologies where possible

2. Maintain release cycle with source

3. Maintain stable identifiers for the same entities over time

4. Minimise blank nodes

5. Documentation and examples are critical


----------------------------------
Yasset's ideas:

    In the introduction is important to highlight why do we need this ten rules. Possible citations to errors in data integration, bad example of RDF databases.  

 -> Rule 1. Design of Schema is not commented, scalability, redundancy, performance can be really good topics to also comment. Comment about target users and uses cases and its relation with the data schema.

 -> Rule 2. Set-up your own SPARQL endpoint or look for public end-points, integration with other resources.

 -> Rule 4. Services for mapping identifiers (should be good to cite some of them) for example UniProt id map 
    services. My point is also that you should provide a way to solve a problem or a reference. For example (http://nar.oxfordjournals.org/content/40/W1/W276)    is really useful for Protein identifier resolution. 

 -> Rule 5-6. Should be merge in an strong Rule and you will get more space for another one.

 -> Rule 7. Should be moved close to rule 1. Rule one & 7 share lot of ideas, I think you you highlight firstly 
    target audience, uses cases. (rule 1). Then you should talk about schema and related things (rule 2).  

 Missing points in the rules are:
 
 -> the ontologies: which ontology we should use, relation between ontologies, tools. 

 -> Get the right tool: It would be interesting to cite tools that are stable, for schema validation, SPARQL query 
    design, etc. (http://www.ploscompbiol.org/article/fetchObject.action?uri=info%3Adoi%2F10.1371%2Fjournal.pcbi.1003833&representation=PDF)

 ->  One example (http://www.ploscollections.org/article/fetchObject.action?uri=info%3Adoi%2F10.1371%2Fjournal.pcbi.1003285&representation=PDF) 

***
A couple of points by Marco Brandizi, EBI-EMBL (brandizi _a_t ebi_ ac uk)

**Aim at offering production-level Linked Data**
  
Although things are changing, the semantic web is still perceived as related to academia and not mature enough for ‘real’, widely used applications, whether this is for providing public services or in the commercial domain. While unfortunately this is still partially true [http://link.springer.com/chapter/10.1007/978-3-642-41338-4_18], it is definitely possible to offer quality services about linked data.

In addition to keep testing quality and consistency of data themselves (see point 7), ensure you have efficient-enough SPARQL endpoints with an high percentage of uptime. As it is common for web applications, both performance and availability can be improved by redundant architectures, such as cluster or cloud systems. Service availability can be monitored with well-established web monitoring tools, such as Nagios [http://www.nagios.org/], or Zabbix [http://www.zabbix.com/]. Such tools can be specifically configured to check the results returned by SPARQL ASK queries, so that it is possible to monitor data integrity as well, which is particularly important after data updates. 

In our experience, triple store servers and web applications for linked data tend to have memory leaks and software crashes more often than other types of service applications. For that reason, it is important to have automatic procedures in place that promptly restart dead and hung-up servers. You should also notice that one cause of these problems is the flexibility that SPARQL gives to potentially many users of your services. In fact, complex queries, or queries returning a big amount of results can challenge endpoints and working with your triple store’s configuration, to introduce limits on what the end user can do and how much data he or she can get back from a query might be a reasonable strategy to protect your services. That is particularly relevant to the life science domain, which often involves big and complex data sets, both at instance and ontology class levels [http://link.springer.com/chapter/10.1007/978-3-642-35173-0_12].


**Engage the community**

In most cases, life science linked data are interesting to a varied community of users and potential users, which includes software developers, bioinformaticians, and providers of related data sets. Collaborating with such community before publishing your data greatly help in defining highly sought-after use cases and best ways to model the data. Keeping to engage with them after publication allows for your data to have maximal visibility and be credited for their usefulness in development of applications, as well as research and data analysis activities. All of this, in turn, inspires improvements and extensions, closing a positive feedback loop, which everyone can benefit from. Needless to say, that is also a good strategy to pursue funding opportunities and keeping your linked data sets thriving. In addition to traditional dissemination activities, hackathons[http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4255748/, http://www.biomedcentral.com/content/pdf/2041-1480-5-5.pdf, http://link.springer.com/article/10.1186/2041-1480-4-6], interactive workshops[http://tinyurl.com/m3pe58p] and interest groups are examples of how such engagement can happen.


#References#

- **The RDF foundry: call for an initiative to build enhanced RDF resources for biological data integration** DOI: 10.1145/1988688.1988757 Conference: Proceedings of the International Conference on Web Intelligence, Mining and Semantics, WIMS 2011, Sogndal, Norway, May 25 - 27, 2011

- **Best Practice Recipes for Publishing RDF Vocabularies** W3C Working Group Note 28 August 2008.

- **Linked Data: Evolving the Web into a Global Data Space (1st edition)**. Synthesis Lectures on the Semantic Web: Theory and Technology, 1:1, 1-136. Morgan & Claypool.

- Schultheiss SJ (2011) **Ten Simple Rules for Providing a Scientific Web Resource.** PLoS Comput Biol 7(5): e1001126. doi:10.1371/journal.pcbi.1001126

- the UniProt Consortium. (2013). **Update on activities at the Universal Protein Resource (UniProt) in 2013.** Nucleic Acids Research 41(D1): D43-D47. (URL http://nar.oxfordjournals.org/content/41/D1/D43.full)

- Leigh Dodds and Ian Davis. **Linked Data Patterns**. (URL http://patterns.dataincubator.org)

***