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

The `errors` field can contain any of the following fields:

- `email`: `Please provide a valid email.`
- `username`: `Please provide a username with at least 4 characters.`
- `username` : `Validation len on username failed` (username must be 30 or fewer characterss)
- `username`: `Username cannot be an email.`
- `password`: `Password must be 6 characters or more.`

### Delete the Current User's Account | `DELETE /users/current`

- **Authenticated users only?** Yes
- **Authorized users only?** No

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
