# What is WikiData ?

Wikidata is a data source that can be read by humans and machines. This is a structured data format. Wikidata is a completely open source project.


# How to use wikidata ?

In order to use wikidata, we have to use SPARK query. It has a query page in order to read items. The query service as follows:

https://query.wikidata.org

As an example query we can use the query beside.

```sql
SELECT ?item ?itemLabel 
WHERE 
{
  ?item wdt:P31 wd:Q146.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```