If you haven't read the section on **Sort by Year** please do so.

If you have, you're my hero, I'm surprised someone is reading this ;)

```javascript
const sortByRating = document.querySelector('.sort-by-rating__button');

sortByRating.addEventListener('click', () => {
    movieDataArray.sort((a, b) => {
        return b[1]?.rating - a[1]?.rating;
    });
    render();
})
```