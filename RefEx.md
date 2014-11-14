## Overview of resources

RefEx (Reference Gene Expression database in DBCLS) [[http://refex.dbcls.jp/index.php?lang=en]]

Developed RDF data are

* RefEx ontology
* RefEx Fantom5 Sample RDF (Human): 51,431,421 triples
* RefEx Fantom5 Expression RDF (Human): 51,431,421 triples


RefExSample example
```
refexs:RES00000006
    refexo:age "57"^^obo:UO_0000036 ;
    refexo:biosample bs:SAMD00005659 ;
    refexo:fantomSample <http://fantom.gsc.riken.jp/5/sstar/FF:10789-110H6> ;
    refexo:originalDescription "TPM (tags per million) of acute myeloid leukemia (FAB M0) cell line:Kasumi-3.CNhs13241.10789-110H6" ;
    refexo:refexRefinedDescription "acute myeloid leukemia (FAB M0) cell line:Kasumi-3" ;
    refexo:refexSampleCategory "00cell line" ;
    refexo:sex obo:PATO_0000384 ;
    dc:identifer "RES00000006" ;
    a refexo:RefExSample .
```


RefExEntry example
```
refex:RFX00000089       a       refexo:RefExEntry .
refex:RFX00000089       dc:identifier   "RFX00000089" .
refex:RFX00000089       rdfs:seeAlso    <http://www.ncbi.nlm.nih.gov/gene/2> .
refex:RFX00000089       refexo:refexSampe       refexs:RES00000090 .
refex:RFX00000089       refexo:expValue "2.9646523689781"^^refexo:TPM .
```

