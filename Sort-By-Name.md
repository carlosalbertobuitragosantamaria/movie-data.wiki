the `.sort()` method takes an array and sorts its elements in place, which by default is ascending.

The implementations is quite simple. We take a button from our HTML:

```javascript
const sortByName = document.querySelector('.sort-by-name__button');
```

and add an event listener:

```javascript
sortByName.addEventListener('click', () => {
    movieDataArray.sort();
    render();
});
```

The function above first sorts the array and then we re-render the page. 

 
