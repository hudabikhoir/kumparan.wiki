## Overview
User can create, update, and delete news. One news can contains multiple topics e.g. “pilkada 2018” might contains topics “pemilu”, “politik”, etc. Enable filter by news status (“draft”, “deleted”, “publish”)

## News List
`GET /news`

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
    {
        "id": 2,
        "title": "title post",
        "content": "content",
        "status": "",
        "deleted_at": null,
        "created_at": "2018-05-22 05:31:09",
        "updated_at": "2018-05-22 05:31:09"
    }
]
```
## Create New News
`POST /news`

### Request Type

| Name | Value |
|---|---|
| `Content-Type` | application/json|

### Request Body
| Field | Required | Type | Description |
|---|---|---|---|
| `title` | `true` | `string` | News title |
| `content` | `true` | `string` | News content |
| `status` | `true` | `enum ['draft', 'publish', 'delete']` | status |
| `topic` | `true` | `string` | Topic |

```
{
    "data": {
        "title": "how to maintain car",
        "content": "Lorem ipsum",
        "status": "publish",
        "topic": "1,2"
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
## Edit News
`PUT /news/update/{id}`

### Request Type

| Name | Value |
|---|---|
| `Content-Type` | application/json|

### Request Body
| Field | Required | Type | Description |
|---|---|---|---|
| `title` | `true` | `string` | News title |
| `content` | `true` | `string` | News content |
| `status` | `true` | `enum ['draft', 'publish', 'delete']` | status |
| `topic` | `true` | `string` | Topic |

```
{
     "data": {
        "title": "new car released this month",
        "content": "Lorem ipsum",
        "status": "publish",
        "topic": "1"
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
            "title": "new car released this month",
            "content": "Lorem ipsum",
            "status": "publish",
            "topic": "1"
            "created_at": "2018-05-22 13:34:51",
            "updated_at": "2018-05-22 13:34:51"
        }
    ]
}
```
## Delete News
`DELETE /news/delete/{id}`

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
## Get News by Status
`GET /news/status/{status}`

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