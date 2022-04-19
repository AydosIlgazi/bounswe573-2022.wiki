# Research
## Git
As an active git user for last couple of years, I refreshed my memory about common git bash commands.

## Wikidata
Wikidata is a free database which has api for queries.

First, I have used an example query to understand *SPARQL* language.

```SPARQL
#Movies released in 2017
SELECT DISTINCT ?item ?itemLabel WHERE {
  ?item wdt:P31 wd:Q11424.
  ?item wdt:P577 ?pubdate.
  FILTER((?pubdate >= "2017-01-01T00:00:00Z"^^xsd:dateTime) && (?pubdate <= "2017-12-31T00:00:00Z"^^xsd:dateTime))
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```

I worked on this query to get the count of the movies that are released in 2022.


```SPARQL
SELECT (COUNT(*) AS ?count)
WHERE {
  SELECT DISTINCT ?item ?itemLabel WHERE {
  ?item wdt:P31 wd:Q11424.
  ?item wdt:P577 ?pubdate.
  FILTER((?pubdate >= "2022-01-01T00:00:00Z"^^xsd:dateTime) && (?pubdate <= "2022-12-31T00:00:00Z"^^xsd:dateTime))
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
}
```
Which results with the following.

| Count |
|:-------:|
| 484   |


I created an example item in the wikidata which is our course. This item is added to the course item(*Q600134*) as an instance of. 

[SWE573 Item](https://www.wikidata.org/wiki/Q111108286)


It is possible to see SWE573 item with this query.

```SPARQL
SELECT ?item ?itemLabel 
WHERE 
{
  ?item wdt:P31 wd:Q600134. 
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". } 
}
```