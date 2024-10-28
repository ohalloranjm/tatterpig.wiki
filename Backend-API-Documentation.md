The Tatterpig backend API is JSON-based and hosted at `https://tatterpig.onrender.com/api/`.

**This documentation is incomplete.** It is missing the `/sheets` and `/labels` routes, plus a full explanation of required request headers.

## All Routes

This API is JSON-based. Requests with a body must be in JSON and must have a `Content-Type` header of `application/json`. All response bodies are JSON.

Unless otherwise noted, all fields are required for request bodies.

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

A route marked **authorized users only** will respond with the following error if the current user does not meet the authorization requirements.

```json
{
  "title": "Not Authorized",
  "message": "You do not have permission to access this resource"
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
