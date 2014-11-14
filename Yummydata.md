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
![BH14 YummyData project](https://www.evernote.com/shard/s8/sh/73b1bc9f-1811-4020-b058-418e8042e94a/2e81b846260fb74a/res/683a41b3-37a1-45d9-b2d0-f575709bf992/IMG_2758.JPGresizeSmall&width=832)

![YummyData Deployment Plan](https://www.evernote.com/shard/s8/sh/49d6c4b3-8337-48ce-a4e1-31f0c5d944b5/b361d3e6de0913a9/res/3d3e6654-59c3-4eb1-89a9-0c5dbe1c7def/IMG_2768.JPG?resizeSmall&width=832)

#Code review
status end bh13:
- using maven
- backend using scala and jena-fuseki
- frontend using php (sparqllib.php) and javascript (sgvizler/d3)
=> bh14: replace/add visualization of monitoring results with d3sparql? // replace cron jobs with quartz?

# Webpage, doc and source code
* [Git](https://github.com/sgtp/yummydata)
* documentation: http://ceur-ws.org/Vol-952/paper_44.pdf (date: bh12 or bh13?)
* ??? re-use www.yummydata.org (down as of 2014-11-11) - restarted by Andrea on 2014-11-12, see http://yummydata.org/test/
* temporary webpage setup on openshift: http://test-yummydata.rhcloud.com/
* test/devel webpage setup at DBCLS: http://tm.dbcls.jp/yummydata/