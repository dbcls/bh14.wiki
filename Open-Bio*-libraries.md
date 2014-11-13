Miscellaneous work on Open Bioinformatics Libraries, including:

* BioRuby
  * BioRuby 1.5 release
    * Resolving issues and pull requests on https://github.com/bioruby/bioruby/
      * Pull Request #96 by Joachim is split into a new Biogem plugin bio-location-rdfize. http://rubygems.org/gems/bio-location-rdfize
      * Resolved https://github.com/bioruby/bioruby/pull/77 and https://github.com/bioruby/bioruby/issues/43
      * Resolved https://github.com/bioruby/bioruby/issues/75
    * Testing with Ruby 1.8.7, 1.9.3, 2.0.0, 2.1, trunk (2.2)
  * BioRuby objects from/to RDF conversion
* Biopython issues/pull-requests:
  * Done:
    * GitHub issue tracker triage (e.g. closing already resolved issues)
    * Cope with UniProt format changes https://github.com/biopython/biopython/issues/369
    * CodonAlign updates https://github.com/biopython/biopython/pull/417
    * KEGG REST API https://github.com/biopython/biopython/pull/152
    * Fixed dead link https://github.com/biopython/biopython/issues/404
    * reStructuredText docstrings https://github.com/biopython/biopython/pull/376
    * PEP8 style conformance https://github.com/biopython/biopython/pull/414 https://github.com/biopython/biopython/pull/415 https://github.com/biopython/biopython/pull/417 https://github.com/biopython/biopython/pull/420 https://github.com/biopython/biopython/pull/422 https://github.com/biopython/biopython/pull/423 (etc?)
    * BLAST+ wrapper update https://github.com/biopython/biopython/pull/328
    * BioSQL fix for mysql-connector-python v2 https://github.com/biopython/biopython/issues/370
    * Relative paths in sequence indexes https://github.com/biopython/biopython/pull/381
    * Split LaTeX file for Tutorial https://github.com/biopython/biopython/pull/419
    * MedLine parser fix for MESH terms https://github.com/biopython/biopython/issues/286
  * Reviewed but not resolved:
    * Restriction Enzyme rewrite https://github.com/biopython/biopython/pull/268
    * NCBI Entrez elink https://github.com/biopython/biopython/issues/361
  * In progress or planned:
    * FALDO RDF from locations https://github.com/biopython/biopython/pull/346
    * Merging pure Python SAM/BAM branch https://github.com/peterjc/biopython/tree/SamBam2014a