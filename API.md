### PostSPCamlQuery

Json object all POST methods accept. Not all fields are used by all POST methods.

- `Query`|string: Caml Query.
-  `ViewFields`|string[]: The list columns to include in the response. These should be the `InternalName`s of the fields you want to return. Use `/api/lists/fields/:listId[string|Guid]` to find all the fields and their internalnames for a list.
- `Status`|string: used by `/api/tasks/`
- `NotStatus`|string:
- `UpdateMap`|Dictionary\<string, object\>: Define the fields and their values to store. Used in both Create and Update POST methods.
- `PersonMap`|Dictionary\<string, object\>: Define fields that are users as those need to be inserted by doing a user lookup first. Keys should be the field that will contain the user entry and the value is the user's NID. Do not include these fields in the UpdateMap. Used in Create and Update POST methods.
- `Editor`|string: Set the ListItem's `Editor` field to a specific user (impersonation in conversation). Value should be a NID.


 ### SPApiResponse

 Json response object for all api calls. Not all fields are populated in each call.

 - `ListTitle`|string
 - `ListId`|Guid
 - `ItemTitle`|string: Currently only used by workflow api.
 - `ItemId`|int: Currently only used in workflow api.
 - `ListFields`|List\<Dictionary\<string, string\>\>: The possible fields and their internal names for a particular list.
 - `ListItems`|List\<Dictionary\<string, object\>\>: The ListItems that match the Caml `Query` provided by the `PostSPCamlQuery` object in the `POST` call. Will contain the fields specified by `ViewFields` in `PostSPCamlQuery`.
