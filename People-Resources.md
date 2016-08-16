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
**roles** | Array | Array of [Roles](#roles) the user has | yes

## User Photo

```http
https://{domain}/v1/users/{userid}/photo
```

Accepts a multipart form with the key of upload
