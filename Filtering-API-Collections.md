The hub2 API supports a filtering syntax which allows collection results to be filtered by most of the properties of each resource type as well as other related fields. 

Filters are included as query parameters to collection resources, and are composed of three parts:

1. A path selector
2. A filter type
3. One or more filter values

For example, `Name:eq=Alice` would return records where the `Name` field equals Alice.

The path selector can often use properties of other related records, and a 'dotted' syntax is used to navigate to those fields, for example a `TagITR` filter containing the path selector: `ITR.Discipline.Name` would filter on the `Name` of the `ITR Discipline`.

### Equals Filter
The most basic filter finds items where the field exactly matches the value being searched. To use the Equals filter, use the `eq` keyword

For example to find Sub Systems in the System called _AL-045_:

`/api/SubSystem?System.Name:eq=AL-045`

Multiple values can be included and should be separated by the comma (,) character. For example, to find Sub Systems in a System called either _AL-045_ or _AL-046_:

`/api/SubSystem?System.Name:eq=AL-045,AL-046`

### Contains Filter
To find records with a partial match, use the Contains filter with the keyword `con`. This will return records where the field contains that value in the data. For example,

`/api/AuthorisedPerson?Name:con=al`

would return `Authorised Persons` with the names "Alan", "Alice" and "Dougal" because these names all contain the value "al".

