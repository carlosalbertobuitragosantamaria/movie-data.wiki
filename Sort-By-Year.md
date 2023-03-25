sorting the array by year is just slightly more complex. 

We still use the `.sort()` method but as an arrow function:

```javascript
sort((a, b) => { ... } )
```
where `a` is the first element for comparison and `b` the second.

In order to compare numbers we can perform a subtraction. The following code will returns the numbers in ascending order (1,2,3...):

```javascript
movieDataArray.sort((a, b) => {
        return a - b;
    });
```

My implementation intended to show the movies the most recent first (descending order):

```javascript
movieDataArray.sort((a, b) => {
        return b - a;
    });
```

`movieDataArray.sort()` each array and compares it will all other arrays. Remember the shape of our arrays?:

```javascript
[ "title", { info } ]
```

to access the year we would type:

```javascript
movie[1].year
```
So to add this to our `sort()` function:

```javascript
movieDataArray.sort((a, b) => {
        return b[1].year - a[1].year;
    });
```

That's all. Of course to implement that we need a button:

```javascript
const sortByYear = document.querySelector('.sort-by-year__button');
```

and an event listener:

```javascript
sortByYear.addEventListener('click', () => {
    movieDataArray.sort((a, b) => {
        return b[1]?.year - a[1]?.year;
    });
    render();
});
```
Note that here we also added our `render()` function. 

That's it really.
