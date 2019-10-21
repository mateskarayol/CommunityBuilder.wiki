##  What is wikidata ?

Wikidata is a central storage of structured data items. It is a free, collaborative, multilingual platform. It has connections with other databases. 

### Structure of wikidata
Wikidata is consisting of items and statements.

Item is consisting of label and description. Items are uniquely identified by Q + (numbers)  ie : Q12
Statement is consisting of property and value. Statements are uniquely identified as P + ( number) ie : P34

### How to use Wikidata ?

Wikidata could be get via Wikidata query and also could be get independendtly via Wikidata/Wikibase API. 
The API allows querying, adding and editin information on wikidata.

There are so many different tools  in order to work with wikidata like in the page : https://www.wikidata.org/wiki/Wikidata:Tools/For_programmers

Wikidataquery provides an interface to reac the wikidata also. 

wiki query link : https://query.wikidata.org/

### Sample Query

    --Humans without children
    SELECT ?human ?humanLabel 
    WHERE
    {
     ?human wdt:P31 wd:Q5 .         #find humans
     ?human p:P40 ?childStatement . #with at least one P40 (child) statement
     ?childStatement rdf:type wdno:P40 .   #where the P40 (child) statement is defined to be "no value"
     SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en" . }
    }


### Sample Response

    [{"human":"http://www.wikidata.org/entity/Q5928","humanLabel":"Jimi Hendrix"}, 
    {"human":"http://www.wikidata.org/entity/Q41418","humanLabel":"Petras Jonaitis Mangirdaitis"}, 
    {"human":"http://www.wikidata.org/entity/Q47899","humanLabel":"Paris Hilton"}, 
    {"human":"http://www.wikidata.org/entity/Q81833","humanLabel":"I. Alfo },...]


In wikidata query, api provides backend or front end code blocks also in different languages in the code button of the response tab. 
 