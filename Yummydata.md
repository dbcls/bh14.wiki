#Context
Yummydata has been initiated at bh12. See https://github.com/dbcls/bh12/wiki/Yummy-data, https://github.com/dbcls/bh13/wiki/Yummydata

#Objective & Background
Aim: monitor [...] lifesciences sparql endpoints.
See https://github.com/dbcls/bh13/wiki/Yummydata

#People

    Andrea Splendiani (bh13)
    Yasunori Yamamoto (bh13, bh14)
    Thierry Lombardot (bh14)
    ...

#State of the art

...no sparql endpoint monitoring resource dedicated to lifesciences exist as of Nov 2014 (? sure?`to check! ?)

Existing general-purpose sparql endpoint monitoring:
- [sparqles @ okfn website](http://sparqles.okfn.org/availability) (down as of 2014-11-11) - [paper](http://vmwebsrv01.deri.ie/sites/default/files/publications/paperiswc.pdf)

#Things to do


#Code review
status end bh13:
- using maven
- backend using scala and jena-fuseki
- frontend using php (sparqllib.php) and javascript (sgvizler/d3)
=> bh14: replace vizu with d3sparql?

# Webpage, doc and source code
* [Git](https://github.com/sgtp/yummydata)
* documentation: http://ceur-ws.org/Vol-952/paper_44.pdf (date bh12 or bh13?)
* ??? re-use www.yummydata.org (down as of 2014-11-11) - restarted by Andrea on 2014-11-12, see http://yummydata.org/test/
* temporary webpage setup on openshift: http://test-yummydata.rhcloud.com/

