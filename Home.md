# Movie Data Wiki

This page is focused mostly on the javascript section of this project. 

My aim is to explain how to:
* Insert a data object into  HTML.
* Add data to the object and render. 
* Sort the data alphabetically.
* Sort the data numerically.


## Data Object

We begin with a given object that includes information about 4 different movies. For simplicity, the values have been removed:

```javascript
let movieData = {
    "The Darjeeling Limited": {
      plot, 
      cast: [],
      runtime, 
      rating,
      year,
    },
    "The Royal Tenenbaums": {
      plot, 
      rating,
      year,
      cast: [],
      runtime,
    },
    ...
  };
```
We have an object `movieData` that contains more objects. Each of those has the key as the title as the value as the information about that movie:

`"title": {   plot, cast: [], runtime, rating, year }`. 

Note that `cast` contains  an array.

## Object.entries( )

First, I transformed the object into an array using `Object.entries()`:

`const movieDataArray = Object.entries(movieData)`

The result is this:

```javascript 
 movieDataArray = [ [ "title", { info } ], ["title", { info } ] ...]
```
Each movie in this array now is an array where `movie[0]` is the movie title and `movie[1] is an object with the information.
As an example, if you wanted to access the first item in the `cast` array we would type:

```javascript
movie[1].cast[0]
```

with that information, the following piece of code would make more sense:

```javascript
movieDataArray.forEach(movie => {
        movieCard.insertAdjacentHTML('beforeend',
        `<div class="movie__each">
        <h2 class="movie__title">${movie[0]}</h2>
        <h3 class="plot">PLOT</h3>
        <p class="plot__description">${movie[1].plot}</p>
        <h3 class="cast">CAST</h3>
        <p class="cast__description">${movie[1].cast.join(', ')}.</p>
        <h3 class="runtime">RUNTIME</h3>
        <p class="runtime__description">${movie[1].runtime} min.</p>
        <h3 class="rating">RATING</h3>
        <p class="rating__description">${movie[1].rating}</p>
        <h3 class="year">YEAR</h3>
        <p class="year__description">${movie[1].year}</p>
        </div>
        `);
    });
```
We inserted the movie title `movie[0]` in a `<h2>` and the plot, cast, runtime, rating and year in a `<p>` respectively.

Note that `movie[1].cast` returns an array but we want a string so we use: `movie[1].cast.join(', ')`.

## Render( )

We want the above piece of code to run every time we load the page (and add a movie). So we put it inside a function and run the function, as follows:

```javascript
const render = () => {
    movieDataArray.forEach(movie => {
        movieCard.insertAdjacentHTML('beforeend',
        `<div class="movie__each">
        ...
        `);
    });
};
```

Another important thing is to empty the innerHTML when we run the code, otherwise we would just keep adding more and more text on top each time we re-render:

`movieCard.innerHTML = '';`

```javascript
const render = () => {
    movieCard.innerHTML = '';
    movieDataArray.forEach(movie => {
        movieCard.insertAdjacentHTML('beforeend',
        `<div class="movie__each">
        ...
        `);
    });
};
```
And so this piece of go goes at the end of the js file which does its magic:

```javascript 
render()
```

