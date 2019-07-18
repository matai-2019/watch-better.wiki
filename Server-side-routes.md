## prefixed with `/api/v1`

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
   "title": "Fight Club",
   "movieTests": [{"type": "Bechdel Test", "result": true}, {"type": "Duvernay Test", "result": false}],
   "releaseDate": "1999-10-15",
    "description": "A ticking-time-bomb insomniac and a slippery soap salesman channel primal male aggression into a shocking new form of therapy. Their concept catches on, with underground \"fight clubs\" forming in every town, until an eccentric gets in the way and ignites an out-of-control spiral toward oblivion.",
    "rating": 8.4,
    "genres": [
        {
            "id": 18,
            "name": "Drama"
        }
    ],
    "cast": [
        {
            "cast_id": 4,
            "character": "The Narrator",
            "credit_id": "52fe4250c3a36847f80149f3",
            "gender": 2,
            "id": 819,
            "name": "Edward Norton",
            "order": 0,
            "profile_path": "/eIkFHNlfretLS1spAcIoihKUS62.jpg"
        },
        {
            "cast_id": 5,
            "character": "Tyler Durden",
            "credit_id": "52fe4250c3a36847f80149f7",
            "gender": 2,
            "id": 287,
            "name": "Brad Pitt",
            "order": 1,
            "profile_path": "/kU3B75TyRiCgE270EyZnHjfivoq.jpg"
        }
    ]
}
```
