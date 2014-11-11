We are trying to model text annotations using the OpenAnnotation model.
Thanks to Michel Dumontier and Jin-Dong Kim for help.

This work builds on work begun (and not finished!) at BioHackathon 2013. [https://github.com/dbcls/bh13/wiki/Annotation-data-model](https://github.com/dbcls/bh13/wiki/Annotation-data-model)

Original annotations we are trying to model, in JSON:

`{"id":"T13","span":{"begin":1304,"end":1309},"obj":"Protein"}`

`{"id":"E1","span":{"begin":1324,"end":1333},"obj":"Positive_regulation"}`

`{"id":"R10","pred":"themeOf","subj":"T13","obj":"E1"}`

(code block insertion not working for me, will update later.)

Basic idea: use named graphs for the "content" of text annotations and associate to specific spans of text as defined by the OpenAnnotation model. 