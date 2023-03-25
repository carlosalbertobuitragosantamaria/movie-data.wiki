To add a movie is fairly simple to begin with. All we need to do is add the data to our array and re-render the page:
```javascript
const addMovie = (array) => {
    movieDataArray.push(array);
    return movieDataArray;
    render();
};
```
Here, we created a function that takes a new array, pushes it into our array store `movieDataArray`, returns the new edited array and then finally we render the page again.

How we implement that is slightly more complex, so bear with me.

Having obtained the HTML elements:

```javascript
const form = document.querySelector('#movie__form')
const title = document.querySelector('#title');
const year = document.querySelector('#year');
const plot = document.querySelector('#plot');
const rating = document.querySelector('#rating');
const runtime = document.querySelector('#runtime');
const cast = document.querySelector('#cast');
```

## Submit Form Event Listener
We create an event listener upon submitting the form:

```javascript
form.addEventListener('submit', event => {
    event.preventDefault();
    ...
}
```

## All Fields must be Filled In
I chose to create a restriction where all fields need to be filled in. I used an if statement:

```javascript
    if (title.value==='' || plot.value==='' || cast.value==='' || runtime.value==='' || rating.value==='' || year.value==='') {
        //then do something
    }
```
The above just says: if any of the fields is empty then...

So if that is the case:

```javascript
enterInfo.style.display = 'block';
```
`enterInfo` is a HTML element that says: All fields must be filled in.

But I want that to show for a moment only and then disappear:

```javascript
enterInfo.style.display = 'block';
        setTimeout(() => {
            enterInfo.style.display = 'none';
        }, 2000);
```

Otherwise, if all is good then we add the movie:

```javascript
addMovie(['title', { info } ])
```

Although in practice it would look more like this:

```javascript
addMovie([title.value, {
            plot: plot.value,
            cast: [cast.value],
            runtime: runtime.value,
            rating: rating.value,
            year: year.value
        }]);
```
We then want to reset the form so all fields are empty again:

```javascript
title.value = '';
        plot.value = '';
        cast.value = '';
        runtime.value = '';
        rating.value = '';
        year.value = '';
```

## Show Message

I also wanted to show a success message once the form is submitted that said 'movie saved'

```javascript
successMessage.style.display = 'block';
        setTimeout(() => {
            successMessage.style.display = 'none';
        }, 2000);
```

And finally I wanted to close the form, or remove it from display once its submitted:

```javascript
setTimeout(() => {
            form.classList.toggle('form__toggle_view');
        }, 2500);
```

So the entire piece of code that submits the form is this ( I hope I prepared you for this):

```javascript
form.addEventListener('submit', event => {
    event.preventDefault();

        // **** making sure all fields are filled in. if not, show message *****
    if (title.value==='' || plot.value==='' || cast.value==='' || runtime.value==='' || rating.value==='' || year.value==='') {
        enterInfo.style.display = 'block';
        setTimeout(() => {
            enterInfo.style.display = 'none';
        }, 2000);

    } else {

        addMovie([title.value[0]?.toUpperCase() + title.value.slice(1), {
            plot: plot.value,
            cast: [cast.value],
            runtime: runtime.value,
            rating: rating.value,
            year: year.value
        }]);
        // ***** reseting form values ****
        title.value = '';
        plot.value = '';
        cast.value = '';
        runtime.value = '';
        rating.value = '';
        year.value = '';
    
        // ******  pop up message upon submitting form *****
        successMessage.style.display = 'block';
        setTimeout(() => {
            successMessage.style.display = 'none';
        }, 2000);

               // **** remove form with a timer after submitting *****
        setTimeout(() => {
            form.classList.toggle('form__toggle_view');
        }, 2500);
    };
});
```
