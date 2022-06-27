Instead of using a fake API, you can connect your Angular application to a real API hosted in AWS. The API below is publicly accessible and is intended for educations purposes only.

:warning: **You must provide a `ClientID` header in all HTTP requests made to the API.** The ClientID acts as your personal token to allow access to your own persistent data set, so choose a token other people won't guess. You can choose a random number or a string--whatever you prefer. After playing around, you can also start over and revert to the initial dataset by choosing a new ClientID.


# Documentation

API base path: 
```
https://bootcamp.unclezach.org/api
```

## List heroes

List all heroes, including the ID, name, and score (a rating to indicate how "heroic" they are). Supports an optional `search` query param for performing a case-insensitive LIKE search on hero name.

```
GET /heroes
```

Returns an object with a list of heroes (filtered by the search string, if provided) and the total number of heroes. The `total` gives the total number of heroes and **ignores** the search filter.
```json
{
  "heroes": [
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
  ],
  "total": 2
}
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


## Create Hero

Create a new hero.

```
POST /heroes
```

Example payload:

```json
{
  "name": "Jack",
  "score": 6
}
```
Only name is required. Score is optional and defaults to 5; when provided, score must be between 1 and 10, inclusive.

The API automatically chooses an ID for the new hero that's equal to the highest hero ID plus one. Example response:

```json
{
  "message": "Hero created",
  "hero": {
    "id": 23,
    "name": "Jack",
    "score": 6
  }
}
```

## Update Hero

Updates an existing hero's name and (optionally) score.

```
PUT /heroes/{{heroId}}
```

Example endpoint:

```
PUT /heroes/17
```

Example payload:

```json
{
  "name": "Jack the 2nd",
  "score": 7
}
```

Score must be between 1 and 10, inclusive. If `score` is omitted, score will remain unchanged.


## Delete Hero

Deletes a hero.

```
DELETE /heroes/{{heroId}}
```

Example endpoint:

```
DELETE /heroes/17
```

This endpoint takes no payload.

# Variations

To test how your Angular application handles failures and slow response times, you can swap out the `/api` in `bootcamp.unclezach.org/api` with either of the following:

* `/slow-api`: Requests take a few seconds longer, with some degree of randomness.
* `/unreliable-api`: Requests fail with probability of 25%, returning a 503 Service Unavailable response.