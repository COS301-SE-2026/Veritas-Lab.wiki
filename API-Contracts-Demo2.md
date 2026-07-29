# API Endpoints

## Authorization endpoints

### EP1: Register

**Endpoint:** `POST /api/register`

#### Request Headers

- `Content-Type: application/json`

#### Request Body

```json
{
  "username": "example_username",
  "password": "ExampleP@assword123",
  "email": "example@email.com"
}
```

#### Request Body Requirements

- The username must be unique.
- The password must meet the following requirements:
  - Must be at least 8 characters long.
  - Must include at least one uppercase character: `A-Z`.
  - Must include at least one digit: `0-9`.
  - Must include at least one lowercase character: `a-z`.
  - Must include at least one special character, for example: `!`, `@`, `#`.
- The email must be unique and meet the following requirements:
  - At least one of the following characters in any order: `0-9`, `A-Z`, `a-z`, `_`, `.`, `+`, or `-`.
  - An `@` character follows the requirement above.
  - At least one of the following characters in any order: `0-9`, `a-z`, `A-Z`, `.`, or `-`.
  - A `.` follows the requirement above.
  - At least two of the following characters in any order: `A-Z` or `a-z`.

#### Success Response

**Status Code:** `201`

```json
{
  "status": "success",
  "message": "Account created successfully"
}
```

#### Example Error Response

**Status Code:** `400`

```json
{
  "status": "error",
  "message": "Invalid or missing username"
}
```

#### Possible Error Response Codes

- `400` - Returned when there are invalid or missing fields in the request body.
- `409` - Returned when the email or username in the request body is not unique.
- `422` - Validation Error 

---

### EP2: Login

**Endpoint:** `POST /api/login`

#### Request Headers

- `Content-Type: application/json`

#### Request Body

```json
{
  "username": "example_username",
  "password": "ExampleP@assword123"
}
```

#### Request Body Requirements

- The password must meet the following requirements:
  - Must be at least 8 characters long.
  - Must include at least one uppercase character: `A-Z`.
  - Must include at least one digit: `0-9`.
  - Must include at least one lowercase character: `a-z`.
  - Must include at least one special character, for example: `!`, `@`, `#`.

#### Success Response

**Status Code:** `200`

```json
{
  "status": "success",
  "token": "Example_token_here"
}
```

#### Example Error Response

**Status Code:** `401`

```json
{
  "status": "error",
  "message": "Invalid or missing username"
}
```

#### Possible Error Response Codes

- `400` - Returned when the password or email in the request body does not meet requirements.
- `401` - Returned when the password is incorrect.
- `404` - Returned when the user does not exist.
- `409` - Returned when the email or username in the request body is not unique.
-  `422` - Validation Error  

----
### EP3: Fetch Users
Endpoint: Post /api/fetchUsers

#### Request Headers
	No parameters

#### Request Body

	No parameters


#### Success Response
status code: 200
application/json
```
{
	"status": "success",
	"users": user[]
}
```
users would have a list of all the users and appropriate details
#### Example Error Response
application/json
status code: 403

```
{
	"status":"error",
	"message": "User unauthorized"
}
```
#### Possible Error Response Codes

- 401- Returned when JWT is invalid
- 500 - Returned when an Unknown server error occurs
----
### EP4: Change a user's role
Endpoint: POST /api/changeUserRole

#### Request Headers
	No parameters

#### Request Body
json:
```
{
  "userId": "string",
  "NewRole": "string"
}
```

#### Success Response
status code: 200
application/json
```
{
"status": "success",
"message": "User role updated to {new_role} successfully"
}
```
{new_role} is the new role of the individual
#### Example Error Response
application/json
status code: 403

```
{
	"status": "error",
	"message": "User unauthorized"
}
```
#### Possible Error Response Codes

- 400 - When a Bad request is sent to the endpoint
- 401- Returned when JWT is 
- 403 -When the admin tries to change their own role or the user does not have authorization to use this endpoint
- 404 - When the user is not found
- 500 - Returned when an Unknown server error occurs or database error
  
----
### EP5: Delete User
Endpoint: DELETE /api/users/{user_id}

#### Request Headers
	user_id : string 
	This is the user's uuid

#### Request Body
	No requesst Body
#### Success Response
status code: 200
application/json
```
{
  "status": "success",
  "message": "User deleted successfully."
}
```

#### Example Error Response
application/json
status code: 403

```
{
	"status": "error",
	"message": "User unauthorized"
}
```
#### Possible Error Response Codes

- 400 - When a Bad request is sent to the endpoint or when the Admin tries to delete themselves
- 401- Returned when JWT is 
- 403 -  the user does not have authorization to use this endpoint
- 404 - When the user is not found
- 500 - Returned when an Unknown server error occurs or database error

----
### EP6: Refresh token
Endpoint: /api/refreshToken

#### Request Headers
	 No paramters

#### Request Body
	No requesst Body
#### Success Response
status code: 200
application/json
```
{
"status": "success",
"message": "Token does not need refreshing"
}
```
or
```
{
"status": "success",
"message": "Token refreshed"
}
```
#### Example Error Response
application/json
status code: 401

```
{
	"status": "error",
	"message": "Token missing required fields"
}
```
#### Possible Error Response Codes

- 401- When the user is not authenticated
- 500 - Returned when an Unknown server error occurs or database error

---

## Cases