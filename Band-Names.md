# Overview
For this section, you will find all information to use `bandnames`.

## Usage

### Token and Headers
Make sure you have included the Authorization header with your token to use the API properly. To request a Token go to [parksandrecapi.com](https://parksandrecapi.com/) and follow the steps to request one.

|Header|Required|Values/Examples|
|--|--|--|
|Authorization|**Required**|Bearer {token}|

## Endpoints
|Method|Endpoint|
|--|--|
|GET|[/api/v1/bandnames](https://github.com/htedeschi/parks-and-rec-api/wiki/Band-Names#get-apiv1bandnames)|
|GET|[/api/v1/bandnames/{name}](https://github.com/htedeschi/parks-and-rec-api/wiki/Band-Names#get-apiv1bandnamesname)|
|GET|[/api/v1/bandnames/ping](https://github.com/htedeschi/parks-and-rec-api/wiki/Band-Names#get-apiv1bandnamesping)|

### [GET] api/v1/bandnames
When reaching this endpoint, the response will be like this:
```json
[
    {
        "name": "A.D. and the D Bags",
        "__v": 0
    },
    {
        "name": "The Andy Andy Andies",
        "__v": 0
    },
    ...
]
```

### [GET] api/v1/bandnames/{name}
Parameters to be included:
|Parameter|Type|Required|Example|
|--|--|--|--|
|name|string|optional|andy|

When reaching this endpoint, the response will be like this:

```json
[
    {
        "name": "The Andy Andy Andies",
        "__v": 0
    },
    {
        "name": "Andy Dwyer Experience",
        "__v": 0
    }
]
```

### [GET] api/v1/bandnames/ping
When reaching this endpoint, the response will be like this:

```json
{
    "success": true,
    "date": "2020-05-31T19:31:15.522Z"
}
```