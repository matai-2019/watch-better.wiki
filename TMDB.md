There is bunch of stuff that we get from TMDB. This is where you can find what sort responses or parameters you may need for different API calls

## images
You can find full API documentation for [Images here](https://developers.themoviedb.org/3/getting-started/images).

Basically you need to follow this format when using an image
`https://image.tmdb.org/t/p/${imageSize}/${imagePath}`

Here is and example https://image.tmdb.org/t/p/w342/kqjL17yufvn9OVLyXYpvtyrFfak.jpg

### image sizes
```
"backdrop_sizes": [
  "w300",
  "w780",
  "w1280",
  "original"
],
"logo_sizes": [
  "w45",
  "w92",
  "w154",
  "w185",
  "w300",
  "w500",
  "original"
],
"poster_sizes": [
  "w92",
  "w154",
  "w185",
  "w342",
  "w500",
  "w780",
  "original"
],
"profile_sizes": [
  "w45",
  "w185",
  "h632",
  "original"
],
"still_sizes": [
  "w92",
  "w185",
  "w300",
  "original"
]```