# Overview
We separate the user database from the other database that the services have access to. All information from the separated users database is passed to functions that need that information by using the JWT.

***

## Users database

The users database is used for authentication upon log in and responsible for the authorization for the requests since it helps to bind the user's role to the JWT. 

### Users' Tables

***

#### Users
| Column | Type | Description |
| :--- | :---: | ---: |
|UserId| UUID | This acts like the id so don't have to expose sensitive information |
|UserEmail| VARCHAR(255) | User's unique email address|
|UserName| VARCHAR(100) | User's display name |
|UserRole| User_Role_Enum | Role: 'ADMIN','INVESTIGATOR','USER'  |
|UserPassword| VARCHAR(255) | Hashed Password | 
|UserJWTIssued| TIMESTAMPTZ | Time of last Issued JWT |


***

## Cases database

This contains information that is needed for services related to cases.

### Cases' Tables

***

#### MediaType

| Column | Type | Description |
| :--- | :---: | ---: |


***

#### Cases 

| Column | Type | Description |
| :--- | :---: | ---: |


***

#### Media

| Column | Type | Description |
| :--- | :---: | ---: |

***

#### Reports

| Column | Type | Description |
| :--- | :---: | ---: |

