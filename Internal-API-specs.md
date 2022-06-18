# API

ezkomment's API follows REST conventions. All endpoints live under the URL https://ezkdev.joulev.dev/api (dev branch) or https://ezkomment.joulev.dev/api (production branch).

## Basics

### Content Type

All requests must be encoded as JSON with the `Content-Type: application/json` header, except otherwise explicitly noted. Responses from the API are encoded as JSON as well.

### Protected Routes

Routes that require user authentication require an authorisation HTTP header:

```http
Authorization: Bearer <idToken>
```

### Successful Responses

All successful responses will contain a `message` and optional `data`, which is a JSON object,
or a JSON array in case multiple records are read.

```json
{
  "message": "Successfully get user's information",
  "data": {
    "uid": "some uid",
    "displayName": "some name",
    "email": "some email"
  }
}
```

### Failed Responses

All failed responses will contain an `error` that contains the error message. We shall follow the
normal HTTP reponse status code conventions:

- 201: When resource was created.
- 200: When a request succeeded.
- 400:
  - If a request contains invalid data (for example: empty display name).
  - If the body of a `PUT` request to update some information is empty (this is to avoid unnecessary writes to the database).
- 403: For endpoints which is protected by JWT authentication, if the JWT token is invalid
  (no Bearer, missing charaters, etc.).
- 404: When a resource cannot be found.
- 500: If some unexcepted errors happened. The error will also be logged (only in production mode).

## Endpoints

### Handle Users

#### GET `/users/:uid` (protected)

Gets the basic information of a user.

##### Response

See `UserRecord` in Firebase Admin SDK (Unnecessary properties will be removed in the future).

#### PUT `/users/:uid`

Updates the basic information of a user.

##### Body

* `displayName` (`string`) The display name of the user

#### `PUT` /users/:uid/photo

Uploads a photo for a particular user. The body of a request sent to this endpoint should be encoded as `multipart/form-data`. The public URL is also automatically used to update the Firebase user.

##### Body

* `photo` (file from `multipart/form-data`) The user photo

##### Response

* `photoURL` (`string`) The public URL of the user's photo

#### DELETE `/users/:uid`

Deletes a user and _ALL_ information related to them.

### Handle Sites

#### GET `/users/:uid/sites`

Lists all sites of a user. An array of records will be sent back (see the reponse data for a `GET` request on `/sites/:siteId`).

#### POST `/users/:uid/sites`

Creates a new site for a particular user.

##### Body

* `name` (`string`) The display name of the site. Must not be empty
* `domain` (`string`) The domain of the site. Must be a valid URL string

##### Response

* `id` (string) The auto-generated id of the new site

#### GET `/sites/:siteId`

Gets the basic information of a site.

##### Response

* `id`      (`string`) The id of the site
* `name`    (`string`) The name of the site
* `domain`  (`string`) The domain of the site
* `iconURL` (`string | null`) The URL of the site's icon. `null` means that there is no icon yet.

> Note: Some other properties (page count, number of comments that need approval) will be added in the future.

#### PUT `/sites/:siteId`

Updates a site. Site's domain cannot be updated (how will the pages be handled in that case?).

##### Body

* `name` (`string`) The name of the site. Must be non-empty

#### POST `/sites/:siteId/icon`

Uploads an icon for a site. The body of a request sent to this endpoint should be encoded as `multipart/form-data`.
Associated key with the uploaded file is `icon`.

##### Body

* `icon` (a file from `multipart/form-data`) The icon

##### Response

* `iconURL` (`string`) The URL of the site's icon

#### DELETE `/sites/:siteId`

Deletes a site and _ALL_ associated information with it (pages, comments).

### Handle Pages

#### GET `/sites/:siteId/pages`

List all pages of a site. An array of records will be sent back (see the reponse data for a `GET` request on `/pages/{pageId}`).

| Path Parameter | Description             |
| -------------- | ----------------------- |
| siteId         | The unique id of a site |

#### POST `/sites/:siteId/pages`

Creates a new page for a site. The request fails if the site does not exist.

| Path Parameter | Description             |
| -------------- | ----------------------- |
| siteId         | The unique id of a site |

| Body Parameter | Description                                                                      |
| -------------- | -------------------------------------------------------------------------------- |
| url            | _string_<br/> The url of the page. Must contain the domain of the container site |
| name           | _string_<br/> The name of the page. Must be non-empty                            |
| autoApprove    | _boolean_<br/> The auto-approve configuration of the page                        |

| Response Data | Description                                     |
| ------------- | ----------------------------------------------- |
| id            | _string_<br/> The auto-generated id of the page |

#### GET `/pages/:pageId`

Gets the basic information of a page.

| Path Parameter | Description             |
| -------------- | ----------------------- |
| pageId         | The unique id of a page |

| Response Data | Description                                               |
| ------------- | --------------------------------------------------------- |
| id            | _string_<br/> The id of the page                          |
| url           | _string_<br/> The url of the page                         |
| name          | _string_<br/> The name of the page                        |
| autoApprove   | _boolean_<br/> The auto-approve configuration of the page |

> Note: Some other properties (comment count, number of comments that need approval, etc.) will be added in the future.

#### PUT `/pages/:pageId`

#### DELETE `/pages/:pageId`

### Handle Comments (in pages)

#### GET `/pages/:pageId/comments`

List all comments in a page.

| Path Parameter | Description             |
| -------------- | ----------------------- |
| pageId         | The unique id of a page |

#### PUT `/comments/:commentId`

#### DELETE `/comments/:commentId`
