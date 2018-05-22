## Overview
User can create, update, and delete topic. One topic has multiple news e.g. “car” topic might contains “how to maintain car”, “new car released this month”, etc. Enable filter news by its topics

## Topic List
`GET /topic`

### Request Type

| Name | Value |
|---|---|
| `Content-Type` | application/json|

#### Response Header
| Name | Value |
| ---- | ----- |
| `Content-Type` | application/json |

#### Response Body
```
[
    {
        "id": 1,
        "name": "budaya",
        "created_at": "2018-05-22 05:12:34",
        "updated_at": "2018-05-22 05:12:34"
    },
    {
        "id": 2,
        "name": "sosial",
        "created_at": "2018-05-22 05:12:50",
        "updated_at": "2018-05-22 05:12:50"
    }
]
```
## Create New Topic
`POST /topic`

### Request Type

| Name | Value |
|---|---|
| `Content-Type` | application/json|

### Request Body
| Field | Required | Type | Description |
|---|---|---|---|
| `name` | `true` | `string` | Topic Name |

```
{
    "data": {
        "name": "politik"
    }
}
```
#### Response Header
| Name | Value |
| ---- | ----- |
| `Content-Type` | application/json |

#### Response Body
```
{
	"success": "true",
	"message": "Data saved"
}
```
## Edit Topic
`PUT /topic/update/{id}`

### Request Type

| Name | Value |
|---|---|
| `Content-Type` | application/json|

### Request Body
| Field | Required | Type | Description |
|---|---|---|---|
| `name` | `true` | `string` | Topic Name |

```
{
    "data": {
        "name": "teknologi"
    }
}
```
#### Response Header
| Name | Value |
| ---- | ----- |
| `Content-Type` | application/json |

#### Response Body
```
{
    "success": true,
    "message": "Data saved",
    "data": [
        {
            "id": 2,
            "name": "teknologi",
            "created_at": "2018-05-22 13:34:51",
            "updated_at": "2018-05-22 13:34:51"
        }
    ]
}
```
## Delete Topic
`DELETE /topic/delete/{id}`

### Request Type

| Name | Value |
|---|---|
| `Content-Type` | application/json|

#### Response Header
| Name | Value |
| ---- | ----- |
| `Content-Type` | application/json |

#### Response Body
```
{
    "success": true,
    "message": "ID 2 deleted",
}
```
## Get News by Topics
`GET /news/topic/{topic}`

### Request Type

| Name | Value |
|---|---|
| `Content-Type` | application/json|

#### Response Header
| Name | Value |
| ---- | ----- |
| `Content-Type` | application/json |

#### Response Body
```
[
    {
        "id": 1,
        "title": "title 12",
        "content": "content",
        "status": "draft",
        "deleted_at": null,
        "created_at": "2018-05-22 05:22:18",
        "updated_at": "2018-05-22 05:22:18"
    },
]
```
