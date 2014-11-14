Robert Buels

To drive my explorations in running a SPARQL endpoint on top of a relational database, I set out to build a JBrowse instance that browses genomic annotations that are stored inside a GMOD Chado database.  But not just any Chado database, this one would be published as a SPARQL endpoint, and queried by JBrowse using its SPARQL data backend (a product of the 2012 and 2013 BioHackathons).

Here is the more-or-less working technology and configuration stack I eventually arrived at:

* Tomato genome data (ITAG2.4 release)
* Loaded into a Chado schema inside PostgreSQL
* Exposed as a SPARQL endpoint using Sparqlify with this mapping configuration
* Viewed in JBrowse using this JBrowse configuration







