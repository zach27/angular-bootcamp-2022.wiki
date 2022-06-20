Instead of using fake API, you can connect your Angular application to a real API hosted in AWS. This API is publicly accessible for testing purposes.

:warning: **You must provide a `ClientID` header in all HTTP requests made to the API.** The ClientIDs acts as your personal token to give access to your own persistent data set, so choose a token other people won't guess.


# Documentation

API: 
```
https://bootcamp.unclezach.org/api
```

## List heroes

List all heroes, including the ID, name, and score (a rating to indicate how "heroic" they are). Supports an optional `search` query param for performing a LIKE search on hero name.

```
GET /heroes
```

Example response:
```json
[
    {
        "id": 17,
        "score": 10,
        "name": "Dynama"
    },
    {
        "id": 19,
        "score": 6,
        "name": "Magma"
    }
]
```

## Get Hero by ID

Return a single hero by ID.

```
GET /heroes/{{heroId}}
```

Example endpoint:

```
GET /heroes/17
```

Example response:
```json
{
    "id": 17,
    "score": 10,
    "name": "Dynama"
}
```
