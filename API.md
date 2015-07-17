## PostSPCamlQuery

Json object all POST methods accept. Not all fields are used by all POST methods.
- `Query`|string: Caml Query.
-  `ViewFields`|string[]: The list columns to include in the response. These should be the `InternalName`s of the fields you want to return. Use `/api/lists/fields/:listId[string|Guid]` to find all the fields and their internalnames for a list.
- `Status`|string: used by `/api/tasks/`
- `NotStatus`|string:
- `UpdateMap`|Dictionary\<string, object\>: Define the fields and their values to store. Used in both Create and Update POST methods.
- `PersonMap`|Dictionary\<string, object\>: Define fields that are users as those need to be inserted by doing a user lookup first. Keys should be the field that will contain the user entry and the value is the user's NID. Do not include these fields in the UpdateMap. Used in Create and Update POST methods.
- `Editor`|string: Set the ListItem's `Editor` field to a specific user (impersonation in conversation). Value should be a NID.

## SPApiResponse

 Json response object for all api calls. Not all fields are populated in each call.

 - `ListTitle`|string
 - `ListId`|Guid
 - `ItemTitle`|string: Currently only used by workflow api.
 - `ItemId`|int: Currently only used in workflow api.
 - `ListFields`|List\<Dictionary\<string, string\>\>: The possible fields and their internal names for a particular list.
 - `ListItems`|List\<Dictionary\<string, object\>\>: The ListItems that match the Caml `Query` provided by the `PostSPCamlQuery` object in the POST call. Will contain the fields specified by `ViewFields` in `PostSPCamlQuery`.

## Global URL parameters

All controller actions accept an optional `contextUrl` url parameter that will change the site collection in which the action will run.

**Example** `/api/lists/?contextUrl=https://sharepointdev.gc.wsu.edu` will retrieve all lists for the root site collection. The default site collection is /sites/globalcampus

## GET `/api/lists`

#### Route parameters

**None**

#### PostSPCamlQuery parameters

**None**

#### SPApiResponse fields

- `ListItems`: Includes and Id and Title field.

## GET `/api/lists/fields/:listId`

#### Route parameters

- `listId`[Guid|string]: Can be either a list id (Guid) or title.

#### PostSPCamlQuery

**None**

#### SPApiResponse fields

- `ListId`
- `ListTitle`
- `ListItems`

## POST `/api/lists/getbytitle/:listId`

Same as `/api/listitem/getall/:listId`

#### Route parameters

- `listId`[Guid|string]: Can be either a list id (Guid) or title.

#### PostSPCamlQuery

- `Query`
- `ViewFields`

#### SPApiResponse fields

- `ListId`
- `ListTitle`
- `ListItems`

#### Example

```
POST /api/lists/getbytitle/Exam Verification
HEADERS:
Content-Type: application/Json

Body:
{
  "ViewFields": ["ID", "Title", "course_id"],
  "Query": "<View><Query><Where><Eq><FieldRef Name='course_id'/><Value Type='Text'>2011_spr_pul_F-A_101_merge</Value></Eq></Where></Query></View>"
}
```

## POST `/api/listitem/get/:listId/:itemId`

#### Route parameters

- `listId`[Guid|string]: Can be either a list id (Guid) or title.
- `itemId`|int

#### PostSPCamlQuery

- `ViewFields`

#### SPApiResponse fields

- `ListId`
- `ListTitle`
- `ListItems`: Returns a list with a single item.

#### Example

```
POST /api/listitem/get/Exam Verification/84
HEADERS:
Content-Type: application/Json

Body:
{
  "ViewFields": ["ID", "Title", "course_id"]
}
```

## POST `/api/listitem/search/:listId`

Much like `/api/listem/get/:listId/:itemId` except this accepts a query to find a single item instead of an `itemId`. Still returns a list with a single entry even if the passed in query returns multiple results (returns first result).

#### Route parameters

- `listId`[Guid|string]: Can be either a list id (Guid) or title.
- `itemId`|int

#### PostSPCamlQuery

- `Query`
- `ViewFields`

#### SPApiResponse fields

- `ListId`
- `ListTitle`
- `ListItems`: Returns a list with a single item.

#### Example

```
POST /api/listitem/get/Exam Verification
HEADERS:
Content-Type: application/Json

Body:
{
  "ViewFields": ["ID", "Title", "course_id"]
}

// Still returns one item even if Query is not provided.
```

## POST `/api/listitem/create/:listId`

#### Route parameters

- `listId`[Guid|string]: Can be either a list id (Guid) or title.

#### PostSPCamlQuery

- `ViewFields`
- `UpdateMap`
- `PersonMap`
- `Editor`

#### SPApiResponse fields

- `ListId`
- `ListTitle`
- `ListItems`

#### Example

```
POST /api/listitem/create/Task Assignment
HEADERS:
Content-Type: application/Json

Body:
{
  "ViewFields": ["ID", "Title", "course_id", "user", "Role"],
  "UpdateMap": {
    "Title": "Not Kyle",
    "course_id": "2011_spr_pul_F-A_101_merge",
    "course_space_ID": -1,
    "Role": "Something"
  },
  "PersonMap": {
    "user": "nid"
  }
}
```

**Note:** in the above example the course_id is a BCS field so you must set the corresponding ID field to -1.

## POST `/api/listitem/update/:listId/:itemId`

#### Route parameters

- `listId`[Guid|string]: Can be either a list id (Guid) or title.
- `itemId`|string

#### PostSPCamlQuery

- `ViewFields`
- `UpdateMap`
- `PersonMap`
- `Editor`

#### SPApiResponse fields

- `ListId`
- `ListTitle`
- `ListItems`

#### Example

```
POST /api/listitem/update/Exam Verification/86
HEADERS:
Content-Type: application/Json

Body:
{
  "ViewFields": ["ID", "Title", "course_id"],
  "UpdateMap": {
    "Title": "Not Kyle",
    "conversation": "I'm Ron Burgandy?"
  },
  "Editor": "NID"
}
```

**Note:** Setting the Editor field above will impersonate that user for adding to the conversation.

## GET `/api/workflow/getbylistid/:listId/:itemId`

**Note**: This method returns an anonymous object instead of an instance of SPApiResponse. The object contains `WorkflowCount` field which is a dictionary that breaks down the number of workflows that are in each state.

#### Route parameters

- `listId`|Guid: In most places this can be either a Guid or string but workflows must load by list ID.
- `itemId`|string

#### PostSPCamlQuery

**None**

#### Response

Returns a custom object. Run in rest client to see an example response.
