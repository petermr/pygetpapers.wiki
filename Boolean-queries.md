# Boolean queries

Most simple queries are often too broad (e.g. "Climate change" => 114275 hits) or too narrow ("TPS69" => 2). The normal approach is to add Boolean constraints (AND, OR, NOT). Some researchers, especially when doing systematic reviews, create complex nested combination of Boolean clauses (I've seen over a page of dense text). Most repositories support these, but it's easy to make mistakes when creating them.

To support the query-er some sites provide selectable clauses (e.g. EPMC's advanced query builder https://europepmc.org/advancesearch). Here's a typical query (try it yourself)

````
(ABSTRACT:"blood") AND (IN_EPMC:y) AND (JOURNAL:"BMJ" OR JOURNAL:"Br Med J" OR JOURNAL:"Br Med J Clin Res Ed" OR JOURNAL:"Lond J Med" OR JOURNAL:"Prov Med Surg J" OR JOURNAL:"Prov Med J Retrosp Med Sci" OR JOURNAL:"Prov Med Surg J (1840)" OR JOURNAL:"Assoc Med J") AND (PUB_TYPE:"Journal Article" OR PUB_TYPE:"article-commentary" OR PUB_TYPE:"research-article" OR PUB_TYPE:"protocol" OR PUB_TYPE:"rapid-communication" OR PUB_TYPE:"product-review")
```

But even this is limited; there is no NOT function 
  