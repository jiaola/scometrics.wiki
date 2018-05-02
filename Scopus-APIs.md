## Scopus Search API

This API can be used to extract documents based on a query. The maximum number of results is 5,000. Therefore, if the query returns more than 5,000 results, then not all documents can be retrieved. 

For example, if use this query: `query=af-id(60005248)`, and `date=2017`, which searches for all JHU published documents in 2017, it finds 6917 documents. In order to get all documents, we need to revise the query to make the results less than 5,000. We can use the following two queries to get all documents: `query=af-id(60005248) AND subjarea(MEDI)` (3,687 documents), and `query=af-id(60005248) AND NOT subjarea(MEDI)` (3,230 documents). 