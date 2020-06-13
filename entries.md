Lists all value-value pairs. 
> Similar: [keys], [values], [entries].

```javascript
set.entries(x);
// x: a set
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
[...map.entries(x)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ] ]
```

### references

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)
