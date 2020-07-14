Requests to collections could return a large number of results, so to maintain performance the hub2 API returns this kind of data in pages. This allows clients to request data at a rate which is appropriate, and avoids the client or server from being overwhelmed by very large collections of resources. It's useful for the client to be able to obtain information about the paged results to answer questions like: "How many items are there in total?" or "Are there more pages to come?".

### Pagination Header
To provide metadata about the paged results of requests for collections, the hub2 API returns a header `X-Pagination` which contains a JSON model describing the pagination of the results. For example:

```
X-Pagination: {"TotalCount":3640,"TotalPages":37,"CurrentPage":3,"PageSize":100,"HasPreviousPage":true,"HasNextPage":true}
```

The model contains the following data:
* **TotalCount:** The total number of records returned by the query
* **TotalPages:** The number of pages of data returned by the query
* **CurrentPage:** The current page of results in this response
* **PageSize:** The number of records on each page of results
* **HasPreviousPage:** True if there is a previous page
* **HasNextPage:** True if there is a next page

### Links Header
In addition to the Pagination Header, the API also returns a set of links which can be used by automated clients to get the location of Next/Previous results pages (where appropriate), as well as the First and Last pages of results. For example:

```
<https://my-instance.gotechnology.online/api/TagITR?ps=100&p=2>; rel="prev",
<https://my-instance.gotechnology.online/api/TagITR?ps=100&p=4>; rel="next", 
<https://my-instance.gotechnology.online/api/TagITR?ps=100&p=1>; rel="first",
<https://my-instance.gotechnology.online/api/TagITR?ps=100&p=37>; rel="last"
```
This information might also be useful for clients dynamically generating user interfaces based on the results, and is based on [RFC 5988](https://tools.ietf.org/html/rfc5988#section-5).