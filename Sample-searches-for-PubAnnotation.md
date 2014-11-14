## Problem that we are trying to help with

PropBank-style frame file:

![](http://compbio.ucdenver.edu/Hunter_lab/Cohen/cornerstoneScreenShot.png)

VerbNet-style representation:

![](http://compbio.ucdenver.edu/Hunter_lab/Cohen/vnScreenShot.png)

_How can you find the linguistic patterns that should appear in the PropBank-style representation?  How can you determine empirically what kinds of constraints should appear in the VerbNet-style representation?_

Broad categories of searches:

* Single annotation layer
* Multiple annotation layers

Use cases:

* In order to create a lexical resource, discover selectional restrictions on arguments of a predicate
* In order to write a grammar, find examples of subcategorization frames

## Single annotation layer searches

Arranged in order of complexity:

Word: find all sentences containing the word "binds"

![](http://compbio.ucdenver.edu/Hunter_lab/Cohen/queryWord.png)

![](http://compbio.ucdenver.edu/Hunter_lab/Cohen/screenshot11.png)

Lemma: find all sentences containing any form of "bind"

Term: find all sentences containing a Sequence Ontology annotation

Syntax: find all compound nouns

![](http://compbio.ucdenver.edu/Hunter_lab/Cohen/queryCompoundNoun.png)

![](http://compbio.ucdenver.edu/Hunter_lab/Cohen/screenshot3.png)

Syntax: find all sentences or phrases containing a VP dominating two NPs


## Multiple annotation layer searches

Word + term: find all sentences containing "binds" followed by a Sequence Ontology annotation

Example: NCBI Taxonomy within a noun phrase

![](http://compbio.ucdenver.edu/Hunter_lab/Cohen/queryOrganismWithinNP.png)

Lemma + term: find all sentences containing "promotes" followed by any ontology concept

![](http://compbio.ucdenver.edu/Hunter_lab/Cohen/queryPromotesConcept.png)

![](http://compbio.ucdenver.edu/Hunter_lab/Cohen/screenshot12.png)

Syntax + term: find all VPs dominating any term

Syntax + term: find all VPs in which an argument of the verb is a term

