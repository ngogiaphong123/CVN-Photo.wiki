# API Specification <!-- omit in toc -->
## Table of Contents <!-- omit in toc -->
- [1. Register](#1-register)
- [2. Login](#2-login)
- [3. Get me](#3-get-me)
- [4. Refresh token](#4-refresh-token)
- [5. Logout](#5-logout)
- [6. Upload Avatar](#6-upload-avatar)
- [7. Update Profile](#7-update-profile)
- [8. Get User Categories](#8-get-user-categories)
- [9. Get Photos In Category](#9-get-photos-in-category)
- [10. Get Photos Not In Category By Page](#10-get-photos-not-in-category-by-page)
- [11. Create Category](#11-create-category)
- [12. Update Category](#12-update-category)
- [13. Delete Category](#13-delete-category)
- [14. Get Photos](#14-get-photos)
- [15. Get Photo By Page](#15-get-photo-by-page)
- [16. Get Photo](#16-get-photo)
- [17. Upload Photo](#17-upload-photo)
- [18. Update Photo](#18-update-photo)
- [19. Delete Photo](#19-delete-photo)
- [20. Add Photo To Category](#20-add-photo-to-category)
- [21. Remove Photo From Category](#21-remove-photo-from-category)


### 1. Register
```http
POST /auth/register
```
Description: Register a new user with the given credentials.
Body:

| Body          | Type     | Constraints                                                                                                         |
| :------------ | :------- | :------------------------------------------------------------------------------------------------------------------ |
| `displayName` | `string` | Must be between 3 and 24 characters.                                                                                |
| `password`    | `string` | Must be between 8 and 32 characters and contain at least one lowercase letter, one uppercase letter and one number. |
| `email`       | `string` | Must be email format.                                                                                               |

Response:
```json
{
    "statusCode": 201,
    "message": "Register successfully",
    "data": {
        "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJsb2NhbGhvc3QiLCJpYXQiOjE3MDE3Njg4OTMsImV4cCI6MTcwMTg1NTI5MywidXNlcklkIjoiNzc5NGZjYjUtMDA2Zi00ZTlkLWI4NjMtZWQ4MTRlZjRjYjU4In0.CcPoH6W8nCx_OEwN4L3485kEUE11m_dYpipbmuxuYXzo6Gl3fBqXUZmufNie8Y4dpeRhERfsKgrNrGXfuRJq_z4aE4lmMLnecS4-4LpMXaxKzLfWQwdV6YYuSgVqC1VhjWfTveFoZ0hubAowOwGmvToeWGg1pVDE9F5hItK1hNA",
        "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJsb2NhbGhvc3QiLCJpYXQiOjE3MDE3Njg4OTMsImV4cCI6MTcwNDM2MDg5MywidXNlcklkIjoiNzc5NGZjYjUtMDA2Zi00ZTlkLWI4NjMtZWQ4MTRlZjRjYjU4In0.FhH9zkq2yC90Zz78PTFHmDolmXNOpDUrK0Lmqhxwi1lNJj_SofxwcDZ7dqrYzHyx7KADNI7Dr9f_QSihM70j0f2Sw8QR2R-KSanCzPqbIKT4_FG4Ht83UHqcIKPqKji90g5T8mLO4WwqsaOpPRNaLGs9rlZ5yQqFjcrUQNfoBus",
        "user": {
            "id": "7794fcb5-006f-4e9d-b863-ed814ef4cb58",
            "email": "ngogiaphong2123@gmail.com",
            "displayName": "Jasmine",
            "avatar": "https://res.cloudinary.com/giaphong/image/upload/v1691461869/Nestjs/ybqnyrvjqumszbap3ayt.jpg",
            "avatarPublicId": "ybqnyrvjqumszbap3ayt",
            "createdAt": "2023-12-05 09:34:53.000",
            "updatedAt": "2023-12-05 09:34:53.000"
        }
    }
}
```
Response status codes:
| Status code | Message                 | Description                                                                                   |
| :---------- | :---------------------- | :-------------------------------------------------------------------------------------------- |
| `201`       | `Register successfully` | The user has been registered successfully.                                                    |
| `400`       | `Validation Failed`     | The request body violates the validation rules listed above.                                  |
| `400`       | `Email already exists`  | The email has been used by another user.                                                      |
| `500`       | `Internal server error` | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 2. Login
```http
POST /auth/login
```
Description: Login with the given credentials.
Body:

| Body       | Type     | Constraints                                                                                                         |
| :--------- | :------- | :------------------------------------------------------------------------------------------------------------------ |
| `password` | `string` | Must be between 8 and 32 characters and contain at least one lowercase letter, one uppercase letter and one number. |
| `email`    | `string` | Must be email format.                                                                                               |

Response:
```json
{
    "statusCode": 200,
    "message": "Login successfully",
    "data": {
        "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJsb2NhbGhvc3QiLCJpYXQiOjE3MDE3NjkzNDksImV4cCI6MTcwMTg1NTc0OSwidXNlcklkIjoiMTI3ZWE1ZGMtZDMzZi00YzczLWFkZTctNmYyNGJmNjg2YjY3In0.Ow6kzQY-xAzxPHaiuUHT_ypjtsU_GkTfBwze7gXLPSLWAL14sWyBW9AmB-xKHopm2F7YGW-JrFVKD8SQqepPifFTSQe0BUzFFqdC45q_gxU8WTF9dEI_T0ixCtxeoGGnrWCj1iP4GeMh8FOEyzwbSagx-0fHPVZDdSvRbsaa8nI",
        "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJsb2NhbGhvc3QiLCJpYXQiOjE3MDE3NjkzNDksImV4cCI6MTcwNDM2MTM0OSwidXNlcklkIjoiMTI3ZWE1ZGMtZDMzZi00YzczLWFkZTctNmYyNGJmNjg2YjY3In0.UU1hNInswVHgjkvOCTVtdUQ2TR-_yM5yqOABSnQMrAumwjDR6Szvh6hK8ns9DHFkQ6Q8HTtF71a61Y3zZDwUhFdI-YMx6-A2yEcl-g_KXUCi-LPhTDk8a9v6PTOQ7irXlY5OxEhPnq9hnw_dfo9SGd8oXmMVtg5IQj1Tdjyq3CQ",
        "user": {
            "id": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
            "email": "phong1@gmail.com",
            "displayName": "Jasmine",
            "avatar": "https://res.cloudinary.com/giaphong/image/upload/v1691461869/Nestjs/ybqnyrvjqumszbap3ayt.jpg",
            "avatarPublicId": "ybqnyrvjqumszbap3ayt",
            "createdAt": "2023-12-05 06:15:21.000",
            "updatedAt": "2023-12-05 08:51:35.000"
        }
    }
}
```

Response status codes:
| Status code | Message                 | Description                                                                                   |
| :---------- | :---------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Login successfully`    | The user has been logged in successfully.                                                     |
| `400`       | `Validation Failed`     | The request body violates the validation rules listed above.                                  |
| `400`       | `Email not found`       | The email does not exist.                                                                     |
| `400`       | `Incorrect password`    | The password is incorrect.                                                                    |
| `500`       | `Internal server error` | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 3. Get me
```http
GET /auth/me
```
Description: Get the current user information.
Authorization header:
```
Bearer ${accessToken}
```
Response:
```json
{
    "statusCode": 200,
    "message": "Get me successfully",
    "data": {
        "id": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
        "email": "phong1@gmail.com",
        "displayName": "Jasmine",
        "avatar": "https://res.cloudinary.com/giaphong/image/upload/v1691461869/Nestjs/ybqnyrvjqumszbap3ayt.jpg",
        "avatarPublicId": "ybqnyrvjqumszbap3ayt",
        "createdAt": "2023-12-05 06:15:21.000",
        "updatedAt": "2023-12-05 09:42:29.000"
    }
}
```
Response status codes:
| Status code | Message                 | Description                                                                                   |
| :---------- | :---------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Get me successfully`   | The user information has been retrieved successfully.                                         |
| `401`       | `Invalid Access Token`  | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`  | The access token is expired.                                                                  |
| `500`       | `Internal server error` | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 4. Refresh token
```http
POST /auth/refresh
```
Description: Refresh the access token.
Body:
| Body           | Type     | Constraints  |
| :------------- | :------- | :----------- |
| `refreshToken` | `string` | **Required** |

Response:
```json
{
    "statusCode": 200,
    "message": "Refresh token successfully",
    "data": {
        "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJsb2NhbGhvc3QiLCJpYXQiOjE3MDE3Njk4OTgsImV4cCI6MTcwMTg1NjI5OCwidXNlcklkIjoiMTI3ZWE1ZGMtZDMzZi00YzczLWFkZTctNmYyNGJmNjg2YjY3In0.QXqzDz8gR2MDSMHcpOh_omrweRmHmHKIUdzCsiuUKGsQ8IAy2IUUNjLgfd0NKw7IEqHkMA4exroOd1OGlhRfyWUovH7BONbQ_iCSyfegcxmlhrGz-qFaIJo44nUWo1T3pfGR-mmoAl9_HYe6gNxfSiJJMAt6d8a9vhoKXDC1l5U",
        "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJsb2NhbGhvc3QiLCJpYXQiOjE3MDE3Njk4OTgsImV4cCI6MTcwNDM2MTg5OCwidXNlcklkIjoiMTI3ZWE1ZGMtZDMzZi00YzczLWFkZTctNmYyNGJmNjg2YjY3In0.H5Z9GZpD6spxykmiUKx7k4tP9kID6wqvyq7fyf3vawQlsagUch1aDX3pTFs-nuIBeQo4A1DI-AFqrzl-lZvPsLt81ri0m3XUpcTeO6M9-xGucD4lTo_TDlfrXjwcau-gS57ZnA6m1XbPbdlg9vDOKAzUPpDBEW8Tk69xOAZs2kY"
    }
}
```
Response status codes:
| Status code | Message                 | Description                                                                                   |
| :---------- | :---------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Refresh token`         | The access token has been refreshed successfully.                                             |
| `400`       | `Validation Failed`     | The request body violates the validation rules listed above.                                  |
| `401`       | `Invalid Refresh Token` | The refresh token is invalid.                                                                 |
| `500`       | `Internal server error` | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 5. Logout
```http
GET /auth/logout
```
Description: Logout the current user.
Authorization header:
```
Bearer ${accessToken}
```
Response:
```json
{
    "statusCode": 200,
    "message": "Logout successfully",
    "data": {
        "accessToken": "",
        "refreshToken": ""
    }
}
```
Response status codes:
| Status code | Message                 | Description                                                                                   |
| :---------- | :---------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Logout successfully`   | The user has been logged out successfully.                                                    |
| `401`       | `Invalid Access Token`  | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`  | The access token is expired.                                                                  |
| `500`       | `Internal server error` | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 6. Upload Avatar
```http
POST /users/upload-avatar
```
Description: Upload avatar for the current user.
Authorization header:
```
Bearer ${accessToken}
```
Body:
| Body     | Type   | Constraints  |
| :------- | :----- | :----------- |
| `avatar` | `File` | **Required** |

Response:
```json
{
    "statusCode": 200,
    "message": "Upload avatar successfully",
    "data": {
        "id": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
        "email": "phong1@gmail.com",
        "displayName": "Jasmine",
        "avatar": "https://res.cloudinary.com/giaphong/image/upload/v1701770040/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/byxggpbk3oerd6rjrenc.jpg",
        "avatarPublicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/byxggpbk3oerd6rjrenc",
        "createdAt": "2023-12-05 06:15:21.000",
        "updatedAt": "2023-12-05 09:54:00.000"
    }
}
```
Response status codes:
| Status code | Message                 | Description                                                                                   |
| :---------- | :---------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Upload avatar`         | The avatar has been uploaded successfully.                                                    |
| `400`       | `Validation Failed`     | The request body violates the validation rules listed above.                                  |
| `401`       | `Invalid Access Token`  | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`  | The access token is expired.                                                                  |
| `500`       | `Internal server error` | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 7. Update Profile
```http
PUT /users/update-profile
```
Description: Update profile for the current user.
Authorization header:
```
Bearer ${accessToken}
```
Body:
| Body          | Type     | Constraints                          |
| :------------ | :------- | :----------------------------------- |
| `displayName` | `string` | Must be between 3 and 24 characters. |

Response:
```json
{
    "statusCode": 200,
    "message": "Update profile successfully",
    "data": {
        "id": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
        "email": "phong1@gmail.com",
        "displayName": "Jasmine",
        "avatar": "https://res.cloudinary.com/giaphong/image/upload/v1701770040/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/byxggpbk3oerd6rjrenc.jpg",
        "avatarPublicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/byxggpbk3oerd6rjrenc",
        "createdAt": "2023-12-05 06:15:21.000",
        "updatedAt": "2023-12-05 09:54:54.000"
    }
}
```
Response status codes:
| Status code | Message                 | Description                                                                                   |
| :---------- | :---------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Update profile`        | The profile has been updated successfully.                                                    |
| `400`       | `Validation Failed`     | The request body violates the validation rules listed above.                                  |
| `401`       | `Invalid Access Token`  | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`  | The access token is expired.                                                                  |
| `500`       | `Internal server error` | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 8. Get User Categories
```http
GET /categories
```
Description: Get all categories of the current user.
Authorization header:
```
Bearer ${accessToken}
```
Response:
```json
{
    "statusCode": 200,
    "message": "Get user categories successfully",
    "data": [
        {
            "id": "a56a6b14-367b-4f80-b971-f52b89297235",
            "name": "uncategorized",
            "memo": "",
            "url": "",
            "publicId": "",
            "createdAt": "2023-12-05 06:15:21.000",
            "updatedAt": "2023-12-05 06:15:21.000"
        },
        {
            "id": "ea56f326-8dc0-43c4-a80d-94a714bd5111",
            "name": "favorite",
            "memo": "",
            "url": "",
            "publicId": "",
            "createdAt": "2023-12-05 06:15:21.000",
            "updatedAt": "2023-12-05 06:15:21.000"
        }
    ]
}
```
Response status codes:
| Status code | Message                          | Description                                                                                   |
| :---------- | :------------------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | Get user categories successfully | The user categories have been retrieved successfully.                                         |
| `401`       | `Invalid Access Token`           | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`           | The access token is expired.                                                                  |
| `500`       | Internal server error            | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 9. Get Photos In Category
```http
GET /categories/${categoryId}/photos
```
Description: Get all photos in the given category.
Authorization header:
```
Bearer ${accessToken}
```
Response:
```json
{
    "statusCode": 200,
    "message": "Get category photos successfully",
    "data": [
        {
            "id": "26517faa-58d5-46b7-9bc7-0bbda20de5da",
            "name": "Asset-33-1.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/v1701757575/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/hial4zgjvznr7ae8i1js.png",
            "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/hial4zgjvznr7ae8i1js",
            "size": "144366",
            "createdAt": "2023-12-05 06:26:16.000",
            "updatedAt": "2023-12-05 06:26:16.000"
        },
        {
            "id": "4eb96316-ca5e-4a89-b9d4-ea7f9f3257a3",
            "name": "1686066877202.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/v1701761758/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/mq2jxl6tznr08xsvz5gs.png",
            "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/mq2jxl6tznr08xsvz5gs",
            "size": "55823",
            "createdAt": "2023-12-05 07:35:58.000",
            "updatedAt": "2023-12-05 07:35:58.000"
        },
        {
            "id": "866b6ef1-c450-40c1-9a91-e7619768a0c1",
            "name": "Asset-33-1.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/v1701761759/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/dd2omt38xvo8kllzkslv.png",
            "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/dd2omt38xvo8kllzkslv",
            "size": "144366",
            "createdAt": "2023-12-05 07:35:59.000",
            "updatedAt": "2023-12-05 07:35:59.000"
        },
        {
            "id": "c6a97db0-d843-48fd-84e9-81e9b4064601",
            "name": "1686066877202.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/v1701757574/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/eeegkhqsk1how5n5zvua.png",
            "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/eeegkhqsk1how5n5zvua",
            "size": "55823",
            "createdAt": "2023-12-05 06:26:15.000",
            "updatedAt": "2023-12-05 06:26:15.000"
        }
    ]
}
```
Response status codes:
| Status code | Message                          | Description                                                                                   |
| :---------- | :------------------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | Get category photos successfully | The category photos have been retrieved successfully.                                         |
| `401`       | `Invalid Access Token`           | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`           | The access token is expired.                                                                  |
| `500`       | `Internal server error`          | The server encountered an unexpected condition that prevented it from fulfilling the request. |
### 10. Get Photos Not In Category By Page
```http
GET /categories/${categoryId}/photos/not-in-category/pagination?page=${page}&limit={limit}
```
Description: Get all photos not in the given category by page.
Authorization header:
```
Bearer ${accessToken}
```
Response:
```json
{
    "statusCode": 200,
    "message": "Get category photos successfully",
    "data": [
        {
            "id": "be45d362-db46-4710-8bda-bc41c79127ab",
            "name": "Capture-2023-12-06-155258.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/q_auto,f_auto/v1701997533/web-photo/87295a49-92b7-487e-8222-397eaa97ecc6/ir1xjofmxheqzx1qqvtr.png",
            "publicId": "web-photo/87295a49-92b7-487e-8222-397eaa97ecc6/ir1xjofmxheqzx1qqvtr",
            "size": "755485",
            "userId": "87295a49-92b7-487e-8222-397eaa97ecc6",
            "takenAt": "2023-12-08 01:05:33.000",
            "createdAt": "2023-12-08 01:05:33.000",
            "updatedAt": "2023-12-13 03:47:59.000",
            "isFavorite": 0
        },
        {
            "id": "b65e2557-4eac-4da0-ac2a-2893723f3be8",
            "name": "Capture-2023-12-06-155320.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/q_auto,f_auto/v1701923260/web-photo/87295a49-92b7-487e-8222-397eaa97ecc6/rguzddlgipdkrzqqueqa.png",
            "publicId": "web-photo/87295a49-92b7-487e-8222-397eaa97ecc6/rguzddlgipdkrzqqueqa",
            "size": "179810",
            "userId": "87295a49-92b7-487e-8222-397eaa97ecc6",
            "takenAt": "2023-12-07 04:27:41.000",
            "createdAt": "2023-12-07 04:27:41.000",
            "updatedAt": "2023-12-12 09:46:13.000",
            "isFavorite": 0
        }
    ]
}
```
Response status codes:
| Status code | Message                          | Description                                                                                   |
| :---------- | :------------------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Get category photos successfully` | The category photos have been retrieved successfully.                                         |
| `401`       | `Invalid Access Token`           | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`           | The access token is expired.                                                                  |
| `500`       | `Internal server error`            | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 11. Create Category
```http
POST /categories
```
Description: Create a new category.
Authorization header:
```
Bearer ${accessToken}
```
Body:
| Body       | Type     | Constraints                          |
| :--------- | :------- | :----------------------------------- |
| `name`     | `string` | Must be between 3 and 32 characters. |
| `memo`     | `string` | None.                                |
| `url`      | `string` | None.                                |
| `publicId` | `string` | None.                                |

Response:
```json
{
    "statusCode": 201,
    "message": "Create category successfully",
    "data": {
        "id": "9d39d387-b049-416b-9ded-d4f36ad59f05",
        "name": "Teees12",
        "memo": "",
        "url": "",
        "publicId": "123",
        "userId": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
        "createdAt": "2023-12-05 10:06:35.000",
        "updatedAt": "2023-12-05 10:06:35.000"
    }
}
```

Response status codes:
| Status code | Message                        | Description                                                                                   |
| :---------- | :----------------------------- | :-------------------------------------------------------------------------------------------- |
| `201`       | `Create category successfully` | The category has been created successfully.                                                   |
| `400`       | `Validation Failed`            | The request body violates the validation rules listed above.                                  |
| `401`       | `Invalid Access Token`         | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`         | The access token is expired.                                                                  |
| `500`       | `Internal server error`        | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 12. Update Category
```http
POST /categories/${categoryId}
```
Description: Update the given category.
Authorization header:
```
Bearer ${accessToken}
```

Body:
| Body       | Type     | Constraints                          |
| :--------- | :------- | :----------------------------------- |
| `name`     | `string` | Must be between 3 and 32 characters. |
| `memo`     | `string` | None.                                |
| `url`      | `string` | None.                                |
| `publicId` | `string` | None.                                |

Response:
```json
{
    "statusCode": 200,
    "message": "Update category successfully",
    "data": {
        "id": "9d39d387-b049-416b-9ded-d4f36ad59f05",
        "name": "UpdatedTest",
        "memo": "",
        "url": "",
        "publicId": "",
        "userId": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
        "createdAt": "2023-12-05 10:06:35.000",
        "updatedAt": "2023-12-05 10:17:55.000"
    }
}
```

Response status codes:
| Status code | Message                        | Description                                                                                   |
| :---------- | :----------------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Update category successfully` | The category has been updated successfully.                                                   |
| `400`       | `Bad request`                  | The request body is invalid.                                                                  |
| `401`       | `Invalid Access Token`         | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`         | The access token is expired.                                                                  |
| `500`       | `Internal server error`        | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 13. Delete Category
```http
DELETE /categories/${categoryId}
```
Description: Delete the given category.
Authorization header:
```
Bearer ${accessToken}
```
Response:
```json
{
    "statusCode": 200,
    "message": "Delete category successfully",
    "data": 1
}
```

Response status codes:
| Status code | Message                        | Description                                                                                   |
| :---------- | :----------------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Delete category successfully` | The category has been deleted successfully.                                                   |
| `401`       | `Invalid Access Token`         | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`         | The access token is expired.                                                                  |
| `500`       | `Internal server error`        | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 14. Get Photos
```http
GET /photos
```
Description: Get all photos of the current user.
Authorization header:
```
Bearer ${accessToken}
```
Response:
```json
{
    "statusCode": 200,
    "message": "Get user photos successfully",
    "data": [
        {
            "id": "26517faa-58d5-46b7-9bc7-0bbda20de5da",
            "name": "Asset-33-1.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/v1701757575/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/hial4zgjvznr7ae8i1js.png",
            "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/hial4zgjvznr7ae8i1js",
            "size": "144366",
            "userId": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
            "takenAt": "2023-12-05 06:26:16.000",
            "createdAt": "2023-12-05 06:26:16.000",
            "updatedAt": "2023-12-05 06:26:16.000"
        },
        {
            "id": "4eb96316-ca5e-4a89-b9d4-ea7f9f3257a3",
            "name": "1686066877202.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/v1701761758/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/mq2jxl6tznr08xsvz5gs.png",
            "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/mq2jxl6tznr08xsvz5gs",
            "size": "55823",
            "userId": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
            "takenAt": "2023-12-05 07:35:58.000",
            "createdAt": "2023-12-05 07:35:58.000",
            "updatedAt": "2023-12-05 07:35:58.000"
        },
        {
            "id": "866b6ef1-c450-40c1-9a91-e7619768a0c1",
            "name": "Asset-33-1.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/v1701761759/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/dd2omt38xvo8kllzkslv.png",
            "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/dd2omt38xvo8kllzkslv",
            "size": "144366",
            "userId": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
            "takenAt": "2023-12-05 07:35:59.000",
            "createdAt": "2023-12-05 07:35:59.000",
            "updatedAt": "2023-12-05 07:35:59.000"
        },
        {
            "id": "c6a97db0-d843-48fd-84e9-81e9b4064601",
            "name": "1686066877202.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/v1701757574/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/eeegkhqsk1how5n5zvua.png",
            "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/eeegkhqsk1how5n5zvua",
            "size": "55823",
            "userId": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
            "takenAt": "2023-12-05 06:26:15.000",
            "createdAt": "2023-12-05 06:26:15.000",
            "updatedAt": "2023-12-05 06:26:15.000"
        }
    ]
}
```
Response status codes:
| Status code | Message                        | Description                                                                                   |
| :---------- | :----------------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Get user photos successfully` | The user photos have been retrieved successfully.                                             |
| `401`       | `Invalid Access Token`         | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`         | The access token is expired.                                                                  |
| `500`       | `Internal server error`        | The server encountered an unexpected condition that prevented it from fulfilling the request. |
### 15. Get Photo By Page
```http
GET /photos/pagination?page=${page}&limit={limit}
```
Description: Get photos by page and limit.
Authorization header:
```
Bearer ${accessToken}
```
Response:
```json
{
    "statusCode": 200,
    "message": "Get user photos successfully",
    "data": [
        {
            "id": "26517faa-58d5-46b7-9bc7-0bbda20de5da",
            "name": "Asset-33-1.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/v1701757575/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/hial4zgjvznr7ae8i1js.png",
            "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/hial4zgjvznr7ae8i1js",
            "size": "144366",
            "userId": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
            "takenAt": "2023-12-05 06:26:16.000",
            "createdAt": "2023-12-05 06:26:16.000",
            "updatedAt": "2023-12-05 06:26:16.000"
        },
        {
            "id": "4eb96316-ca5e-4a89-b9d4-ea7f9f3257a3",
            "name": "1686066877202.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/v1701761758/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/mq2jxl6tznr08xsvz5gs.png",
            "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/mq2jxl6tznr08xsvz5gs",
            "size": "55823",
            "userId": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
            "takenAt": "2023-12-05 07:35:58"
        }
    ]
}
```
Response status codes:
| Status code | Message                        | Description                                                                                   |
| :---------- | :----------------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Get user photos successfully` | The user photos have been retrieved successfully.                                             |
| `401`       | `Invalid Access Token`         | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`         | The access token is expired.                                                                  |
| `500`       | `Internal server error`        | The server encountered an unexpected condition that prevented it from fulfilling the request. |


### 16. Get Photo
```http
GET /photos/${photoId}
```
Description: Get the given photo.
Authorization header:
```
Bearer ${accessToken}
```
Response:
```json
{
    "statusCode": 200,
    "message": "Get photo successfully",
    "data": {
        "id": "26517faa-58d5-46b7-9bc7-0bbda20de5da",
        "name": "Asset-33-1.png",
        "description": "",
        "url": "https://res.cloudinary.com/giaphong/image/upload/v1701757575/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/hial4zgjvznr7ae8i1js.png",
        "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/hial4zgjvznr7ae8i1js",
        "size": "144366",
        "userId": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
        "takenAt": "2023-12-05 06:26:16.000",
        "createdAt": "2023-12-05 06:26:16.000",
        "updatedAt": "2023-12-05 06:26:16.000"
    }
}
```
Response status codes:
| Status code | Message                  | Description                                                                                   |
| :---------- | :----------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Get photo successfully` | The photo has been retrieved successfully.                                                    |
| `401`       | `Invalid Access Token`   | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`   | The access token is expired.                                                                  |
| `500`       | `Internal server error`  | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 17. Upload Photo
```http
POST /photos
```
Description: Upload new photos
Body:
| Body     | Type     | Constraints  |
| :------- | :------- | :----------- |
| `photos` | `File[]` | **Required** |

Response:
```json
{
    "statusCode": 201,
    "message": "Upload photos successfully",
    "data": [
        {
            "id": "383a805f-3768-4a89-82fc-c31a485f37e7",
            "name": "1686066877202.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/v1701771686/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/ska6k7fo6awphirv1zfq.png",
            "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/ska6k7fo6awphirv1zfq",
            "size": "55823",
            "userId": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
            "takenAt": "2023-12-05 10:21:26.000",
            "createdAt": "2023-12-05 10:21:26.000",
            "updatedAt": "2023-12-05 10:21:26.000"
        },
        {
            "id": "5509053f-2ca8-4292-b4e0-5ace8a8e8e2a",
            "name": "Asset-33-1.png",
            "description": "",
            "url": "https://res.cloudinary.com/giaphong/image/upload/v1701771687/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/vifjbptp1xexbw07nrig.png",
            "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/vifjbptp1xexbw07nrig",
            "size": "144366",
            "userId": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
            "takenAt": "2023-12-05 10:21:28.000",
            "createdAt": "2023-12-05 10:21:28.000",
            "updatedAt": "2023-12-05 10:21:28.000"
        }
    ]
}
```
Response status codes:
| Status code | Message                      | Description                                                                                   |
| :---------- | :--------------------------- | :-------------------------------------------------------------------------------------------- |
| `201`       | `Upload photos successfully` | The photos have been uploaded successfully.                                                   |
| `400`       | `Validation Failed`          | The request body violates the validation rules listed above.                                  |
| `401`       | `Invalid Access Token`       | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`       | The access token is expired.                                                                  |
| `500`       | `Internal server error`      | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 18. Update Photo
```http
POST /photos/${photoId}
```
Description: Update the given photo.
Authorization header:
```
Bearer ${accessToken}
```
Body:
| Body          | Type     | Constraints                     |
| :------------ | :------- | :------------------------------ |
| `description` | `string` | None.                           |
| `takenAt`     | `string` | In format `YYYY-MM-DD HH:mm:ss` |

Response:
```json
{
    "statusCode": 200,
    "message": "Update photo successfully",
    "data": {
        "id": "383a805f-3768-4a89-82fc-c31a485f37e7",
        "name": "Home",
        "description": "123312312312",
        "url": "https://res.cloudinary.com/giaphong/image/upload/v1701771686/web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/ska6k7fo6awphirv1zfq.png",
        "publicId": "web-photo/127ea5dc-d33f-4c73-ade7-6f24bf686b67/ska6k7fo6awphirv1zfq",
        "size": "55823",
        "userId": "127ea5dc-d33f-4c73-ade7-6f24bf686b67",
        "takenAt": "2023-12-31 03:29:44.000",
        "createdAt": "2023-12-05 10:21:26.000",
        "updatedAt": "2023-12-05 10:23:02.000"
    }
}
```

Response status codes:
| Status code | Message                     | Description                                                                                   |
| :---------- | :-------------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Update photo successfully` | The photo has been updated successfully.                                                      |
| `400`       | `Validation Failed`         | The request body violates the validation rules listed above.                                  |
| `401`       | `Invalid Access Token`      | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`      | The access token is expired.                                                                  |
| `500`       | `Internal server error`     | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 19. Delete Photo
```http
DELETE /photos/${photoId}
```
Description: Delete the given photo.
Authorization header:
```
Bearer ${accessToken}
```
Response:
```json
{
    "statusCode": 200,
    "message": "Delete photo successfully",
    "data": 1
}
```

Response status codes:
| Status code | Message                     | Description                                                                                   |
| :---------- | :-------------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Delete photo successfully` | The photo has been deleted successfully.                                                      |
| `401`       | `Invalid Access Token`      | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`      | The access token is expired.                                                                  |
| `500`       | `Internal server error`     | The server encountered an unexpected condition that prevented it from fulfilling the request. |

### 20. Add Photo To Category
```http
POST /photo-category
```
Description: Add the given photo to the given category.
Authorization header:
```
Bearer ${accessToken}
```
Body:
| Body         | Type     | Constraints  |
| :----------- | :------- | :----------- |
| `photoId`    | `string` | **Required** |
| `categoryId` | `string` | **Required** |

Response:
```json
{
    "statusCode": 201,
    "message": "Add photo to category successfully",
    "data": {
        "photoId": "383a805f-3768-4a89-82fc-c31a485f37e7",
        "categoryId": "9d39d387-b049-416b-9ded-d4f36ad59f05",
    }
}
```

Response status codes:
| Status code | Message                              | Description                                                                                   |
| :---------- | :----------------------------------- | :-------------------------------------------------------------------------------------------- |
| `201`       | `Add photo to category successfully` | The photo has been added to the category successfully.                                        |
| `400`       | `Validation Failed`                  | The request body violates the validation rules listed above.                                  |
| `400`       | `Photo or category not found`        | The photo or category does not exist.                                                         |
| `401`       | `Invalid Access Token`               | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`               | The access token is expired.                                                                  |
| `500`       | `Internal server error`              | The server encountered an unexpected condition that prevented it from fulfilling the request. |


### 21. Remove Photo From Category
```http
POST /photo-category/delete
```
Description: Remove the given photo from the given category.
Authorization header:
```
Bearer ${accessToken}
```
Body:
| Body         | Type     | Constraints  |
| :----------- | :------- | :----------- |
| `photoId`    | `string` | **Required** |
| `categoryId` | `string` | **Required** |

Response:
```json
{
    "statusCode": 200,
    "message": "Remove photo from category successfully",
    "data": 1
}
```

Response status codes:
| Status code | Message                                   | Description                                                                                   |
| :---------- | :---------------------------------------- | :-------------------------------------------------------------------------------------------- |
| `200`       | `Remove photo from category successfully` | The photo has been removed from the category successfully.                                    |
| `400`       | `Validation Failed`                       | The request body violates the validation rules listed above.                                  |
| `400`       | `Photo or category not found`             | The photo or category does not exist.                                                         |
| `400`       | `Bad request`                             | Cannot remove photo from `unassigned` category                                                |
| `401`       | `Invalid Access Token`                    | The access token is invalid.                                                                  |
| `401`       | `Expired Access Token`                    | The access token is expired.                                                                  |
| `500`       | `Internal server error`                   | The server encountered an unexpected condition that prevented it from fulfilling the request. |
