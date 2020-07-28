The hub2 API is based on the REST (REpresentational State Transfer) architectural style, and aims to provide a consistent, reliable and easy to use interface to allow other software to interact with hub2. Each data type supported by the API is associated with a unique URI, which Creates, Reads, Updates or Deletes data depending on the HTTP Method used by the request.

### URI Formats
There are generally two types of URI: Those that refer to a collection (e.g. `/api/Discipline`), and those that refer to an individual record (e.g. `/api/Discipline/E`). URIs which refer to a specific record append the name of the item to the end of the URI.

### URI Encoding
Names used within the _Path_ part of the URI (anything before the `?`) should be 'double-encoded' to ensure they are handled correctly by the API. This is mainly a requirement where characters such as slashes are used in the name of a record. For example to `GET` a Discipline called "Disc A/B", the request should be made as `/api/Discipline/Disc%2520A%252FB`. Values used in the _Query_ part of the URI only need to be 'single-encoded'.

### HTTP Verbs
Each endpoint supports one or more HTTP verbs which are used to carry out a particular action on the resource identified by the URI.

* **GET** - Reads a record, or a collection of records
* **POST** - Creates a record
* **PATCH** - Updates a record
* **PUT** - Replaces a record
* **DELETE** - Deletes a record

To learn more about each type of action supported by the API, see the following links:

* [Getting Resources](Getting-Resources)
* [Creating Resources](Creating-Resources)
* [Updating Resources](Updating-Resources)
* [Deleting Resources](Deleting-Resources)

Some other kinds of actions are possible on certain resources:

* [Working with Attachments](Working-with-Attachments)
