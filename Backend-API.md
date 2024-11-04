The Tatterpig backend API is JSON-based and hosted at https://tatterpig.onrender.com/api/.

## All Routes

This API is JSON-based. Requests with a body must be in JSON and must have a `Content-Type` header of `application/json`. All response bodies are JSON.

Unless otherwise noted, all fields listened in request bodies are required and may not be `null`.

### Routes Requiring Authentication and/or Authorization

#### 401: Aunthentication Required

If a route is marked as **requires authentication,** it will respond with the following error message if no authorization is present.

```json
{
  "title": "Authentication Required",
  "message": "Authentication required to access this resource"
}
```

#### 403: Authorization Required

A route marked **authorized users only** will respond with the following error if the current user does not meet the authorization requirements—most often, being an owner of the resource in qusetion.

```json
{
  "title": "Not Authorized",
  "message": "You do not have permission to access this resource"
}
```

#### 403: Invalid CSRF Token

Non-`GET` requests made to this API through means other than the user-facing GUI at https://tatterpig.onrender.com/ will result in a `403: Forbidden` response with the following JSON body:

```json
{
  "title": "Server Error",
  "message": "invalid csrf token"
}
```

## User Routes

### Sign Up | `POST /users`

- **Requires authentication?** No
- **Authorized users only?** No

#### Request Body

```json
{
  "email": "example@email.io",
  "username": "example-username",
  "password": "example-password"
}
```

#### 200: Success

```json
{
  "user": {
    "id": 1,
    "email": "example@email.io",
    "username": "example-username"
  }
}
```

#### 404: Bad Request

```json
{
  "title": "Bad Request",
  "message": "Bad request.",
  "errors": {}
}
```

The `errors` object can contain any of the following fields:

- `email`: `Please provide a valid email.`
- `username`: `Please provide a username with at least 4 characters.`
- `username` : `Validation len on username failed` (username must be 30 or fewer characterss)
- `username`: `Username cannot be an email.`
- `password`: `Password must be 6 characters or more.`

### Delete the Current User's Account | `DELETE /users/current`

- **Authenticated users only?** Yes
- **Authorized users only?** No
  can

#### 200: Success

```json
{
  "message": "Successfully deleted account",
  "user": {
    "id": 1,
    "email": "example@email.io",
    "username": "example-username"
  }
}
```

## Session Routes

### Log In | `POST /session`

- **Requires authentication?** No
- **Authorized users only?** No

#### Request Body

```json
{
  "credential": "example-credential",
  "password": "example-password"
}
```

The `credential` field may either be an email or a username.

#### 200: Successs

```json
{
  "user": {
    "id": 1,
    "email": "example@email.io",
    "username": "example-username"
  }
}
```

#### 401: Login Failed

```json
{
  "title": "Login failed",
  "message": "Login failed",
  "errors": {
    "credential": "The provided credentials were invalid."
  }
}
```

This response is returned if the credential and password do not match any existing user records.

### Log Out | `DELETE /session`

- **Requires authentication?** No
- **Authorized users only?** No

#### 200: Successs

```json
{
  "message": "success"
}
```

### Get the Current User | `GET /session`

- **Requires authentication?** No
- **Authorized users only?** No

#### 200: Success (If Logged In)

```json
{
  "user": {
    "id": 1,
    "email": "example@email.io",
    "username": "example-username"
  }
}
```

#### 200: Successs (If Logged Out)

```json
{
  "user": null
}
```

## Sheet Routes

### View All Public Sheets | `GET /sheets`

- **Requires authentication?** No
- **Authorized users only?** No

#### 200: Success

```json
{
  "sheets": [
    {
      "id": 1,
      "ownerId": 1,
      "name": "Example Sheet Name",
      "description": "Example sheet description.",
      "public": true,
      "createdAt": "1970-01-01T00:00:00.000Z",
      "updatedAt": "1970-01-01T00:00:00.000Z"
    }
  ]
}
```

### View All Sheets Owned by the Current User | `GET /sheets/current`

- **Requires authentication?** Yes
- **Authorized users only?** No

#### 200: Sucess

```json
{
  "sheets": [
    {
      "id": 1,
      "ownerId": 1,
      "name": "Example Sheet Name",
      "description": "Example sheet description.",
      "public": true,
      "createdAt": "1970-01-01T00:00:00.000Z",
      "updatedAt": "1970-01-01T00:00:00.000Z",
      "SheetLabels": [
        {
          "labelId": 1,
          "name": "Example Label Name",
          "dataType": "string",
          "labelOwnerId": 1,
          "index": 0,
          "value": "example-value",
          "sheetId": 1,
          "createdAt": "1970-01-01T00:00:00.000Z",
          "updatedAt": "1970-01-01T00:00:00.000Z"
        }
      ]
    }
  ]
}
```

The `dataType` field of a `SheetsLabel` object may be one of `number`, `boolean`, or `string`.

### View the Details of a Specific Sheet | `GET /sheets/:sheetId`

- **Requires authentication?** No
- **Authorized users only?** Yes if the sheet is private, otherwise no

#### 200: Success

```json
{
  "sheet": {
    "id": 1,
    "ownerId": 1,
    "name": "Example Sheet Name",
    "public": true,
    "description": "Example sheet description.",
    "createdAt": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z",
    "SheetLabels": [
      {
        "sheetId": 1,
        "labelId": 1,
        "labelOwnerId": 1,
        "dataType": "string",
        "value": "example-value",
        "index": 0,
        "createdAt": "1970-01-01T00:00:00.000Z",
        "updatedAt": "1970-01-01T00:00:00.000Z",
        "name": "Strength"
      }
    ]
  }
}
```

### Create a New Sheet | `POST /sheets`

- **Requires authentication?** Yes
- **Authorized users only?** Yes

#### Request Body

```json
{
  "name": "Example Sheet Name",
  "description": "Example sheet description."
}
```

The `description` field may be missing or null.

#### 201: Created

```json
{
  "message": "Successfully created sheet",
  "sheet": {
    "id": 1,
    "name": "Example Sheet Name",
    "description": "Example sheet description.",
    "public": false,
    "ownerId": 1,
    "updatedAt": "1970-01-01T00:00:00.000Z",
    "createdAt": "1970-01-01T00:00:00.000Z"
  }
}
```

#### 400: Bad Request

```json
{
  "title": "Validation Error",
  "message": "",
  "errors": {}
}
```

The `errors` object can contain any of the following fields:

- `name`: `Sheet.name cannot be null`
- `name`: `Name is required`
- `name`: `Name must be 50 or fewer characters`
- `description`: `Description must be 2000 or fewer characters`

The `message` field for this response is current exhibiting unexpected behavior, which should be fixed with the next backend update.

### Update a Sheet | `PUT /sheets/:sheetId`

- **Requires authentication?** Yes
- **Authorized users only?** Yes

#### Request Body

```json
{
  "name": "New Sheet Name",
  "description": "New sheet description.",
  "public": true
}
```

#### 200: Success

```json
{
  "sheet": {
    "id": 1,
    "name": "New Sheet Name",
    "description": "New sheet description.",
    "public": true,
    "ownerId": 21,
    "createdAt": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z"
  }
}
```

#### 400: Bad Request (missing fields)

```json
{
  "title": "Bad Request",
  "message": "Bad request.",
  "errors": {}
}
```

The `errors` object can contain any of the following fields:

- `name`: `Name is required`
- `description`: `Description is required`
- `public`: `Public is required`

#### 400: Bad Request (all other)

```json
{
  "title": "Validation Error",
  "message": "",
  "errors": {}
}
```

The `errors` object can contain any of the following fields:

- `name`: `Name is required`
- `name`: `Name must be 50 or fewer characters`
- `name`: `Sheet.name cannot be null`
- `description`: `Description must be 2000 or fewer characters`

The `message` field for this response is current exhibiting unexpected behavior, which should be fixed with the next backend update.

#### 404: Sheet Not Found

```json
{
  "title": "Resource Not Found",
  "message": "Sheet not found"
}
```

### Delete a Sheet | `DELETE /sheets/:sheetId`

- **Requires authentication?** Yes
- **Authorized users only?** Yes

#### 200: Success

```json
{
  "message": "Successfully deleted",
  "sheet": {
    "id": 1,
    "ownerId": 1,
    "name": "Example Sheet Name",
    "public": true,
    "description": "Example sheet description.",
    "createdAt": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z"
  }
}
```

#### 404: Sheet Not Found

```json
{
  "title": "Resource Not Found",
  "message": "Sheet not found"
}
```

## Label Routes

### View All Labels Owned by the Current User | `GET /labels/current`

- **Requires authentication?** Yes
- **Authorized users only?** No

#### 200: Success

```json
{
  "labels": [
    {
      "id": 1,
      "ownerId": 1,
      "name": "Example Label Name",
      "dataType": "string",
      "createdAt": "1970-01-01T00:00:00.000Z",
      "updatedAt": "1970-01-01T00:00:00.000Z",
      "SheetLabels": [
        {
          "sheetId": 1,
          "name": "Example Sheet Name",
          "description": "Example sheet description.",
          "public": true,
          "sheetOwnerId": 21,
          "index": 0,
          "value": "example-value",
          "labelId": 1,
          "createdAt": "1970-01-01T00:00:00.000Z",
          "updatedAt": "1970-01-01T00:00:00.000Z"
        }
      ]
    }
  ]
}
```

### View the Details of a Specific Label | `GET /labels/:labelId`

- **Requires authentication?** Yes
- **Authorized users only?** Yes

#### 200: Success

```json
{
  "label": {
    "id": 1,
    "ownerId": 1,
    "name": "Example Label Name",
    "dataType": "string",
    "createdAt": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z",
    "SheetLabels": [
      {
        "sheetId": 1,
        "name": "Example Sheet Name",
        "description": "Example sheet description.",
        "public": true,
        "sheetOwnerId": 21,
        "index": 0,
        "value": "example-value",
        "labelId": 1,
        "createdAt": "1970-01-01T00:00:00.000Z",
        "updatedAt": "1970-01-01T00:00:00.000Z"
      }
    ]
  }
}
```

#### 404: Label Not Found

```json
{
  "title": "Resource Not Found",
  "message": "Label not found"
}
```

### Create a New Label | `POST /labels`

- **Requires authentication?** Yes
- **Authorized users only?** No

#### Request Body

```json
{}
```

#### 201: Created

```json
{
  "message": "Successfully created label",
  "label": {
    "id": 1,
    "name": "Example Label Name",
    "dataType": "string",
    "ownerId": 1,
    "updatedAt": "1970-01-01T00:00:00.000Z",
    "createdAt": "1970-01-01T00:00:00.000Z"
  }
}
```

#### 400: Bad Request

```json
{
  "title": "Validation Error",
  "message": "",
  "errors": {}
}
```

The `errors` object can contain any of the following fields:

- `name`: `Label.name cannot be null`
- `name`: `Label name is required`
- `name`: `Name must be 50 or fewer characters`
- `dataType`: `Label.dataType cannot be null`
- `dataType`: `Validation isIn on dataType failed` (if `dataType` is not one of `number`, `string`, or `boolean`)

The `message` field for this response is current exhibiting unexpected behavior, which should be fixed with the next backend update.

### Update a Label | `PUT /labels/:labelId`

- **Requires authentication?** Yes
- **Authorized users only?** Yes

#### Request Body

```json
{
  "name": "New Label Name",
  "dataType": "number"
}
```

#### 200: Success

```json
{
  "message": "Success",
  "label": {
    "id": 1,
    "ownerId": 1,
    "name": "New Label Name",
    "dataType": "number",
    "createdAt": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z",
    "SheetLabels": [
      {
        "sheetId": 1,
        "name": "Example Sheet Name",
        "description": "Example sheet description.",
        "public": true,
        "sheetOwnerId": 21,
        "index": 0,
        "value": "example-value",
        "labelId": 1,
        "createdAt": "1970-01-01T00:00:00.000Z",
        "updatedAt": "1970-01-01T00:00:00.000Z"
      }
    ]
  }
}
```

#### 400: Bad Request (missing, null, or empty fields)

```json
{
  "title": "Bad Request",
  "message": "Bad request.",
  "errors": {
    "name": "Name is required",
    "dataType": "Data type is required"
  }
}
```

The `errors` object can contain either of the following fields:

- `name`: `Name is required`
- `dataType`: `Data type is required`

#### 400: Bad Request (all other)

```json
{
  "title": "Validation Error",
  "message": "",
  "errors": {}
}
```

The `errors` object can contain either of the following fields:

- `name`: `Name must be 50 or fewer characters`
- `dataType`: `Validation isIn on dataType failed` (if `dataType` is not one of `number`, `string`, or `boolean`)

The `message` field for this response is current exhibiting unexpected behavior, which should be fixed with the next backend update.

#### 404: Label Not Found

```json
{
  "title": "Resource Not Found",
  "message": "Label not found"
}
```

### Delete a Label | `DELETE /labels/:labelId`

- **Requires authentication?** Yes
- **Authorized users only?** Yes

#### 200: Success

```json
{
  "message": "Successfully deleted",
  "label": {
    "id": 1,
    "ownerId": 1,
    "name": "Example Label Name",
    "dataType": "string",
    "createdAt": "2024-10-23T17:48:14.697Z",
    "updatedAt": "2024-10-23T17:48:14.697Z"
  }
}
```

#### 404: Label Not Found

```json
{
  "title": "Resource Not Found",
  "message": "Label not found"
}
```

## SheetLabel Routes

### Associate a Label with a Sheet | `POST /sheets/:sheetId/labels`

- **Requires authentication?** Yes
- **Authorized users only?** Yes

#### Request Body

```json
{
  "labelId": 1,
  "value": "example-value"
}
```

The `value` field is optional and nullable _unless_ the label has a `dataType` of `boolean`.

#### 200: Success

```json
{
  "message": "Success",
  "sheetLabel": {
    "sheetId": 1,
    "labelId": 1,
    "value": "example-value",
    "index": 0,
    "updatedAt": "1970-01-01T00:00:00.000Z",
    "createdAt": "1970-01-01T00:00:00.000Z"
  }
}
```

#### 400: Bad Request (`value` is >500 characters long or is `""`)

```json
{
  "title": "Validation Error",
  "message": "Validation error: Value must be 500 or fewer characters",
  "errors": {
    "value": "Value must be 500 or fewer characters"
  }
}
```

#### 400: Bad Request (all other)

```json
{
  "title": "Bad Request",
  "message": "Bad request.",
  "errors": {
    "value": "Value is required",
    "value": "Value must be a number",
    "Value must be true or false"
  }
}
```

The `errors` > `value` field is one of the following:

- `Value is required`
- `Value must be a number` (if the `dataType` of the label is `number`)
- `Value must be true or false` (if the `dataType` of the label is `boolean`)

#### 404: Resource Not Found

```json
{
  "title": "Resource Not Found",
  "message": ""
}
```

The `message` field is one of `Label not found` (the label doesn't exist, and the sheet may or may not exist) or `Sheet not found` (the label exists, and the sheet doesn't).

### Change the Value of a SheetLabel Instance | `PUT /sheets/:sheetId/labels/:labelId`

- **Requires authentication?** Yes
- **Authorized users only?** Yes

#### Request Body

```json
{
  "value": "example-new-value"
}
```

#### 200: Success

```json
{
  "message": "Success",
  "sheetLabel": {
    "sheetId": 1,
    "labelId": 308,
    "value": "example-new-value",
    "index": 0,
    "createdAt": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z",
    "Sheet": {
      "id": 1,
      "ownerId": 1,
      "name": "Example Sheet Name",
      "public": true,
      "description": "Example sheet description.",
      "createdAt": "1970-01-01T00:00:00.000Z",
      "updatedAt": "1970-01-01T00:00:00.000Z"
    },
    "Label": {
      "id": 1,
      "ownerId": 1,
      "name": "Example Label Name",
      "dataType": "string",
      "createdAt": "1970-01-01T00:00:00.000Z",
      "updatedAt": "1970-01-01T00:00:00.000Z"
    }
  }
}
```

#### 400: Bad Request (`value` is >500 characters long or is `""`)

```json
{
  "title": "Validation Error",
  "message": "Validation error: Value must be 500 or fewer characters",
  "errors": {
    "value": "Value must be 500 or fewer characters"
  }
}
```

#### 400: Bad Request (all other)

```json
{
  "title": "Bad Request",
  "message": "Bad request.",
  "errors": {
    "value": "Value is required",
    "value": "Value must be a number",
    "Value must be true or false"
  }
}
```

The `errors` > `value` field is one of the following:

- `Value is required`
- `Value must be a number` (if the `dataType` of the label is `number`)
- `Value must be true or false` (if the `dataType` of the label is `boolean`)

#### 404: Instance Not Found

```json
{
  "title": "Resource Not Found"
}
```

### Reorder a Sheet's Labels | `PUT /sheets/:sheetId/labels`

- **Requires authentication?** Yes
- **Authorized users only?** Yes

#### Request Body

```json
{ "order": [1] }
```

The `order` array should contain every `labelId` associated with the sheet, in the intended order.

#### 200: Success

```json
{
  "message": "Success",
  "sheet": {
    "id": 1,
    "ownerId": 1,
    "name": "Example Sheet Name",
    "public": true,
    "description": "Example sheet description.",
    "createdAt": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z",
    "SheetLabels": [
      {
        "sheetId": 1,
        "labelId": 1,
        "value": "example-value",
        "index": 0,
        "createdAt": "1970-01-01T00:00:00.000Z",
        "updatedAt": "1970-01-01T00:00:00.000Z",
        "Label": {
          "id": 1,
          "ownerId": 1,
          "name": "Example Label Name",
          "dataType": "string",
          "createdAt": "1970-01-01T00:00:00.000Z",
          "updatedAt": "1970-01-01T00:00:00.000Z"
        }
      }
    ]
  }
}
```

#### 404: Resource Not Found

```json
{
  "title": "Resource Not Found",
  "message": ""
}
```

The `message` field is one of `Sheet not found` or `Sheet label not found`.

### Disassociate a Label from a Sheet | `DELETE /sheets/:sheetId/labels/:labelId`

- **Requires authentication?** Yes
- **Authorized users only?** Yes

#### 200: Success

```json
{
  "message": "Successfully deleted",
  "sheetLabel": {
    "sheetId": 1,
    "labelId": 1,
    "value": "example-value",
    "index": 0,
    "createdAt": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z",
    "Sheet": {
      "id": 1,
      "ownerId": 1,
      "name": "Example Sheet Name",
      "public": true,
      "description": "Example sheet description.",
      "createdAt": "1970-01-01T00:00:00.000Z",
      "updatedAt": "1970-01-01T00:00:00.000Z"
    },
    "Label": {
      "id": 1,
      "ownerId": 1,
      "name": "Example Label Name",
      "ephemeral": false,
      "dataType": "string",
      "createdAt": "1970-01-01T00:00:00.000Z",
      "updatedAt": "1970-01-01T00:00:00.000Z"
    }
  }
}
```

#### 404: Instance Not Found

```json
{
  "title": "Resource Not Found"
}
```
