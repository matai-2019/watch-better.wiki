# API
external IMDB API
info required:

* release date
* description
* rating (IMDB/RottenTomatoes)
* image
* genre
* cast


# Database

## movies table:
* id - integer
* title - string
* IMDB key - ??
* isTopPick - boolean (for home page recommendations)

## tests table
* id - integer
* movie_id - integer
* test type - e-num
* pass/fail - boolean

# Server-side routes aka internal API

1. GET '/' -> returns all of the movies
2. GET '/:id' -> returns movie by ID