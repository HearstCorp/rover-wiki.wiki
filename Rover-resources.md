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
**site** | Object/UUID | Site object - see [[Doorman resources|Doorman resources#sites]]| no
**status** | Integer | See [[Publication status|User guide#publication-status]] | yes
**display_type** | Integer | [Display type](#display-types) id | yes
**title** | String | Collection title | yes
**slug** | String | Collection slug (unique with site) | yes
body | String | Collection body | yes
metadata | Object | Metadata is a JSON object | no
ad_category | Object/UUID | [Ad category](#ad-categories) | yes
sponsor | Object/UUID | [Sponsor](#sponsors) | yes
parent | UUID | Parent category | no
publish_from | Date | See [[Dates|User guide#dates]] | yes
publish_to | Date | See [[Dates|User guide#dates]] | yes


### Collection content

```http
https://{domain}/v2/collections/{id}/content
```

Read-only listing of content resources related to a collection


### Collection media
```http
https://{domain}/v2/collections/{id}/media
```

Accepts GET, POST, DELETE operations.

POST operation properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
**id** | UUID | Unique resource identifier for related image/file/video | no
**type** | String | Media type - 'image', 'file', 'video' | yes
**role** | Integer | Resource identifier for the purpose (role) - see [[Media Roles|User Guide#media-roles]] | no
metadata | Object | Metadata is a JSON object  | no
order    | Integer | The order in which resources will be automatically sorted | no


**NOTE**: The id parameter is required unless the media type is 'embed'.



DELETE operation

```http
https://{domain}/v2/collections/{collection_id}/media/{collection_media_id}
```

DELETE operation properties

Name | Type | Description |
-----| ---- | ----------- |
**collection_id** | UUID | Unique resource identifier for collection
**collection_media_id** | UUID | Unique resource identifier for relationship between collection and media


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
**display_type** | Object/UUID | [Display type](#display-types) | yes
metadata_schema | Object | A json-schema structure used to validate resources with content types | no
metadata | Object | Metadata is a JSON object | no
**slug** | String | Content Type slug | yes
body | String | Content body | yes


## Content

```http
https://{domain}/v2/content
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*display_id* | Integer | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**site** | Object | Site object - see [[Doorman resources|Doorman resources#sites]]| yes
**status** | Integer | See [[Publication status|User guide#publication-status]] | yes
**content_type** | Object/UUID | [Content type](#content-types) | no
**display_type** | Object/UUID | [Display type](#display-types) | no
**title** | String | Content title | yes
**slug** | String | Content slug (unique with site) | yes
**created_by** | Object/UUID | User object - see [[Doorman resources|Doorman resources#users]]| no
last_updated_by | Object/UUID | User object - see [[Doorman resources|Doorman resources#users]]| no
dateline | String | Content date line, i.e. "MOUNTAIN VIEW, Calif. (sfgate.com)" | yes
body | String | Content body | yes
description | String | Content Description | no
metadata | Object | Metadata is a JSON object | no
publish_from | Date | See [[Dates|User Guide#dates]] | yes
publish_to | Date | See [[Dates|User Guide#dates]] | yes
display_date | Date | Used to display specific date in content | yes
legacy_id | Integer | Legacy identifier | yes
ad_category | Object/UUID | [Ad category](#ad-categories) | yes
sponsor | Object/UUID | [Sponsor](#sponsors) | yes
section | Object/UUID | [Section](#sections) | yes
subsection | Object/UUID | [Section](#sections) | yes
editorial_source | Object/UUID | [Source](#sources) id | yes
*authors* | Array | Array of associated Profile resources - - see [[Doorman resources|Doorman resources#profiles]] | no
*siblings* | Array | Array of associated Content siblings | no
*categories* | Array |  Array of associated [Category](#categories) resources - see [Content categories](#content-categories) | no
*collections* | Array | Array of associated [Collection](#collections) resources - see [Content collections](#content-collections) | no
*media* | Array |  Array of associated ContentMedia resources - see [Content media](#content-media) | no
*tags* | Array | Array of associated [Tag](#tags) resourcess - see [Content tags](#content-tags) | no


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

Has the same properties as Collection on GET methods, and an additional `primary` boolean property. The collection id as parameter **id** and **primary** are accepted for POST, PUT and PATCH operations. The collection id as parameter **id** is accepted for DELETE operations.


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


### Content versions

```http
GET https://{domain}/v2/contentversions
```

Content version management endpoint - business logic is currently part of MEI.

Name | Type | Description
-----| ---- | -----------
*id* | UUID | Unique resource identifier
*created_at* | Date | Creation timestamp
**content** | UUID |  Associated [Content](#content) object
**created_by** | Object/UUID | User object - see [[Doorman resources|Doorman resources#users]]
**data** | String | Version data
**data_type** | String | Version data type
metadata | Object | Metadata is a JSON object | no


### Content rights

The `/content` endpoint accepts the special `rights` and `site_has_rights` filter parameters
[[as described in the User Guide|User Guide#metadata-filtering]].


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
    "role": 4,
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
    "role": 3,
    "created_at": "2015-10-21T17:29:57.866775Z",
    "updated_at": "2015-10-21T19:50:14.970413Z"
}
```

POST operation properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
**content** | UUID | Unique resource identifier for related content item | no
image | UUID | Unique resource identifier for content item | no
video | UUID | Unique resource identifier for content item | no
file | UUID | Unique resource identifier for content item | no
**role** | Integer | Resource identifier for the purpose (role) - see [[Media Roles|User Guide#media-roles]] | no
metadata | Object | Metadata is a JSON object  | no
order    | Integer | The order in which resources will be automatically sorted | no


DELETE operation

To remove an association between content and media, perform a DELETE operation on the association id, i.e.
```http
DELETE https://{domain}/v2/content/{content_id}/media/{contentmedia_id}
```

Name | Type | Description |
-----| ---- | ----------- |
**content_id** | UUID | Unique resource identifier for collection
**content_media_id** | UUID | Unique resource identifier for content <-> media relationship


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
category | Integer | Display type category (1 = content, 2 = feed) | no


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
**site** | Object/UUID | Site object - see [[Doorman resources|Doorman resources#sites]]| yes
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
*display_id* | Integer | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
site | Object/UUID | Site object - see [[Doorman resources|Doorman resources#sites]]| yes
created_by | Object/UUID | User object - see [[Doorman resources|Doorman resources#users]]| no
**filename** | String | File name | yes
**path** | String | File path | yes
**default_title** | String | Default title | yes
width | Integer | Width | yes
height | Integer | Height | yes
metadata | Object | Metadata is a JSON object | no

### Image rights

The `/images` endpoint accepts the special `rights` and `site_has_rights` filter parameters
[[as described in the User Guide|User Guide#metadata-filtering]]


## Locks
```http
https://{domain}/v2/locks
```

This endpoint allows for management via CRUD operations of locking items such as:

Name | Resource Type 
---- | -------------
Collection | collection
Content | content
ContentType | contenttype
Section | section
Tag | tag


The Resource type is the string value of what must be in the json body when creating a new lock 
on a given resource.


Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
**resource_id** | UUID | The resource identifier of lockable object | no
**resource_type** | String | The lockable object type
**user_id** | UUID | The resource identifier of the user locking the object | no
metadata | Object | Metadata is a JSON object | no


PUT/PATCH operation
```http
https://{domain}/v2/locks/{lock_id}
```

The lock_id represents the lock object UUID provided to the client upon creating 
the lock. This method requires a JSON body in the request as well in order to 
update fields. See above for which fields are available for update. Note that
for the update operations, any of these are optional.


DELETE operation
```http
https://{domain}/v2/locks/{lock_id}
```


Properties


Name | Type | Description |
---- | ---- | ----------- |
**lock_id** | UUID | The unique resource identifier for lock record


## Menu items (added in v2.3)

```http
https://{domain}/v2/menuitems
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**site** | UUID | Site UUID - see [[Doorman resources|Doorman resources#sites]]| yes
**title** | String | Menutitem title | yes
**url** | String | Menu item URL (absolute or relative) | yes
target | Integer | Choice of 1: Same window, 2: New window, 3: New tab | yes
parent | UUID | Parent menu item | yes
*children* | Array | Children menu items | yes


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
**site** | Object/UUID | Site object - see [[Doorman resources|Doorman resources#sites]]| no
status | Integer | See [[Publication status|User guide#publication-status]] | yes
**display_type** | Object/UUID | [Display type](#display-types) id | no
**title** | String | Content title | yes
**slug** | String | Content slug (unique with site) | yes
body | String | Section body | yes
sponsor | Object/UUID | [Sponsor](#sponsors) | yes
metadata | Object | Metadata is a JSON object  | no
publish_from | Date | See [[Dates|User Guide#dates]] | yes
publish_to | Date |  See [[Dates|User Guide#dates]] | yes
*subsections* | Array |  Array of associated Section objects - see [Section subsections](#section-subsections) | no
ad_category | Object/UUID | [Ad category](#ad-categories) | yes


### Section subsections

```http
https://{domain}/v2/sections/{id}/subsections
```

Has the same properties as Section on GET methods but accepts only the subsection id as parameter
**id** for POST and DELETE operations - i.e. associating a section resource as subsection to another
section resource.

### Section media
```http
https://{domain}/v2/sections/{id}/media
```

Accepts GET, POST, DELETE operations

POST operation properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
**id** | UUID | Unique resource identifier for related image/file/video | no
**type** | String | Media type - 'image', 'file', 'video' | yes
**role** | Integer | Resource identifier for the purpose (role) - see [[Media Roles|User Guide#media-roles]] | no
metadata | Object | Metadata is a JSON object  | no
order    | Integer | The order in which resources will be automatically sorted | no


**NOTE**: The id parameter is required unless type parameter is 'embed'


DELETE operation

To remove an association between a section and media, perform a DELETE operation on the association id, i.e.

```http
DELETE https://{domain}/v2/sections/{section_id}/media/{section_media_id}
```

Name | Type | Description |
-----| ---- | ----------- |
**section_id** | UUID | Unique resource identifier for section
**section_media_id** | UUID | Unique resource identifier for section <-> media relationship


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
**source_type** | Integer | See [[Source type|User Guide#source-type]] | yes
**site** | Object/UUID | Site object - see [[Doorman resources|Doorman resources#sites]]| no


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
**site** | Object/UUID | Site object - see [[Doorman resources|Doorman resources#sites]]| yes
logo | Object/UUID | [Image](#Images) | yes
brand | String | Sponsor brand | yes
url | String | Sponsor URL | yes
tracking_pixel | String | Tracking pixel name | yes


## Statuses

```http
https://{domain}/v2/statuses
```

Read-only listing of [[Publication statuses|User guide#publication-status]]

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
**site** | Object/UUID | Site object - see [[Doorman resources|Doorman resources#sites]]| yes
**status** | Integer | See [[Publication status|User guide#publication-status]] | yes
**tag_type** | Object/UUID | [Tag type](#tag-types) | yes
**display_type** | Object/UUID | [Display type](#display-types) | yes
**title** | String | Content title | yes
**slug** | String | Content slug (unique with site) | yes
sponsor | Object/UUID | [Sponsor](#sponsors) | yes
body | String | Tag body | yes
metadata | Object | Metadata is a JSON object | no
publish_from | Date | See [[Dates|User Guide#dates]] | yes
publish_to | Date |  See [[Dates|User Guide#dates]] | yes
ad_category | Object/UUID | [Ad category](#ad-categories) | yes


### Tag content

```http
https://{domain}/v2/tags/{id}/content
```

Read-only listing of content resources related to a tag


### Tag media
Accepts GET, POST, DELETE operations

POST operation properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
**id** | UUID | Unique resource identifier for related image/file/video | no
**type** | String | Media type - 'image', 'file', 'video' | yes
**role** | Integer | Resource identifier for the purpose (role) - see [[Media Roles|User Guide#media-roles]] | no
metadata | Object | Metadata is a JSON object  | no
order    | Integer | The order in which resources will be automatically sorted | no


**NOTE**: The id parameter is required unless the type parameter is 'embed'


DELETE operation

To remove an association between a section and media, perform a DELETE operation on the association id, i.e.

```http
DELETE https://{domain}/v2/tags/{tag_id}/media/{tag_media_id}
```

Name | Type | Description |
-----| ---- | ----------- |
**tag_id** | UUID | Unique resource identifier for tag
**tag_media_id** | UUID | Unique resource identifier for tag <-> media relationship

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


## Text Classification

### Setup

This service is dependent upon AlchemyAPI, a third party API that we make calls to.
You will need to add an environment variable, `ALCHEMY_API_KEY` to your `.env` file.

For the key, please email `mruttley@hearst.com` or `atonns@hearst.com`

### API

```http
GET https://{domain}/v2/classifier?text={some text}
```
This is a separate endpoint that lets the frontend classify content whilst the author/editor are working on it.
Responses look like:

```http
GET https://{domain}/v2/classifier?text=The cat sat on the mat
```

JSON Response:

Name | Type | Description
-----| ---- | -----------
tags | Array | A list of strings, each string is a valid edit theme, taken from a Category object title

If there is an error - from the API key being incorrectly configured, or the text being non-existent, they will be returned like:

```http
GET https://{domain}/v2/classifier?derp
```

JSON Response:

Name | Type | Description
-----| ---- | -----------
error | String | A useful error message

### Manage.py command

There is a corresponding manage.py command to classify all (or just recent) video content, that uses video title+description fields.
This is to let the classifier run as a cronjob.

Classify everything that doesn't have a classification:
```bat
$ ./manage.py classifyvideos
```

Classify everything unclassified that was added since x seconds ago:
```bat
$ ./manage.py classifyvideos --since 3600
```

Classify everything as above. If there are old videos that have classifications, but
less than 3 entries, try and add some more to them:
```bat
$ ./manage.py classifyvideos --augment
```

These two options can be used in conjunction with each other:
```bat
$ ./manage.py classifyvideos --augment --since 3600
```

A stronger version of `--augment` is `--replace-all` which will overwrite everything. This
isn't recommended though, as it will overwrite classifications that were added by hand by the
editors:

```bat
$ ./manage.py classifyvideos --replace-all
```


This can be used in conjunction with the `--since` option as well:
```bat
$ ./manage.py classifyvideos --replace-all --since 3600
```

## Videos
```http
https://{domain}/v2/videos
```
Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*type* | Integer | See [[Video types|User Guide#video-types]] | no
*updated_at* | Date | Last update timestamp | yes
*editorial_themes* | Array | Array of editorial theme categories | no
*brand_tags* | Array | Array of brand tags | no
*content_tags* | Array | Array of content tags | no
*people_tags* | Array | Array of people tags | no
*product_tags* | Array | Array of product tags | no
captions | Array | Array of caption objects | no
transcodings | Array | Array of transcoding objects | no
display_id | String | Unique resource identifier | yes
**title** | String | Title | yes
description | String | Description | yes
credit | String | Credit | yes
rights | Object | Sites that can use the video, see [[Rights|User-guide#rights]] | no
**status** | Integer | See [[Publication status|User Guide#publication-status]] | no
original_aspect_ratio | String | Original aspect ratio | yes
resolution | String | Resolution | yes
filesize | Integer | Filesize | yes
duration | Integer | Duration | yes
source_video_url | String | Source video URL | yes
*is_complete* | Boolean | Transcoding completed status | yes
transcoding_job_id | String | Transcoding job ID | yes
transcoding_status | String | Transcoding status | yes
transcoding__in_progress_status | String | Transcoding in progress status | yes
ads_disabled | Boolean | Are ads disabled? | yes
vtt_captions_enabled | Boolean | Are VTT captions enabled? | yes
imported_url | String | Imported URL | yes
*platform_source* | String | Platform source | yes
is_disabled | Boolean | Is video disabled? | yes
publish_from | Date | Publish from timestamp | yes
publish_to | Date | Publish to timestamp | yes
published_at | Date | Published at timestamp | yes
display_date | Date | Timestamp when the video was originally uploaded or imported | yes
*deleted_at* | Date | Deleted at timestamp | yes
*imported_at* | Date | Imported at timestamp | yes
metadata | Object | Metadata is a JSON object | no
content | Object/UUID | A related [Content](#content) object | no
source | UUID | Video source object - see [Video sources](#video-sources) | no
uploaded_by | Object/UUID | User object - see [[Doorman resources|Doorman resources#users]] | no
last_updated_by | Object/UUID | User object - see [[Doorman resources|Doorman resources#users]] | no
*media* | Array | Array of associated VideoMedia resources - see [Video media](#video-media) | no
*preview_image* | String | The preview image's full URL | no
*associated_images* | Array | List of associated image full URLs | no
transcodings | Array | List of transcoding objects | no
transcodings_in_progress | Array | List of transcoding objects in progress | no


**Note**: the `media` field is stripped from any video resources that are embedded as media objects. 
This is to prevent circular references.

**Note**: `transcodings` is populated by AWS Elastic Transcoder responses. The structure of the data differs as the transcoder job's status changes. It's possible that there will be additional fields not listed below.

Name | Type | Description | Available in Status
-----| ---- | ----------- | -------------------
id | Integer | Sequential ID local to the transcoding job. Not specific to Rover. | Progressing, Complete
key | String | S3 object key | Progressing, Complete
preset_id | String | AWS Transcoder preset ID | Progressing, Complete
status | String | AWS Transcoder job status | Progressing, Complete
full_url | String | Full URL to transcoded video | Progressing, Complete
duration | Integer | Transcoded video duration in seconds | Complete
width | Integer | Transcoded video width | Complete
height | Integer | Transcoded video height | Complete
filesize | Integer | Transcoded video filesize in bytes | Complete
frame_rate | Integer | Transcoded video frame rate | Complete


### Video captions

```http
https://{domain}/v2/videos/{id}/captions
```

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | no
*updated_at* | Date | Last update timestamp | no
*imported_at* | Date | Imported at timestamp | no
**filename** | String | Filename | no
**type** | String | Type | no
**language** | String | Language | no
**text** | String | Text content | no
**video** | UUID | Parent video | no 


Video captions can only be listed in the context of their parent video.

Deletion is supported by sending a DELETE request to
```http
https://{domain}/v2/videos/{id}/captions/{caption_id}
```


### Video categories

```http
https://{domain}/v2/videos/{id}/categories
```

Has the same properties as Category on GET methods but accepts only the category id as parameter
**id** for POST and DELETE operations - i.e. associating a category resource with a video resource.


### Video media

```http
https://{domain}/v2/videos/{id}/media
```

Accepts GET, POST, DELETE operations

POST operation properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
**id** | UUID | Unique resource identifier for related image/file/video | no
**type** | String | Media type - 'image', 'file', 'video' | yes
**role** | Integer | Resource identifier for the purpose (role) - see [[Media Roles|User Guide#media-roles]] | no
metadata | Object | Metadata is a JSON object  | no
order    | Integer | The order in which resources will be automatically sorted | no


### Video rights

The `/videos` endpoint accepts the special `rights` and `site_has_rights` filter parameters
[[as described in the User Guide|User guide#metadata-filtering]].


### Video tags

```http
https://{domain}/v2/videos/{id}/tags
```

Has the same properties as Tag on GET methods but accepts only the tag id as parameter
**id** for POST and DELETE operations - i.e. associating a tag resource with a video resource.


## Video sources

```http
https://{domain}/v2/videosources
```

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*display_id* | Integer | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**title** | String |Title | yes
**parent** | UUID | Parent video source | no
url | String | URL | yes
site | UUID | Related site | no


## Video transcoding presets

```http
https://{domain}/v2/videotranscodingpresets
```
Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID | Unique resource identifier | no
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
**aws_id** | String | Amazon Elastic Transcoder ID | yes
**title** | String | Title | yes
**codec** | String | Codec | yes
**bitrate** | Integer | Bitrate | yes