Initial state and overall structure:

```js
{
  movies: [ 
    {
      id: '', // number
      title: '', // string
      recommended: '', // number
      apiMovieId: '', // number
      movieTests: [
          {
            testType: '', // string
            result: '' // number
          }, ...
        ], // array of objects
      image: '', // string
      rating: '' // number
    }, ...
  ], // when populated, is an array of objects
  movieDetails: { } // when populated, contains properties of an individual movie,
  searchTerm: '',// when populated, contains input from search bar
  selectTests: [] // when populated, is an array of strings
  sortType: '', // when populated, contains string name of the sort type used
  info: {
    pending: false,  // boolean
    error: null // null or string containing error message if error
  }
}
```