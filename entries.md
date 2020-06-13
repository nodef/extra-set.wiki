Lists all value-value pairs. 
> Similar: [keys], [values], [entries].

```javascript
set.entries(x);
// x: a set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
[...set.entries(x)];
// [ [ 1, 1 ], [ 2, 2 ], [ 3, 3 ] ]
```

### references

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)
