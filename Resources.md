## Available operations
The following operations are available for all resource collections

### Collection operations

Method | Example path | Action
------ | --- | ------
GET | /v2/tags | Get resource collection
POST | /v2/tags | Create resource collection

### Individual resource operations

Method | Example path | Action
------ | --- | ------
GET | /v2/content/{id} | Get resource 
PUT | /v2/content/{id} | Overwrite resource
PATCH | /v2/content/{id} | Partially update resource
DELETE | /v2/content/{id} | Delete resource
HEAD | /v2/content/{id} | Check if resource exists

### Sub-collections operations
Sub-collections consist of top level resources linked to the current parent resource - like tag 
resources associated with a certain piece of content. Sub-collection operations generally
manage association between the sub-resource and the parent by passing in the sub-resource id.

Method | Example path | Action
------ | --- | ------
GET | /v2/sections/{id}/subsections | Get resource sub-collection
POST | /v2/sections/{id}/subsections | Associate sub-collection resource
DELETE | /v2/sections/{id}/subsections/{sub_resource_id} | Disassociate sub-collection resource

## Property notation

All resource properties in this section are described with the following notation:

Type | Style | Description
---- | ----- | -----------
**required property** | bold | property is required to create a resource object
property | unstyled | property is optionally writeable
*read only property* | italic | property is read only

If a property is described as Object/UUID it implies that GET requests will 
return this object nested, while write operations and their responses require the
UUID of the related object. With recursive relations, the nesting will generally only 
be one level deep, i.e. a Category parent that is nested will have it's parent
represented by an UUID.

-----

## Ad categories

```http
https://{domain}/v2/adcategories
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**title** | String | Ad category title | yes
prefix | String | Ad category prefix | yes
parent | Object/UUID | Parent ad category | no


## Brands
See the [Doorman docs](http://docs.dev.mediaos.hearst.io/doorman/resources/)


## Categories

```http
https://{domain}/v2/categories
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**site** | Object/UUID | Site object - see [Doorman docs](http://docs.dev.mediaos.hearst.io/doorman/resources/) | no
**title** | String | Category title | yes
parent | Object/UUID | Parent category | no


### Category content

```http
https://{domain}/v2/categories/{id}/content
```

Read-only listing of content resources related to a category


## Collections

```http
https://{domain}/v2/collections
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**site** | Object/UUID | Site object - see [Doorman docs](http://docs.dev.mediaos.hearst.io/doorman/resources/)| no
**status** | Integer | See [Publication status](user-guide.md#publication-status) | yes
**display_type** | Integer | [Display type](content-resources.md#display-types) id | yes
**title** | String | Collection title | yes
**slug** | String | Collection slug (unique with site) | yes
body | String | Collection body | yes
metadata | Object | Metadata is a JSON object | no
*content* | Array |  Array of associated [Content](content-resources.md#content) object ids | no
publish_from | Date | See [Dates](user-guide.md#dates) | yes
publish_to | Date | See [Dates](user-guide.md#dates) | yes


### Collection content

```http
https://{domain}/v2/collections/{id}/content
```

Read-only listing of content resources related to a collection



## Content types

```http
https://{domain}/v2/contenttypes
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**title** | String | Title | yes
metadata_schema | Object | A json-schema structure used to validate resources with content types | no


## Content

```http
https://{domain}/v2/content
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*display_id* | Integer | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**site** | Object | Site object - see [Doorman docs](http://docs.dev.mediaos.hearst.io/doorman/resources/)| yes
**status** | Integer | See [Publication status](user-guide.md#publication-status) | yes
**content_type** | Object/UUID | [Content type](content-resources.md#content-types) | no
**display_type** | Object/UUID | [Display type](content-resources.md#display-types) | no
**title** | String | Content title | yes
**slug** | String | Content slug (unique with site) | yes
**editor** | Object/UUID | User object - see [Doorman docs](http://docs.dev.mediaos.hearst.io/doorman/resources/)| no
dateline | String | Content date line, i.e. "MOUNTAIN VIEW, Calif. (sfgate.com)" | yes
body | String | Content body | yes
metadata | Object | Metadata is a JSON object | no 
publish_from | Date | See [Dates](user-guide.md#dates) | yes
publish_to | Date | See [Dates](user-guide.md#dates) | yes
display_date | Date | Used to display specific date in content | yes
legacy_id | Integer | Legacy identifier | yes
ad_category | Object/UUID | [Ad category](content-resources.md#ad-categories) | yes
sponsor | Object/UUID | [Sponsor](content-resources.md#sponsors) | yes
section | Object/UUID | [Section](content-resources.md#sections) | yes
subsection | Object/UUID | [Section](content-resources.md#sections) | yes
editorial_source | Object/UUID | [Source](content-resources.md#sources) id | yes
*authors* | Array | Array of associated Profile resources - - see [Doorman docs](http://docs.dev.mediaos.hearst.io/doorman/resources/) | no
*siblings* | Array | Array of associated Content siblings | no
*categories* | Array |  Array of associated [Category](content-resources.md#categories) resources - see [Content categories](content-resources.md#content-categories) | no
*collections* | Array | Array of associated [Collection](content-resources.md#collections) resources - see [Content collections](content-resources.md#content-collections) | no
*media* | Array |  Array of associated ContentMedia resources - see [Content media](content-resources.md#content-media) | no
*tags* | Array | Array of associated [Tag](content-resources.md#tags) resourcess - see [Content tags](content-resources.md#content-tags) | no


### Content authors

```http
https://{domain}/v2/content/{id}/authors
```

Accepts a valid doorman Profile UUID as parameter **id** for POST and DELETE operations - i.e. 
associating an author profile with a content resource.


### Content categories

```http
https://{domain}/v2/content/{id}/categories
```

Has the same properties as Category on GET methods but accepts only the category id as parameter 
**id** for POST and DELETE operations - i.e. associating a category resource with a content resource.


### Content collections

```http
https://{domain}/v2/content/{id}/collections
```

Has the same properties as Collection on GET methods, and an additional `order` property. The 
collection id as parameter **id** is accepted for POST and DELETE operations. **id** and **order**
are accepted for PUT and PATCH operations. Collection resources are associated with a content resource
via POST.


### Content siblings

```http
https://{domain}/v2/content/{id}/siblings
```

Accepts content id of related content resource as parameter 
**id** for POST and DELETE operations - i.e. associating parent content resource with another content resource.


### Content tags

```http
https://{domain}/v2/content/{id}/tags
```

Has the same properties as Tag on GET methods but accepts only the tag id as parameter 
**id** for POST and DELETE operations - i.e. associating a tag resource with a content resource.


### Content revisions

```http
GET https://{domain}/v2/content/{id}/revisions
```

Returns a list of all revisions for the content resource. Has the same property set as Content with
the addition of the following revision specific properties:

Name | Type | Description
-----| ---- | -----------
history_id | Integer | Unique revision identifier
history_date | Date | Revision timestamp


### Content media

```http
https://{domain}/v2/content/{id}/media
```

A special case - it allows for generic association between a content resource
as the parent and multiple types of media objects in order to construct slideshows with images, files and videos.

The related media objects have the same properties as Images/Files but are encapsulated
as **media_object** in a content media object that states the id and the media type of the association. 

Example

```json
{
    "id": "014c73f2-e430-427b-950e-c6879d0cbdee",
    "media_type": "image",
    "media_object": {
        "id": "3d8bf20f-59fa-4d0a-8d75-46d66e1d0dbc",
        "filename": "ducimus-occaecati-226402322.jpg",
        "path": "/blog",
        "default_title": "Get slim quick.",
        "width": 685,
        "height": 513,
        "metadata": {},
        "created_at": "2015-10-21T17:29:57.866775Z",
        "updated_at": "2015-10-21T19:50:14.970413Z"
    },
    "metadata": {},
    "order": 1,
    "created_at": "2015-10-21T17:29:57.866775Z",
    "updated_at": "2015-10-21T19:50:14.970413Z"
},
{
    "id": "ebb28c67-8b0d-4824-8825-9557ca96c7cc",
    "media_type": "file",
    "media_object": {
        "id": "7681d1b7-64f6-4947-8e6c-90f0f15818fb",
        "filename": "exercise-smart-639680789.jpg",
        "path": "/categories/fitness/images",
        "default_title": "Smart exercises",
        "metadata": {},
        "created_at": "2015-10-21T17:29:57.866775Z",
        "updated_at": "2015-10-21T19:50:14.970413Z"
    },
    "metadata": {},
    "order": 2,
    "created_at": "2015-10-21T17:29:57.866775Z",
    "updated_at": "2015-10-21T19:50:14.970413Z"
}
```

POST operation properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
**id** | UUID | Unique resource identifier for related image/file/video | no
**type** | String | Media type - 'image', 'file', 'video' | yes
metadata | Object | Metadata is a JSON object  | no
order    | Integer | The order in which resources will be automatically sorted | no

Note: when associating videos with a content resource, **id** needs to be a Gopher id.

DELETE operation

To remove an association between content and media, perform a DELETE operation on the association id, i.e. 
```http
DELETE https://{domain}/v2/content/{id}/media/{association_id}
```


## Display types

```http
https://{domain}/v2/displaytypes
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**title** | String | Title | yes
metadata_schema | Object | A json-schema structure used to validate resources with display types | no


## Files

```http
https://{domain}/v2/files
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**filename** | String | File name | yes
**path** | String | File path | yes
**default_title** | String | Default title | yes
metadata | Object | Metadata is a JSON object | no


## Flags

```http
https://{domain}/v2/flags
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**site** | Object/UUID | Site object - see [Doorman docs](http://docs.dev.mediaos.hearst.io/doorman/resources/)| yes
**title** | String | Flag title | yes
**enabled** | String | Boolean 0 or 1 | yes
notes | String | Flag notes | yes


## Images

```http
https://{domain}/v2/images
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**filename** | String | File name | yes
**path** | String | File path | yes
**default_title** | String | Default title | yes
width | Integer | Default title | yes
height | Integer | Default title | yes
metadata | Object | Metadata is a JSON object | no 


## People
See the [Doorman docs](http://docs.dev.mediaos.hearst.io/doorman/resources/)


## Sections

```http
https://{domain}/v2/sections
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**site** | Object/UUID | Site object - see [Doorman docs](http://docs.dev.mediaos.hearst.io/doorman/resources/)| no
**status** | Integer | See [Publication status](user-guide.md#publication-status) | yes
**display_type** | Object/UUID | [Display type](content-resources.md#display-types) id | no
**title** | String | Content title | yes
**slug** | String | Content slug (unique with site) | yes
body | String | Section body | yes
metadata | Object | Metadata is a JSON object  | no
publish_from | Date | See [Dates](user-guide.md#dates) | yes
publish_to | Date |  See [Dates](user-guide.md#dates) | yes
*subsections* | Array |  Array of associated Section objects - see [Section subsections](content-resources.md#section-subsections) | no

### Section subsections

```http
https://{domain}/v2/sections/{id}/subsections
```

Has the same properties as Section on GET methods but accepts only the subsection id as parameter 
**id** for POST and DELETE operations - i.e. associating a section resource as subsection to another
section resource.


## Source

```http
https://{domain}/v2/sources
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**title** | String | Title | yes
**source_type** | Integer | See [Source type](user-guide.md#source-type) | yes


## Sponsors

```http
https://{domain}/v2/sponsors
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**title** | String | Title | yes
brand | String | Sponsor brand | yes
url | String | Sponsor URL | yes
tracking_pixel | String | Tracking pixel name | yes


## Statuses

```http
https://{domain}/v2/statuses
```

Read-only listing of [Publication statuses](user-guide.md#publication-status)

Properties

Name | Type | Description | Sortable
-----|------|------------ | --------
*id* | UUID | Unique resource identifier | no
*title* | String | Title | no


## Tags

```http
https://{domain}/v2/tags
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | ---------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**site** | Object/UUID | Site object - see [Doorman docs](http://docs.dev.mediaos.hearst.io/doorman/resources/)| yes
**status** | Integer | See [Publication status](user-guide.md#publication-status) | yes
**tag_type** | Object/UUID | [Tag type](content-resources.md#tag-types) | yes
**display_type** | Object/UUID | [Display type](content-resources.md#display-types) | yes
**title** | String | Content title | yes
**slug** | String | Content slug (unique with site) | yes
body | String | Tag body | yes
metadata | Object | Metadata is a JSON object | no
publish_from | Date | See [Dates](user-guide.md#dates) | yes
publish_to | Date |  See [Dates](user-guide.md#dates) | yes
*content* | Array |  Array of associated [Content](content-resources.md#content) object UUIDs | no


### Tag content

```http
https://{domain}/v2/tags/{id}/content
```

Read-only listing of content resources related to a tag


## Tag types
```http
https://{domain}/v2/tagtypes
```
Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**title** | String | Title | yes
metadata_schema | Object | A json-schema structure used to validate resources with tag types | no


## Videos
```http
https://{domain}/v2/videos
```
*To use this endpoint you need to have the **GOPHER_API_KEY** environment variable set.*

This is currently a thin wrapper around [VideoGopher](https://gopher.hearstdigitalstudios.net). It  
accepts a **search** query parameter for keyword search and currently returns a list of the first 10 matches.


# Brands
See the [Doorman docs](http://docs.dev.mediaos.hearst.io/doorman/resources/)
