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

- `201`: When resource was created.
- `200`: When a request succeeded.
- `400`:
  - If a request contains invalid data (for example: empty display name).
  - If the body of a `PUT` request to update some information is empty (this is to avoid unnecessary writes to the database).
- `403`: For endpoints which is protected by JWT authentication, if the JWT token is invalid
  (no Bearer, missing charaters, etc.).
- `404`: When a resource cannot be found.
- `500`: If some unexcepted errors happened. The error will also be logged (only in production mode).

## Endpoints


### Handle Users


#### **GET** `/users/:uid` (protected)

Gets the basic information and lists all site of a user.

##### Response

A `UserRecord`, defined in Firebase Admin SDK (Unnecessary properties will be removed in the future) and a `Site` array. Some main properties are:

* `email`       (`string`) The email address of the user
* `displayName` (`string`) The display name of the user
* `photoURL`    (`string | null`) The url of the user's photo
* `sites`       (`Site[]`) An array of the user's sites


#### **PUT** `/users/:uid` (protected)

Updates the basic information of a user.

##### Body

* `displayName` (`string`) The display name of the user


#### **PUT** `/users/:uid/photo` (protected)

Uploads a photo for a particular user. The body of a request sent to this endpoint should be encoded as `multipart/form-data`. The public URL is also automatically used to update the Firebase user.

##### Body

* `photo` (file from `multipart/form-data`) The user photo

##### Response

* `photoURL` (`string`) The public URL of the user's photo


#### **DELETE** `/users/:uid` (protected)

Deletes a user and _ALL_ information related to them.


### Handle Sites


#### **GET** `/users/:uid/sites` (protected)

Lists all sites of a user. An array of records will be sent back.
> Note: This endpoint is not necessary. It will be kept at the moment.


#### **POST** `/sites` (protected) 

Creates a new site for a particular user (The `uid` will be extracted from the decoded id token, therefore `uid` is no longer required for the request body).

##### Body

* `name`   (`string`) The display name of the site. Must not be empty
* `domain` (`string`) The domain of the site. Must be a valid URL string

##### Response

* `id` (`string`) The auto-generated id of the new site


#### **GET** `/sites/:siteId` (protected)

Gets the information, and lists all pages of a site.

##### Response

* `id`                  (`string`) The id of the site
* `name`                (`string`) The name of the site. Must be non-empty
* `domain`              (`string`) The domain of the site. Must be a valid URL
* `iconURL`             (`string | null`) The URL of the site's icon. `null` means that there is no icon yet.
* `pageCount`           (`number`) The number of pages of the site
* `totalCommentCount`   (`number`) The total number of comments of the site
* `pendingCommentCount` (`number`) The number of pending comments of the site
* `pages`               (`Page[]`) An array of pages


#### **PUT** `/sites/:siteId` (protected)

Updates a site.

##### Body

* `name`    (`string`) The name of the site. Must be non-empty
* `domain`  (`string`) The domain of the site. Must be a valid URL


#### **PUT** `/sites/:siteId/icon` (protected)

Uploads an icon for a site. The body of a request sent to this endpoint should be encoded as `multipart/form-data`.
Associated key with the uploaded file is `icon`.

##### Body

* `icon` (a file from `multipart/form-data`) The icon

##### Response

* `iconURL` (`string`) The URL of the site's icon


#### **DELETE** `/sites/:siteId` (protected)

Deletes a site and _ALL_ associated information with it (pages, comments).


### Handle Pages

#### **GET** `/sites/:siteId/pages` (protected)

Lists all pages of a site. An array of records will be sent back.
> Note: This endpoint is not necessary. It will be kept at the moment.


#### **POST** `/pages` (protected)

Creates a new page.

##### Body

* `siteId`      (`string`)  The id of site site which contains this page
* `name`        (`string`)  The name of the page
* `url`         (`string`)  The url of the page
* `autoApprove` (`boolean`) The auto-approve configuration of the page

##### Response

* `id` (`string`) The auto-generated id of the page


#### **GET** `/pages/:pageId` (protected)

Gets the information of a page, and lists its comments.

##### Response

* `id`                  (`string`) The id of the page
* `url`                 (`string`) The url of the page
* `name`                (`string`) The name of the page
* `autoApprove`         (`boolean`) The auto-approve configuration of the page
* `totalCommentCount`   (`number`) The total number of comments of the page
* `pendingCommentCount` (`number`) The number of pending comments of the page
* `comments`            (`Comment[]`) The comments of the page


#### **PUT** `/pages/:pageId` (protected)

Updates a page.

##### Body

* `url`         (`string`) The url of the page
* `name`        (`string`) The name of the page
* `autoApprove` (`boolean`) The auto-approve configuration of the page


#### **DELETE** `/pages/:pageId` (protected)

Delete a page and _ALL_ associated information with it (comments).


### Handle Comments


#### **GET** `/pages/:pageId/comments`

Lists all comments of a page.
> Note: This endpoint is not necessary. It will be kept at the moment.


#### **PUT** `/comments`

Creates a new comment.

##### Body

* `pageId` (`string`) The id of the page which contains this comment
* `author` (`string | null`) The author of the comment. `null` means that the author is anonymous (may be removed)
* `text`   (`string`) The content of the comment

##### Response

* `id`   (`string`) The id of the comment
* `date` (`Timestamp`) The data when the comment was created


#### **DELETE** `/comments/:commentId`

Deletes a comment.
