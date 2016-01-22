## API design
The API is based on [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)ful 
principles - It has resource-oriented endpoints with a predictable behavior, uses appropriate HTTP 
verbs for each action, and uses HTTP response codes to indicate API errors. 

Access to the API is over HTTPS only. All data is sent and received as JSON.

## Authentication
*In progress*


## Versions
The current version of the API is v2. Rover uses namespace versioning which means that all
resources are prepended with a /:version/ path.

## Response format

The response format of the API is inspired by [json:api](http://jsonapi.org)

### List view
Request

```http
GET https://{domain}/v2/tags
```
    
Response
```http
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS
```
```json
{
    "meta": {
        "count": 215
    },
    "data": [
        {
            "id": "014c73f2-e430-427b-950e-c6879d0cbdee",
            "site": "7681d1b7-64f6-4947-8e6c-90f0f15818fb",
            "name": "Entertainment",
            "slug": "entertainment",
            "metadata": {
                "featured": true
            },
            "status": 3,
            "display_type": "3d8bf20f-59fa-4d0a-8d75-46d66e1d0dbc",
            "tag_type": "ebb28c67-8b0d-4824-8825-9557ca96c7cc"
        },
        {
            "id": "02129898-8f9b-4b1e-991b-f0f44ab2fd1c",
            "site": "7681d1b7-64f6-4947-8e6c-90f0f15818fb",
            "name": "News",
            "slug": "news",
            "metadata": {},
            "status": 3,
            "display_type": "3d8bf20f-59fa-4d0a-8d75-46d66e1d0dbc",
            "tag_type": "ebb28c67-8b0d-4824-8825-9557ca96c7cc"
        },
        ...
    ],
    "links": {
        "prev": null,
        "next": "http://server.com/v2/tags?page=2"
    }
}
```

The response contains the following objects:

Object | Description 
------ | -----------
**data** | the resource collection
**links** | the links to previous and next page in the [pagination](user-guide.md#pagination)
**meta** | response metadata, currently contains total resource count for the request


### Detail view
Request

```http
GET https://{domain}/v2/tags/014c73f2-e430-427b-950e-c6879d0cbdee
```
    
Response
    
```http
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
``` 
```json
{
    "data": {
        "id": 014c73f2-e430-427b-950e-c6879d0cbdee,
        "site": "7681d1b7-64f6-4947-8e6c-90f0f15818fb",
        "name": "News",
        "slug": "news",
        "metadata": {},
        "status": 2,
        "display_type": "3d8bf20f-59fa-4d0a-8d75-46d66e1d0dbc",
        "tag_type": "ebb28c67-8b0d-4824-8825-9557ca96c7cc"
    }
}
```

The response encapsulates the resource in a **data** object


## Errors
Error responses are encapsulated in an **errors** array and provide various amount of information
based on error type

### Examples

Requested resource not found

```json
{
    "errors": [
        {
            "status": "404",
            "title": "Not found."
        }
    ]
}
```

Required fields missing on resource creation

```json
{
    "errors": [
        {
            "status": "400",
            "source": "site_id",
            "detail": "This field is required."
        },
        {
            "status": "400",
            "source": "name",
            "detail": "This field is required."
        },
        {
            "status": "400",
            "source": "slug",
            "detail": "This field is required."
        }
    ]
}
```

## Dates
All dates are formatted according to [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)


## Publication status
Some resources have a status field that denotes their state in the publication workflow:

Id | Status
-- | ------ 
**1** | Draft
**2** | Scheduled
**3** | Published
**4** | Deleted

The available statuses can be retrieved from the [Statuses](content-resources.md#statuses) endpoint


## Source type
Source resources can have the following types:

Id | Type
-- | ------ 
**1** | Generic
**2** | Image


## Pagination
Rover uses page based pagination. It supports the following parameters:

Parameter | Description | Default
--------- | ----------- | -------
**page** | result page to return | 1 (implicit)
**page_size** | results per page | 100 (max: 500)

Example

```http
GET https://{domain}/v2/content?page=3&page_size=10
```

By usings the **prev** and **next** objects in the **links** section of the response the client
can traverse between pages in a simple way.


## Sorting
Resource collection results can be sorted via a `sort` paramater. Sorting is ascending by default.
To sort descendingly, prefix the field with a `-` (hyphen).

Parameter | Description 
--------- | -----------
*sort*    | field(s) to sort by

### Examples

Sort by `id`, ascending
```http
GET https://{domain}/v2/content?sort=id
```

Sort by `id`, descending
```http
GET https://{domain}/v2/content?sort=-id
```

Sort by `id`, ascending and `title`, descending
```http
GET https://{domain}/v2/content?sort=id,-title
```


## Filtering
Resource collections can be filtered with a number of different filters.

**Note:** Attempting to filter on a non-existent field will return a 400.

Filter | Description | Example
------ | ----------- | -------
**=** | Exact match between param and value | param=value
**:not** | Param does not match value | param:not=value
**:like** | Partial  match between param and value | param:like=value
**:not-like** | Param does not partially match value | param:not-like=value
**:in** | Param matches any of the supplied values | param:in=value1,value2,value3
**:not-in** | Param does not match any of the supplied values | param:not-in=value1,value2,value3
**:null** | Param is or is not null. Only accepts `true` or `false`. | param:null=true *or* param:null=false
**:gt**	| Param is greater than value | param:gt=value
**:gte** | Param is greater than or equal to value | param:gt=value
**:lt**	| Param is less than value | param:lt=value
**:lte** | Param is less than or equal to value | param:lte=value
**:between** | Param is between the two supplied values | param:between=value1,value2

Example

```http
GET https://{domain}/v2/content?title:like=beach&publish_from:gt=2015-01-15
```

### Metadata filtering
Only the equality filters (`=` and `:not`) work when filtering on `metadata` or `metadata_schema` 
fields.

`metadata` and `metadata_schema` are traversed using dot notation.    
E.g: `?metadata.foo.bar.baz=quux`


## Response shaping
Rover provides a DSL for shaping the content of the response for list and detail views. 

**Note:** Only the `data` object is affected.

* Order sensitive
* Embeddable via square brackets
* Can be lists of selector strings
* Are passed in using the fields parameter


Sel | Description
--- | -----------
+ | Denotes inclusion, it is implied if missing
- | Denotes exclusion
* | Wildcard - will match everything
[ ] | Allow grouping of selectors
. | A separator to denote a level change
, | Separates a list of values
.. | Denotes a range (ie [0..5])

###Examples

Return all items with all fields except the body field
```http
fields=*.-body
```

Return all items with all fields except the field called '-body'
```http
fields=*.--body
```
 
Return only the body of the second item (0 based index)
```http
fields=1.body
```

Return all fields, but only the first 5 items
```http
fields=[0..4]   or   items.[0,1,2,3,4]
```

Return all items, all fields, but within the media field select only the media that is of type 
image or file
```http
fields=*.[*,media.*.[type.[image,file].*]]
```

Return only the body and tags from all items (the *), but only slug field of the first, second, 
and third tag (0 based index)
```http
fields=*.body,tags.[0,1,2].[slug]
```
