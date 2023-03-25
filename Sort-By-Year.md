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