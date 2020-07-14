To read resources from the hub2 API, use the HTTP `GET` Method. Most data types within the API support at least two different types of `GET` resource: 

* For collections, e.g. `/api/Discipline`
* For single records, e.g. `/api/Discipline/E`

## Getting Single Records
To find individual items, the name is appended to the collection name.

### Example - Getting a Discipline by Name
**Request**
```
GET https://my-instance.gotechnology.online/api/Discipline/E
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
Accept: application/json
X-GoTechnology-Level: dcf8dfb9-731f-4b35-b51a-1813d76bd54e
```

**Response**
```
{
    "ID": "fdc40c24-4f7e-e111-b98d-b8ac6f902a05",
    "Name": "E",
    "Description": "Electrical"
}
```

### Records with multi-part names
Most data types within hub2 can be identified by a single name, however a few resources (such as Tag ITR or Secondary Handover) require more than one name to identify the record. In this case, the names are included in the URI separated by a semi-colon character (;). For example, to identify Secondary Handover "5" within the Primary Handover "Pri-XYZ":

`/api/SecondaryHandover/Pri-XYZ;5`

The Swagger documentation explains which resources have multi-part names, and how to query them.

## Getting Collections
A request to get a collection returns an array of the items within the collection. Additional query parameters are supported to allow Paging, Sorting and Filtering.

### Paging
By default, a call to the collection returns the first 20 items. To request different pages, and to change the number of records returned in each call, Paging parameters can be added to Collection queries. Up to 100 items can be returned per page, and the number of pages available will depend on the number of records found in the query.

There are two parameters used for paging:

* **p** - Page Number
* **ps** - Page Size

For example, to return Discipline _Page 4_ with _75 records per page_:

`/api/Discipline?p=4&ps=75`

To learn more about paging collection results, see the page on [Paging Metadata](Paging-Metadata)

### Sorting
You can add an Order parameter to the query to sort the records returned:

* **o** - Order

For example, to return Tag ITRs sorted by Signed Off Date (Ascending):

`/api/TagITR?o=SignedOffDate`

To sort in descending order, append `:d` to the name of the sort field. For example, to sort by ITR Name (Descending):

`/api/TagITR?o=ITRName:d`

### Filtering
Filter parameters can be added to the query to return more focused results. It's possible to filter by most of the properties of objects returned by each resource, as well as certain related properties.

For example, to return the Tag ITRs for Tags of Sub System _AL-045-502_:

`/api/TagITR?TaggedItem.TagSubSystems.SubSystem.Name:eq=AL-045-502`

There are lots of filters which can be used for each type, but it can be hard to discover them without knowledge of the data structure. The easiest way to find the supported filters for a collection, is to set up the filter on the corresponding hub2 Search page, and then copy the filter part out of the URL of the page. Since the web app uses the same API syntax to search the database, this allows you to try out the filter within the web browser before using it in the API.

For more advanced use of the Collection filters, see the page on [Filtering API Collections](Filtering-API-Collections)

***

Next topic: [Creating Resources](Creating-Resources)