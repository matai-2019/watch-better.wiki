## prefixed with `/api/v1/foods`

## GET `/`

Returns a master list of movies
```js
[
  {
    "id": 1,
    "title": "string",
    "???": ?
  },
  {
    "id": 2,
    "title": "string",
    "???": ?
  },
  ...
]
```

## GET `/:id`

Returns an object containing details of a movie by ID

```js
{
  "id": 2,
  "title": "string",
  "???": ?
}
```
