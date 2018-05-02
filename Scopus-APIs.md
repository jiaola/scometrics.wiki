## Scopus Search API

This API can be used to extract documents based on a query. The maximum number of results is 5,000. Therefore, if the query returns more than 5,000 results, then not all documents can be retrieved. 

For example, in order to retrieve all publications by JHU researchers in 2017, we may use this query: `query=af-id(60005248)`, and `date=2017`. It finds 6917 documents. However, we can't retrieve all of them since it's more than 5,000. Revisions need to be made to the query to split the results into 2 smaller sets. For JHU results, subject term `MEDI` is a good way to split the results almost evenly, since it has a very strong medical school: `query=af-id(60005248) AND subjarea(MEDI)` (3,687 documents), and `query=af-id(60005248) AND NOT subjarea(MEDI)` (3,230 documents). 

_Note: [the `PUBYEAR` field in the search query](https://dev.elsevier.com/tips/ScopusSearchTips.htm) doesn't work. For example, the following query retrieves 0 results: `af-id(60005248) AND pubyear=2018`_