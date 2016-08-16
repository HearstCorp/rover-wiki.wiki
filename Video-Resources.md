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