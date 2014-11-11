We are trying to model text annotations using the OpenAnnotation model.
Thanks to Michel Dumontier and Jin-Dong Kim for help.

Original annotations we are trying to model, in JSON:

`{"id":"T13","span":{"begin":1304,"end":1309},"obj":"Protein"}`

`{"id":"E1","span":{"begin":1324,"end":1333},"obj":"Positive_regulation"}`

`{"id":"R10","pred":"themeOf","subj":"T13","obj":"E1"}`

(code block insertion not working for me, will update later.)

Basic idea: use named graphs for the "content" of text annotations and associate to specific spans of text as defined by the OpenAnnotation model. One teaser:

> <PubMed-1134658-0-E1> {
>  <PubMed-1134658-0-SR2> sio:refers-to <R10> . # Should this be some other relation? denotes? sio:represents? introduces?
>  <R10> a genia:Positive_regulation .
>  <PubMed-1134658-0-T13> genia:themeOf <R10>  .
> }