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

## Authors

```http
https://{domain}/v1/authors
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | no
*updated_at* | Date | Last update timestamp | no
**person** | Object | [Person](#people) object | yes
**site** | Object | [Site](#sites) object | yes
**profile** | Object | [Profile](#profiles) object | yes


## Brands

```http
https://{domain}/v1/brands
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | no
*updated_at* | Date | Last update timestamp | no
**name** | String | Brand name | yes
metadata | Object | Metadata is a JSON object | no
**business_unit** | Object | [Business Unit](#business-units) object | yes
*sites* | Array | Array of [Sites](#sites) that are members of this brand | no


## Business Units

```http
https://{domain}/v1/business-units
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | no
*updated_at* | Date | Last update timestamp | no
**name** | String | Business Unit Name | yes
metadata | Object | Metadata is a JSON object | no


## Legacy maps

```http
https://{domain}/v1/legacy-maps
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | no
*updated_at* | Date | Last update timestamp | no
legacy_id | Integer | Legacy ID | yes
user | Object/UUID | User | yes
person | Object/UUID | Person | yes
profile | Object/UUID | Profile | yes
*authors* | Array | Array of associated Profile resources - - see [[Doorman resources|Doorman resources#profiles]] | yes


## Locales

```http
https://{domain}/v1/locales
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | no
*updated_at* | Date | Last update timestamp | no
**name** | String | Locale name | yes
**language** | String | ISO-639 Language Code | yes
**country** | String | ISO-3166 Country Code | yes
url_path | String | Path for url | yes


## People

```http
https://{domain}/v1/people
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
first_name | String | First name | yes
last_name | String | Last name | yes
default_profile | Integer | [Profile](#profiles) id | no
user | Object | [User](#users) object | no
*site_profiles* | Array | Array of associated [Profile](#profiles) ids - see [Authors](#authors)


## Pool Types

```http
https://{domain}/v1/pool-types
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | no
*updated_at* | Date | Last update timestamp | no
**name** | String | Pool Type name | yes


## Pools

```http
https://{domain}/v1/pools
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | no
*updated_at* | Date | Last update timestamp | no
**name** | String | Pool name | yes
**type** | Object | [Pool Type](#pool-types) object | yes
**sites** | Array | Array of [Sites](#sites) that are part
of this pool | no
metadata | Object | Metadata is a JSON object | no


## Profiles

```http
https://{domain}/v1/profiles
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | no
*updated_at* | Date | Last update timestamp | no
title | String | Title | yes
first_name | String | First name | yes
middle_name | String | Middle name | no
last_name | String | Last name | yes
**display_name** | String | Name for display | yes
suffix | String | Name suffix | no
job_title | String | Job title | no
bio | String | Profile bio | no
public_email | String | Email address | yes
facebook_username | String | Facebook username | no
twitter_username | String | Twitter username | no
instagram_username | String | Instagram username | no
pinterest_username | String | Instagram username | no
google_author_id | String | Google author id | no
subhead | String | Profile subhead | no
*photo* | String | Url to photo | no
metadata | Object | Metadata is a JSON object | no


## Profile Photo

```http
https://{domain}/v1/profiles/{profileid}/photo
```

Accepts a multipart form with the key of upload


## Roles

```http
https://{domain}/v1/roles
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | no
*updated_at* | Date | Last update timestamp | no
**name** | String | Role name | yes
metadata | Object | Metadata is a JSON object | no
*sites* | Array | Array of [Sites](#sites) that are a part of this role | no


## Sites
Note: This endpoint cannot be POST'ed to without changing a feature flag in your environment settings file.

```http
https://{domain}/v1/sites
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
metadata | Object | Metadata is a JSON object | no
**brand** | Object | [Brand](#brands) object | yes
**locale** | Object | [Locale](#locales) object | yes
**site_prefix**| String | Human-readable name identifier for site | no
domain | String | Site domain | no
image_sitename | String | Sitename image full URL | no
ad_tag | String | URL with parameters/values | no
ad_type | Integer | Tag type (1 - VAST, 2 - IMA) | no

## Site Pools
```http
https://{domain}/v1/sites/{id}/pools
```

Has the same properties as Pool on GET methods. The pool id
as parameter **id** is accepted for POST and DELETE operations.
**id** is accepted for PUT and PATCH operations. Pool resources
are associated with a site via POST.


## User Roles

```http
https://{domain}/v1/user-roles
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | no
*updated_at* | Date | Last update timestamp | no
last_seen | Date | Last time seen on this site | no
metadata | Object | Metadata is a JSON object | no
**user** | Object | [User](#users) object | yes
**site** | Integer | [Site](#sites) id | yes
**role** | Integer | [Role](#roles) id | yes


## Users

```http
https://{domain}/v1/users
```

Properties

Name | Type | Description | Sortable
-----| ---- | ----------- | --------
*id* | UUID4 | Unique resource identifier | yes
*created_at* | Date | Creation timestamp | yes
*updated_at* | Date | Last update timestamp | yes
first_name | String | First name | yes
middle_name | String | Middle name | no
last_name | String | Last name | yes
**email** | String | Unique email address | yes
is_active | Boolean | Designates whether user can login | no
is_staff | Boolean | Gives user active to admin | no
is_superuser | Boolean | Gives user superuser access | no
last_login | Date | Last login date of user | no
*photo* | String | Url to photo | no
**person** | Object/UUID | [Person](#people) object | yes
metadata | Object | Metadata is a JSON object | no
title | String | Title | no
suffix | String | Suffix | no
job_title | String | Suffix | yes
*date_joined* | Date | Date joined timestamp | no
legacy_id | Integer | Legacy identifier | no
preferred_language | Object/UUID | Legacy identifier | yes


## User Photo

```http
https://{domain}/v1/users/{userid}/photo
```

Accepts a multipart form with the key of upload
