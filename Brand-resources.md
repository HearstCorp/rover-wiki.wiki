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
